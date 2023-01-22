- OPTIGA is trademark owned by Infineon for embedded security solutions
- Example subcategories:
  - Optiga TPM for Trusted Platform Modules
  - Optima Trust for small devices

Optima Trust family:
- Optiga Trust B and E, for device authentication and brand protection
- Optiga Trust P, for Java Card applications
- Optiga Trust X, and M for connected devices

# Optiga Trust-M

## experiments

Hardware:

- [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)
- [SparkFun Qwiic HAT for Raspberry Pi](https://www.sparkfun.com/products/14459)
- [Adafruit Infineon Trust M Breakout Board - STEMMA QT / Qwiic](https://www.adafruit.com/product/4351)


OPTIGA Trust M is the next generation of Trust X.

- TODO: differences M X E
- TODO: differences v1 and v3


features:

- RSA 1K/2K
- ECC NIST P256/P384
- SHA-256
- TRNG, DRNG
- 4.5K of user memory.

## Shielded Connection

- Pi is connected to OPTIGA Trust M via I2C.
- Secure I2C channel between OPTIGA Trust M and host controller.
- V3 only (not available in V1)

See
[OPTIGA™ Trust M: Shielded connection – KBA235350](https://community.infineon.com/t5/Knowledge-Base-Articles/OPTIGA-Trust-M-Shielded-connection-KBA235350/ta-p/354380)

## breakout

breakout board for
[OPTIGA™ TRUST M SLS32AIA](https://www.infineon.com/cms/en/product/security-smart-card-solutions/optiga-embedded-security-solutions/optiga-trust/optiga-trust-m-sls32aia/)

[Data sheet](https://www.infineon.com/dgdl/Infineon-OPTIGA%20TRUST%20M%20SLS32AIA-DataSheet-v03_40-EN.pdf?fileId=5546d4626c1f3dc3016c853c271a7e4a)


# Infineon Software

- [i2c-utils-optiga-trust](https://github.com/Infineon/i2c-utils-optiga-trust)
- [optiga-trust-m](https://github.com/Infineon/optiga-trust-m)
- [linux-optiga-trust-m.git](https://github.com/Infineon/linux-optiga-trust-m)
- [pkcs11-optiga-trust-m](https://github.com/Infineon/pkcs11-optiga-trust-m)
- [python-optiga-trust](https://github.com/Infineon/python-optiga-trust)

Prepare with

	sudo apt update
	sudo apt upgrade
	sudo apt install -y git

# i2c-utils-optiga-trust

Utilities to work with Infineon I2C protocol used within the OPTIGA™ Trust family of devices

	git clone https://github.com/Infineon/i2c-utils-optiga-trust
	cd i2c-utils-optiga-trust/
	make
	bin/trustx_scan 

Default I2C port is 0x30

note that i2cdetect does not detect this port for some reason.

# linux-optiga-trust-m

Linux tools and examples for OPTIGA™ Trust M1/M3 security solution

Dependencies:

	sudo apt-get install libssl-dev

build:

	git clone --recurse-submodules https://github.com/Infineon/linux-optiga-trust-m.git
	cd linux-optiga-trust-m/
	make

Install:

	sudo make install

- Create symbolic link to the openssl engine /usr/lib/arm-linux-gnueabihf/engines-1.1/trustm_engine.so
- Create symbolic link to trustx_lib /usr/lib/arm-linux-gnueabihf/libtrustm.so

Also:

- `scripts/misc/write_default_shared_secret.sh` write a default shared secret to file `binary.dat` and writes it to register 0xe140
- use flag `-X` to disable shielded connection

libtrustm.so

### chip info

```
$ bin/trustm_chipinfo
Read Chip Info [0xE0C2]: Success.
========================================================
CIM Identifier             [bCimIdentifer]: 0xcd
Platform Identifer   [bPlatformIdentifier]: 0x16
Model Identifer         [bModelIdentifier]: 0x33
ID of ROM mask                  [wROMCode]: 0x8401
Chip Type                    [rgbChipType]: 0x00 0x1c 0x00 0x01 0x00 0x00
Batch Number              [rgbBatchNumber]: 0x0a 0x09 0x1b 0x5c 0x00 0x0b
X-coordinate              [wChipPositionX]: 0x009a
Y-coordinate              [wChipPositionY]: 0x005d
Firmware Identifier [dwFirmwareIdentifier]: 0x80101071
Build Number                 [rgbESWBuild]: 08 09

Chip software build: 
OPTIGA(TM) Trust M rev.1; Firmware Version: 1.30.809
========================================================
```


binaries

simpleTest_Client
simpleTest_Server
trustm_cert
trustm_chipinfo
trustm_data
trustm_ecc_keygen
trustm_ecc_sign
trustm_ecc_verify
trustm_engine.so
trustm_errorcode
trustm_hkdf
trustm_hmac
trustm_hmac_verify_Auth
trustm_metadata
trustm_monotonic_counter
trustm_protected_update
trustm_protected_update_aeskey
trustm_protected_update_data
trustm_protected_update_ecckey
trustm_protected_update_rsakey
trustm_read_data
trustm_readmetadata_data
trustm_readmetadata_private
trustm_readmetadata_status
trustm_read_status
trustm_rsa_dec
trustm_rsa_enc
trustm_rsa_keygen
trustm_rsa_sign
trustm_rsa_verify
trustm_symmetric_dec
trustm_symmetric_enc
trustm_symmetric_keygen

## OpenSSL Engine

	$ openssl rand -engine trustm_engine -hex 4
	engine "trustm_engine" set.
	aeb21a0b


# pkcs11-optiga-trust-m

A PKCS#11 Interface implementation for OPTIGA™ Trust M

	sudo apt-get install cmake libssl-dev libusb-1.0-0-dev
	sudo apt-get install libcunit1-dev libpthread-stubs0-dev
	git clone --recursive https://github.com/Infineon/pkcs11-optiga-trust-m
	cd pkcs11-optiga-trust-m/
	mkdir build
	cd build
	cmake ..
	make
	file ../lib/liboptigatrust-i2c-linux-pkcs11.so 

## tests

	cd test/projects/raspberry_pi3/
	mkdir lib
	make # linker fails, try manually:
	cc -o "./lib//OPTIGA_Trust_M_PKCS11_Test_i2c" "./lib//"*.o -L./lib/ -L/home/pi/pkcs11-optiga-trust-m/lib -lrt -lm -lpthread -lssl -lcrypto -lcunit -loptigatrust-i2c-linux-pkcs11

## Test with opensc-pkcs11 tool

	sudo apt install opensc-pkcs11
	sudo apt install opensc 
	pkcs11-tool --module ../../../lib/liboptigatrust-i2c-linux-pkcs11.so -L
	# segmentaion fault (probably calling a not_implemented function)

See also
https://github.com/Infineon/pkcs11-optiga-trust-m/issues/2

#  python-optiga-trust

https://github.com/Infineon/python-optiga-trust


    pip install --upgrade pip
    sudo apt install rustc
    pip install optigatrust

docs:

https://infineon.github.io/python-optiga-trust/

example code:


```
import optigatrust as optiga
from optigatrust import objects, crypto
import json

chip = optiga.Chip()
chip.current_limit = 15

ecc_key_0 = objects.ECCKey(0xe0f0) 

print('Pretty metadata: {0}'.format(json.dumps(ecc_key_0.meta, indent=4)))

public_key, private_key = crypto.generate_pair(ecc_key_0, curve='secp256r1', export=True)

print('Pulic Key = {0}, Privat key = {1}'.format(public_key, private_key))
```





# optiga-trust-m

OPTIGA™ Trust M Software Framework

- Docs: [https://infineon.github.io/optiga-trust-m/](https://infineon.github.io/optiga-trust-m/)
including the [Solution Reference Manual](https://github.com/Infineon/optiga-trust-m/blob/develop/documents/OPTIGA_Trust_M_Solution_Reference_Manual_v3.50.pdf).
- Wiki: [https://github.com/Infineon/optiga-trust-m/wiki/](https://github.com/Infineon/optiga-trust-m/wiki/)

