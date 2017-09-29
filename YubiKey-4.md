# Yubikey 4

The YubiKey supports the NIST Personal Identity Verification (PIV) card interface. See [PIV](PIV.md).

## Java

### Code signing (jar)

see also [Android code signing](https://developers.yubico.com/PIV/Guides/Android_code_signing.html)

- yubikey 4 with PIV enabled
- Tools `yubico-piv-tool`, `opensc`, `jarsigner`, `keytool`

Versions

	$ which yubico-piv-tool 
	/usr/local/bin/yubico-piv-tool
	$ yubico-piv-tool -V
	yubico-piv-tool 1.4.3

	$ which opensc-tool
	/usr/local/bin/opensc-tool
	$ opensc-tool --version
	OpenSC-0.17.0-35-g5882df7, rev: 5882df7, commit-time: 2017-09-0410:58:31 +0200

	$ which jarsigner
	/usr/bin/jarsigner
	$ which keytool
	/usr/bin/keytool

A YubiKey 4 holds 24 PIV [certificates slots](https://developers.yubico.com/PIV/Introduction/Certificate_slots.html). 
Different slots have different PIN policies. Slot 9c is used for Digital Signatures (of documents, files, executables). Its PIN policy requires the user PIN for any private key (i.e. sign) operation to ensure cardholder participation.

Slots can store RSA 1024, RSA 2048, or ECC secp256r1 keys.

The maximum size of stored objects is 3049 bytes for current versions of the YubiKey 4 (2025 bytes for the YubiKey NEO).

## YibiKey 4

Insert a brand new YubiKey 4. 

A PIV-enabled YubiKey has a PIN, a PUK and a 24-byte 3DES Management Key (in slot 9B).
The default values are as follows

- the management key (`--key`) is `010203040506070801020304050607080102030405060708`
- the PIN (`--pin`) is `123456`
- the PUK is `12345678`

The management key is required for operations that modify the state of the PIV application.


	dd if=/dev/random bs=1 count=24 2>/dev/null | xxd -p
	
Ensure CCID mode is enabled

	$ yubico-piv-tool -a list-readers
	Yubico Yubikey 4 OTP+U2F+CCID

and check the PIV application version

	$ yubico-piv-tool -a version
	Application version 4.3.5 found.

status

	$ yubico-piv-tool -a status 
	CHUID:	No data available
	CCC:	No data available
	PIN tries left:	3

Import key and certificate (TODO change to slot 9c)

	$ yubico-piv-tool -s 9a -a import-key -a import-cert -i tiqr_release.p12 -K PKCS12
	Enter Password: 
	Successfully imported a new private key.
	Successfully imported a new certificate.

## PKCS#11

YKCS11 is a PKCS#11 module for the YubiKey.

OSX location: `$(brew --prefix yubico-piv-tool)/lib/libykcs11.a`

Some [caveats](https://developers.yubico.com/yubico-piv-tool/YKCS11_release_notes.html)

Also possible: OpenSC PKCS11

File `pkcs11_java.cfg`

	name = OpenSC-PKCS11
	description = SunPKCS11 via OpenSC
	library = /usr/local/lib/opensc-pkcs11.so
	slotListIndex = 0
	
Note that the slot index is mapped from PIV to PKCS#11 as follows:

p11| PIV
---|---
0  | 9a
1  | 9e
2  | 9c
3  | 9d
 

Check (use the default PIN)

	$ keytool \
		-providerClass sun.security.pkcs11.SunPKCS11 \
		-providerArg pkcs11_java.cfg \
		-keystore NONE -storetype PKCS11 \
		-list
	Enter keystore password:  
	
	Keystore type: PKCS11
	Keystore provider: SunPKCS11-OpenSC-PKCS11
	
	Your keystore contains 1 entry
	
	Certificate for PIV Authentication, PrivateKeyEntry, 
	Certificate fingerprint (SHA1): B6:84:97:A4:F3:30:09:41:79:B6:3F:A2:D9:A8:FD:35:9E:1D:2C:2A

Sign:

	jarsigner -tsa http://timestamp.digicert.com \
		-providerClass sun.security.pkcs11.SunPKCS11 \
		-providerArg pkcs11_java.cfg \
		-keystore NONE -storetype PKCS11 \
	hello.jar "Certificate for PIV Authentication"

# Sources

- [Load and use Android code signing certificate]
  (https://developers.yubico.com/PIV/Guides/Android_code_signing.html)
- [Device setup]
  (https://developers.yubico.com/PIV/Guides/Device_setup.html)
- [Yubico PIV tool]
  (https://developers.yubico.com/yubico-piv-tool/)
- [PIN and Management Key]
  (https://developers.yubico.com/yubikey-piv-manager/PIN_and_Management_Key.html)