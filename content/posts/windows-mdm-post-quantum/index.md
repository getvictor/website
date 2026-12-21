+++
title = "Is Windows MDM ready for post-quantum cryptography? I tested it."
description = "I enabled hybrid post-quantum TLS on Windows 11, and the MDM client offered the same three groups as before. I also tested what happens to device keys at enrollment, at renewal, and over SCEP."
authors = ["Victor Lyuboslavsky"]
image = "windows-mdm-post-quantum-headline.png"
date = 2026-12-21
categories = ["Security"]
tags = ["Windows", "MDM", "Certificates", "TLS", "Cyber Security"]
draft = false
+++

I enabled three hybrid ML-KEM groups on Windows 11, rebooted, and waited for the built-in MDM client to check in. A
hybrid group is a TLS key exchange that pairs a classical algorithm, such as X25519, with the post-quantum ML-KEM, so
the connection stays protected as long as either one holds. The TLS handshake looked familiar. Windows offered X25519,
P-256, and P-384, exactly what it had offered before the reboot. So I configured the server to accept only the hybrid
groups, and the device couldn't check in at all.

I was auditing Windows MDM in [Fleet](https://github.com/fleetdm/fleet) to see how much of a post-quantum migration we
could handle on the server. Then I ran into a problem with something much simpler. Could I move an existing device from
RSA-2048 to RSA-3072 just by changing the enrollment policy?

## What I tested

I ran Windows 11 Pro 25H2 (build 26200.10251) in a VM with a virtual TPM. I patched Fleet's open source MDM server so I
could change the key type, key size, and hash it requested, then log every request and TLS handshake.

For a yardstick, I used the NSA's
[Commercial National Security Algorithm suites](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/1/CSI_CNSA_2.0_FAQ_.PDF).
There are two of them, and they matter for different reasons:

- **CNSA 2.0** is the post-quantum target: ML-KEM-1024 for key establishment and ML-DSA-87 for digital signatures.
- **CNSA 1.0** is the older suite: P-384, RSA keys of at least 3072 bits, and SHA-384. It's what you fall back to when a
  client can't do the new algorithms yet.

Larger RSA keys won't make a device quantum-safe. But if I can't get Windows to change the size of an existing device's
key, I'd like to know that before I try to change the algorithm.

## A new key at renewal, still 2048 bits

When a device enrolls in MDM, Windows generates a key pair and sends the server a certificate signing request. The
server gets a say in how Windows generates that key, through an enrollment policy. On a fresh enrollment, that policy
mostly did what I hoped:

- **RSA-3072 and RSA-4096:** I asked for each and got it.
- **SHA-384:** Windows signed the request with SHA-384 when I asked it to, and accepted a certificate signed with
  SHA-384.
- **ECDSA P-384:** Windows generated an RSA key anyway. When I set the key length to 384 as well, enrollment failed with
  `0x80180023`. That's consistent with Windows interpreting 384 as an RSA key length.
- **A P-384 certificate authority (CA):** this worked. The device key has to be RSA, but my P-384 CA could sign the
  certificate for it just fine.

Then I tried a device that had already enrolled with RSA-2048 and SHA-256. I changed the policy to request a larger key
and a stronger hash, and triggered a certificate renewal. Windows asked for the policy again, generated a **new RSA-2048
key**, and signed the renewal request with SHA-256. My test server can't issue a renewed certificate yet, so I stopped
at the request. But the request is where the key gets made, and the key hadn't grown.

That's easy to miss if you're watching certificate expiration dates. A renewed certificate looks fresh, and it would
still carry the key size you were trying to retire. Enrolling the device again under the same policy got me the larger
key.

One other detail I'd check on a physical laptop is where the private key ends up. Windows put mine in the software key
storage provider even though the VM had a TPM.

## Why RSA-3072 worked for enrollment and failed over SCEP

Windows also gets certificates for Wi-Fi, VPN, and other services through MDM profiles that use the Simple Certificate
Enrollment Protocol (SCEP). I asked for the same 3072-bit RSA key that had worked during MDM enrollment. This time the
SCEP server never saw a request, because Windows rejected the key length locally. The explanation is in Microsoft's
[ClientCertificateInstall documentation](https://learn.microsoft.com/en-us/windows/client-management/mdm/clientcertificateinstall-csp):
the valid RSA key lengths are 1024, 2048, and 4096 bits. There is no 3072.

{{< figure src="windows-scep-key-length-tpm.png" alt="Windows SCEP accepted RSA-2048 and RSA-4096 in software and rejected RSA-3072. With the virtual TPM required, RSA-2048 worked and RSA-4096 failed with 0x80090027." >}}

RSA-4096 worked in software. When I required TPM protection, RSA-2048 worked and RSA-4096 failed with `0x80090027`. So
on my VM, I could have a key that lives in the TPM or a key of at least 3072 bits, but not both. I'd repeat that test on
the laptop models I manage before changing a policy that requires TPM protection.

The setting I'd check on the SCEP server is the order of the hashes it advertises. Changing `HashAlgorithm` in the
Windows profile made no difference in my tests. Windows picked the first hash the server listed, and when SHA-1 came
first, Windows used SHA-1.

## Back to that TLS handshake

The server selected P-384 from the MDM client's original offer, so I got TLS 1.3 with P-384 without touching the Windows
configuration. The hybrid groups are the part I can't explain. Microsoft
[lists the hybrid ML-KEM groups supported by Schannel](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later),
and they're disabled by default. Microsoft's
[post-quantum TLS FAQ](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389)
says they arrived in a 2026 update for Windows 11 24H2 and 25H2, and my build is newer than that. I used
`Enable-TlsEccCurve` to enable all three and rebooted.

I still don't know why none of them showed up in the MDM client's `ClientHello`. I'd like to repeat the test and compare
the MDM handshake with one from another Schannel client on the same machine. That would help narrow down whether the
issue is specific to MDM. In the meantime, if you're piloting hybrid TLS, look at the `supported_groups` extension in
the actual MDM check-in before you restrict what the server accepts.

## Windows could build an ML-DSA certificate chain

I created an ML-DSA-87 root certificate and leaf certificate with OpenSSL and copied both to the VM. Windows identified
the algorithm correctly, and once I trusted the root, it built the chain. I didn't try enrolling the device under an
ML-DSA CA. That's the test I'd run next on the certificate side.

{{< figure src="windows-post-quantum-scorecard.png" alt="Windows 11 MDM test results for TLS key exchange, device enrollment and renewal, SCEP keys, and ML-DSA certificate chain validation." >}}

## What I'd check before a rollout

I'd start with two devices and a new enrollment policy:

1. Enroll the first device under the new policy.
2. Let the second device, which enrolled under the old policy, renew under the new one.
3. Compare the public keys in the two certificates and the signatures on the two requests.

In my lab, testing only the freshly enrolled device would have convinced me the policy worked. If renewal behaves the
same way in production, I'd budget for re-enrollment, and I'd want to know how many devices that involves before putting
a date on the migration.

I tested one VM. I didn't test physical TPMs, Windows Server, or Autopilot enrollment. If you've seen the built-in
Windows MDM client offer a hybrid ML-KEM group, I'd love to know the Windows build number and how you enabled it.

## Further reading

- **[How to test a Windows NDES SCEP server](../test-ndes-scep-server/)**  
  Setting up a SCEP server to issue certificates to Windows devices.

- **[How to use TPM 2.0 to secure private keys](../how-to-use-tpm/)**  
  What a hardware-bound key is, and how keys are generated and stored in a TPM.

- **[Mutual TLS (mTLS) with Windows certificate store](../mtls-with-windows/)**  
  Using certificates from the Windows certificate store to authenticate a TLS client.

- **[mTLS vs HTTP signature faceoff: securing your APIs](../mtls-vs-http-signature/)**  
  Two ways a device can prove its identity to a server on every request.
