# Background
On 13 August 2024, the National Institute of Standards and Technology (NIST) approved three Post-Quantum Cryptography (PQC) standards as Federal Information Processing Standards (FIPS):
| NIST FIPS | Algorithm | Security Category 5 Parameter Sets | Cryptographic Basis | Purpose |
| :--- | :--- |:--- |:--- |:---|
|<a href="https://doi.org/10.6028/NIST.FIPS.203">FIPS 203</a>|ML-KEM|ML-KEM-1024|Module-Lattice|Key establishment|
|<a href="https://doi.org/10.6028/NIST.FIPS.204">FIPS 204</a>|ML-DSA|ML-DSA-87|Module-Lattice|Digital signatures|
|<a href="https://doi.org/10.6028/NIST.FIPS.205">FIPS 205</a>|SLH-DSA|SLH-DSA-SHA2-256s<br>SLH-DSA-SHA2-256f<br>SLH-DSA-SHAKE-256s<br>SLH-DSA-SHAKE-256f|Stateless-Hash|Digital signatures|

# NIST FIPS 203 ML-KEM-1024
<a href="https://doi.org/10.6028/NIST.FIPS.203"> NIST FIPS 203 Module-Lattice-based Key-Encapsulation Mechanism Standard (ML-KEM)</a>, including ML-KEM-1024 (Security Category 5), a post-quantum key-encapsulation mechanism designed to establish shared cryptographic keys between communicating parties. ML-KEM-1024 is intended to provide a security strength comparable to approximately 256-bit symmetric cryptography against classical attacks, consistent with the NIST Security Category 5 target. 

In contrast, AES-256 is a symmetric encryption algorithm providing approximately 256-bit classical security against brute-force key-search attacks. ML-KEM-1024 is designed to resist both classical and quantum attacks, whereas AES-256 is generally considered to provide approximately 128-bit security against a sufficiently capable quantum computer using Grover's algorithm. Accordingly, ML-KEM-1024 and AES-256 are complementary cryptographic primitives rather than direct substitutes: ML-KEM-1024 establishes shared keys, while AES-256 encrypts data using those keys.

# NIST FIPS 204 ML-DSA-87
<a href="https://doi.org/10.6028/NIST.FIPS.204"> NIST FIPS 204 Module-Lattice-based Digital Signature Standard (ML-DSA)</a>, including ML-DSA-87 (Security Category 5), a post-quantum digital signature algorithm designed to provide substantially stronger resistance to quantum attacks than conventional public-key signature algorithms such as Rivest–Shamir–Adleman (RSA) with RSA-2048 and Elliptic-Curve Cryptography (ECC) with P-256 (also known as secp256r1).  

ECC P-256 is widely used in blockchain platforms including <a href="https://github.com/corda/corda/blob/release/os/4.15/core/src/main/kotlin/net/corda/core/crypto/Crypto.kt">R3 Corda</a>, <a href="https://github.com/hyperledger/fabric/blob/main/internal/cryptogen/csp/csp.go">HyperLedger Fabric</a>, and <a href="https://github.com/besu-eth/besu/blob/main/crypto/algorithms/src/main/java/org/hyperledger/besu/crypto/AbstractSECP256.java">HyperLedger Besu (Ethereum-based variant)</a> systems. ML-DSA-87 provides a NIST Security Category 5 security target, whereas RSA-2048 and P-256 are generally associated with lower classical security levels and are vulnerable to sufficiently capable quantum computers running Shor's algorithm.

# NIST FIPS 205 SLH-DSA with SHA-256/SHAKE-256
<a href="https://doi.org/10.6028/NIST.FIPS.205"> NIST FIPS 205 Stateless-Hash-based Digital Signature Standard (SLH-DSA)</a>,
including SLH-DSA-SHA2-256s, SLH-DSA-SHA2-256f, SLH-DSA-SHAKE-256s, and SLH-DSA-SHAKE-256f, provides post-quantum digital signatures based on cryptographic hash functions rather than the lattice-based assumptions used by ML-DSA. All four of these parameter sets target NIST Security Category 5, corresponding to a security-strength target broadly comparable to 256-bit symmetric cryptography against classical attacks.

SLH-DSA consequently provides an important cryptographic-diversity alternative to ML-DSA: ML-DSA derives its security from structured lattice problems, whereas SLH-DSA derives its security primarily from cryptographic hash functions. This difference is particularly relevant to post-quantum migration strategies because a future cryptanalytic weakness affecting lattice-based constructions would not necessarily translate into a corresponding weakness in hash-based signatures.

# NIST CMVP for FIPS 140-3 Standards Certification
As of 16 September 2026, a search of the <a href="https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules/search/all">NIST Cryptographic Module Validation Program (CMVP)</a> database found NO vendor-specific FIPS 140-3 certificate listing post-quantum cryptography (i.e., ML-KEM or ML-DSA or SLH-DSA) among its approved algorithms.

Post-quantum cryptography inclusion should NOT be confused with a blanket certification of every vendor implementation.  Verify against the current CMVP database again before relying on specific-vendor's statement for compliance or procurement decisions.