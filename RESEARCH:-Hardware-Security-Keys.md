YubiKeys and other hardware security keys are physical devices that generate One-Time Passwords (OTP) or use FIDO2/WebAuthn for authentication. YubiKeys can work offline for OTP generation or through WebAuthn for local authentication.

Compatibility:
YubiKeys support WebAuthn and FIDO2, which can be integrated into PWAs.

Feasibility for TripleCrypt:
Yes, TripleCrypt can use YubiKeys, especially through the WebAuthn API, as they support offline operations and can be used to authenticate the user before unlocking encrypted files.

How It Works:
When using YubiKey in FIDO2/WebAuthn mode, the user plugs the YubiKey into their device, and the PWA uses the WebAuthn API to verify their identity. The YubiKey generates a unique keypair locally, which can be used to unlock the encryption key.

QUESTIONS:
(1) Suppose a user has used a FIDO2 hardware security key to encrypt their secrets with TripleCrypt on host device "A". How would they use that key to decrypt their secrets on TripleCrypt host device "B", such as when needing to access a backup file because "A" is lost/broken?
(2) Which brand of FIDO2 keys are highest security? 
[A: Yubico, Google Titan, Feitian MultiPass K13, and SoloKeys, are top brands.]
(3) Is it safe to buy FIDO2 keys on Amazon, or best to go directly to the manufacturer? 
[A: Amazon is ok, but check that reseller is an official/authorized dealer and check security seals on packaging. There have been cases of tampering.]