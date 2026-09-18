Get hands-on to reinforce learning!

# BIAN Service Landscape
See [[BIAN-Service-Landscape]].

# NIST Post-Quantum Cryptography (PQC)
See [[NIST-Post‐Quantum-Cryptography-(PQC)]].

## Generate ML-DSA-87 Private (.pem), Public (.crt), PKCS12 (.p12) using OpenSSL
Tinker below with [OpenSSL 3.5 (or newer)](https://openssl-library.org/news/openssl-3.5-notes/).
![ML-DSA-87_PKCS12.png](https://github.com/koayact/D3js/blob/main/ML-DSA-87_PKCS12.png)

Screenshot of [ML-DSA-87_PublicKeyCertificate.crt](https://github.com/koayact/D3js/blob/main/ML-DSA-87_PublicKeyCertificate.crt) below on Windows 11 illustrates support for ML-DSA-87.

<img alt="ML-DSA-87_PublicKeyCertificate" src="https://github.com/user-attachments/assets/51bb53e8-b3ff-440f-8851-085f3aa3d977" />

While NIST finalized the FIPS 204 (ML-DSA-87) standard and modern Operating Systems including Microsoft Windows 11 (version 24H2 or newer), OpenSSL 3.5 and OpenJDK 24 (through <a href="https://openjdk.org/jeps/497">JEP 497</a>) added PCQ capabilities, many client applications including Adobe Acrobat remain a primary bottleneck. As of 16 September 2026, the generated [ML-DSA-87_PublicKeyCertificate.crt](https://github.com/koayact/D3js/blob/main/ML-DSA-87_PublicKeyCertificate.crt) cannot be imported into Adobe Acrobat as a valid certificate for PDF Digital Signatures.  This demonstrates the ecosystem lag.

<img alt="Adobe Acrobat 26 002 21901 ML-DSA-87 Unsupported Algorithm" src="https://github.com/user-attachments/assets/962d4918-14e4-4179-bf8f-17119fa492a8" />

Baseline shell-script [ML-DSA-87_usingOpenSSL.sh](https://github.com/koayact/D3js/blob/main/ML-DSA-87_usingOpenSSL.sh).
```bash
# OPTIONAL: Extract ML-DSA-87_PublicKey.pem from its Public Key Certificate
openssl x509 -in "${PQC_DIR}/ML-DSA-87_PublicKeyCertificate.crt" \
    -pubkey -noout > "${PQC_DIR}/ML-DSA-87_PublicKey.pem"
```

## Sign and Verify ML-DSA-87 using Java
Refer to <a href="https://github.com/koayact/D3js/blob/main/MLDSA87SignVerify.java">MLDSA87SignVerify.java</a> which uses the password-protected binary archive <a href="https://github.com/koayact/D3js/blob/main/ML-DSA-87_PKCS12.png">ML-DSA-87_PKCS12.p12</a>.  The `.p12` file contains both, the private key for `signer.sign()`; and the public key certificate for the `verifier.verify(signature)`.

<img alt="MLDSA87SignVerify.java" src="https://github.com/user-attachments/assets/07701fbf-6cb3-47ce-9bc1-ac6eb82d74d4" />

```bash
// OpenJDK 24 (or newer) added PCQ capabilities natively!  Below are keypoints to note.
import java.io.Console;                    // char[] password = console.readPassword("Enter PKCS#12 password: ");
import java.nio.charset.StandardCharsets;  // byte[] messageBytes = message.getBytes(StandardCharsets.UTF_8);
import java.security.KeyStore;             // KeyStore.getInstance("PKCS12");
import java.security.PrivateKey;           // if (!"ML-DSA".equalsIgnoreCase(privateKey.getAlgorithm()))
import java.security.PublicKey;            // if (!"ML-DSA".equalsIgnoreCase(publicKey.getAlgorithm()))
import java.security.Signature;            // Signature.getInstance("ML-DSA");
import java.security.cert.Certificate;     // PublicKey publicKey = certificate.getPublicKey();
```

Refer to <a href="https://github.com/koayact/D3js/blob/main/ML-DSA-87-SignedMessage.txt">ML-DSA-87-SignedMessage.txt</a> which embeds a message along with the ML-DSA-87 digital signature for verification.

<img alt="ML-DSA-87-SignedMessage.txt" src="https://github.com/user-attachments/assets/ad16d9ef-00a3-421d-ade1-77cee8e719e7" />
