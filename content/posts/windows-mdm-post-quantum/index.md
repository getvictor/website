+++
title = "Is Windows MDM ready for post-quantum cryptography? I tested it."
description = "Hybrid post-quantum TLS and an ML-DSA-87 certificate authority both worked with the Windows 11 MDM client, after I got past a mistake of my own. The device key is the part that stays RSA."
authors = ["Victor Lyuboslavsky"]
image = "windows-mdm-post-quantum-headline.png"
date = 2026-12-21
categories = ["Security"]
tags = ["Windows", "MDM", "Certificates", "TLS", "Cyber Security"]
draft = false
+++

The first time I tested post-quantum TLS with the Windows MDM client, I concluded it didn't work. I had enabled three
hybrid ML-KEM groups on Windows 11, rebooted, and watched the built-in MDM client check in. The TLS handshake offered
X25519, P-256, and P-384, exactly what it had offered before. I was wrong, and the reason is worth knowing before you
run the same test.

A hybrid group is a TLS key exchange that pairs a classical algorithm, such as X25519, with the post-quantum ML-KEM, so
the connection stays protected as long as either one holds. I was auditing Windows MDM in
[Fleet](https://github.com/fleetdm/fleet) to see how much of a post-quantum migration we could handle on the server, and
hybrid TLS was the first thing on my list.

## What I tested

I ran Windows 11 Pro 25H2 (build 26200.10251) in a VM with a virtual TPM. I patched Fleet's open source MDM server so I
could change the key type, key size, and hash it requested, then log every request and TLS handshake.

For a yardstick, I used the NSA's
[Commercial National Security Algorithm suites](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/1/CSI_CNSA_2.0_FAQ_.PDF).
There are two of them, and they matter for different reasons:

- **CNSA 2.0** is the post-quantum target: ML-KEM-1024 for key establishment and ML-DSA-87 for digital signatures.
- **CNSA 1.0** is the older suite: P-384, RSA keys of at least 3072 bits, and SHA-384. It's what you fall back to when a
  client can't do the new algorithms yet.

## Hybrid TLS works, if you spell the name right

Microsoft
[lists the hybrid ML-KEM groups supported by Schannel](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later),
and they're disabled by default. You turn them on with `Enable-TlsEccCurve`. The first time, I passed it
`X25519MLKEM768`, the name my server uses for that group. The cmdlet accepted it. `Get-TlsEccCurve` listed it. Nothing
complained, and nothing changed, because the name Windows knows is `X25519_MLKEM768`. The cmdlet doesn't check the name,
so a typo looks exactly like a client that doesn't support the feature.

With the names from Microsoft's documentation, it worked right away, without a reboot:

```powershell
Enable-TlsEccCurve -Name secp384r1_mlkem1024 -Position 0
Enable-TlsEccCurve -Name secp256r1_mlkem768 -Position 0
Enable-TlsEccCurve -Name X25519_MLKEM768 -Position 0
```

The MDM client offered all three hybrid groups ahead of the classical ones and negotiated X25519 with ML-KEM-768 against
my server's defaults. Then I limited the server to P-384 with ML-KEM-1024, the strongest of the three. The device
enrolled and kept checking in, with every request on that group. The setting survived a reboot. Windows also offered
pure ML-KEM-1024 once I enabled it, though I didn't test a server that negotiates it.

So if you're piloting hybrid TLS, don't trust `Get-TlsEccCurve`. Look at the `supported_groups` extension in an actual
handshake, and do it before you restrict what the server accepts.

## The device key stays RSA

When a device enrolls in MDM, Windows generates a key pair and sends the server a certificate signing request. The
server gets a say in how Windows generates that key, through an enrollment policy. Here is what the client did with each
thing I asked for:

- **RSA-3072 and RSA-4096:** I asked for each and got it.
- **SHA-384:** Windows signed the request with SHA-384 when I asked it to, and accepted a certificate signed with
  SHA-384.
- **ECDSA P-384:** Windows generated an RSA key anyway. When I set the key length to 384 as well, enrollment failed with
  `0x80180023`. That's consistent with Windows interpreting 384 as an RSA key length.

One other detail I'd check on a physical laptop is where the private key ends up. Windows put mine in the software key
storage provider even though the VM had a TPM.

## An ML-DSA-87 certificate authority works

The device key has to be RSA, but the certificate authority (CA) that signs it has more room. A P-384 CA worked. So did
an ML-DSA-87 CA, which surprised me. Windows enrolled, installed the ML-DSA-87 root, accepted an RSA-3072 device
certificate signed with ML-DSA-87, and kept checking in. When I turned on MDM message signing, where the client signs
each management request with its device key, that worked too.

One thing didn't. When my server asked for a TLS client certificate, the device presented its certificate under the RSA
CA and presented nothing under the ML-DSA-87 CA. I don't know why yet. It may depend on which signature algorithms the
server advertises in the handshake, and I haven't tested that.

## A new key at renewal, still 2048 bits

Then I tried a device that had already enrolled with RSA-2048 and SHA-256. I changed the policy to request a larger key
and a stronger hash, and triggered a certificate renewal. Windows asked for the policy again, generated a **new RSA-2048
key**, and signed the renewal request with SHA-256. My test server can't issue a renewed certificate yet, so I stopped
at the request. But the request is where the key gets made, and the key hadn't grown.

That's easy to miss if you're watching certificate expiration dates. A renewed certificate looks fresh, and it would
still carry the key size you were trying to retire. Enrolling the device again under the same policy got me the larger
key.

## Why RSA-3072 worked for enrollment and failed over SCEP

Windows also gets certificates for Wi-Fi, VPN, and other services through MDM profiles that use the Simple Certificate
Enrollment Protocol (SCEP). I asked for the same 3072-bit RSA key that had worked during MDM enrollment. This time the
SCEP server never saw a request, because Windows rejected the key length locally. The explanation is in Microsoft's
[ClientCertificateInstall documentation](https://learn.microsoft.com/en-us/windows/client-management/mdm/clientcertificateinstall-csp):
the valid RSA key lengths are 1024, 2048, and 4096 bits. There is no 3072.

{{< figure src="windows-scep-key-length-tpm.png" alt="Table of Windows SCEP key results. Software key: RSA-2048 and RSA-4096 work, RSA-3072 is rejected. TPM if present and TPM required: RSA-2048 works with the key in the TPM, RSA-4096 fails with error 0x80090027." >}}

RSA-4096 worked with a software key. With a TPM-backed key, RSA-2048 worked and RSA-4096 failed with `0x80090027`. The
"TPM if present" setting behaved the same way: it did not fall back to a software key when the TPM couldn't make one
that large. So on my VM, I could have a key that lives in the TPM or a key of at least 3072 bits, but not both. I'd
repeat that test on the laptop models I manage before changing a profile.

The setting I'd check on the SCEP server is the order of the hashes it advertises. Changing `HashAlgorithm` in the
Windows profile made no difference in my tests. Windows picked the first hash the server listed, and when SHA-1 came
first, Windows used SHA-1.

{{< figure src="windows-post-quantum-scorecard.png" alt="Windows 11 MDM test results. Hybrid ML-KEM TLS works but is off by default. Device keys are RSA only. P-384 and ML-DSA-87 certificate authorities work. Renewal keeps the original key size. SCEP keys are limited to RSA-4096 in software or RSA-2048 in a TPM." >}}

## What I'd check before a rollout

Two of the three post-quantum pieces I tested work today: the key exchange and the CA's signature. The device's own key
is the one that waits on Windows. Before changing anything in production, I'd check three things:

1. **The handshake.** After enabling the hybrid groups, capture an MDM check-in and confirm the groups are in the
   client's offer.
2. **A fresh enrollment and a renewal.** Enroll one device under the new policy and let a second, already-enrolled
   device renew under it. Compare the public keys in the two certificates.
3. **Your SCEP profiles on real hardware.** Try the key length you want with the key protection you want, on the laptop
   models you manage.

In my lab, testing only the freshly enrolled device would have convinced me the policy worked. If renewal behaves the
same way in production, I'd budget for re-enrollment, and I'd want to know how many devices that involves before putting
a date on the migration.

I tested one Windows build in a VM. I didn't test physical TPMs, Windows Server, or Autopilot enrollment. And I got one
result wrong before I got it right, so if you see different behavior, I'd love to hear about it.

## Further reading

- **[How to test a Windows NDES SCEP server](../test-ndes-scep-server/)**  
  Setting up a SCEP server to issue certificates to Windows devices.

- **[How to use TPM 2.0 to secure private keys](../how-to-use-tpm/)**  
  What a hardware-bound key is, and how keys are generated and stored in a TPM.

- **[Mutual TLS (mTLS) with Windows certificate store](../mtls-with-windows/)**  
  Using certificates from the Windows certificate store to authenticate a TLS client.

- **[mTLS vs HTTP signature faceoff: securing your APIs](../mtls-vs-http-signature/)**  
  Two ways a device can prove its identity to a server on every request.
