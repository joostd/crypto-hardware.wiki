# PIV

The NIST Personal Identity Verification (PIV) card interface.

See [NIST Special Publication 800-73-4](http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-73-4.pdf)

## Data Model

For interoperability, a PIV Card Application contains several data objects.

- The **Card Capability Container** (CCC)
- The **Card Holder Unique Identifier** (CHUID)

- **X.509 Certificate for PIV Authentication** (mandatory): authenticate the card and the cardholder, private key operations require a PIN or OCC verification	

- **X.509 Certificate for Card Authentication** (mandatory): supports physical access applications, private key operations performed without access control restrictions. 

- **X.509 Certificate for Digital Signature** (conditional): support document signing, protected with a “PIN Always” or “OCC Always” access rule, i.e. the PIN or OCC data must be submitted and verified every time immediately before a digital signature key operation. This ensures cardholder participation.

- **X.509 Certificate for Key Management** (conditional): support the use of encryption for the purpose of confidentiality. once the PIN or OCC data is submitted and verified, subsequent key management keyoperations can be performed without requiring the PIN or OCC data again. This enables multiple private key operations without additional cardholder consent.

## Key IDs

SSee Table 4b. PIV Card Application Key References

Key ID | Key Type
-------|---
 9a    | Authentication
 9b    | Application Administration
 9c    | Digital Signature
 9d    | Key Management
 9e	    | Card Authentication
 82-95 | Retired Key Management