# Cryptography
A practical, hands-on cryptography lab demonstrating symmetric encryption and decryption using the Advanced Encryption Standard (AES) in CyberChef.
Here is a structured report based on your practical encryption exercise in CyberChef. You can copy and paste this text directly into a file to upload to GitHub!

---

# Practical Cryptography Lab: Symmetric Encryption and Decryption

## 1. Project Overview

This project demonstrates the core concepts of symmetric cryptography using the **Advanced Encryption Standard (AES)** algorithm. The objective was to successfully encrypt a plaintext message into ciphertext and then reverse the process back into the original message using identical secret keys.

---

## 2. Cryptographic Parameters Used

To ensure secure and valid AES encryption, the following specific parameters were configured within [CyberChef](https://gchq.github.io/CyberChef/):

| Parameter | Type / Format | Value Used | Description |
| --- | --- | --- | --- |
| **Algorithm** | AES-128 (CBC Mode) | Standard | The block cipher standard used for securing data. |
| **Secret Key** | UTF8 | `1234567890123456` | A 16-character (128-bit) private key used for both locking and unlocking. |
| **Initialization Vector (IV)** | UTF8 | `1234567890123456` | A 16-character random block ensuring the same text doesn't produce identical ciphertext. |

---

## 3. Step-by-Step Execution Results

### Phase 1: Encryption (Locking the Data)

* **Input Plaintext:** `welcome`
* **Operation:** `AES Encrypt`
* **Resulting Ciphertext (Hex):** ```text
d95651edb36e8790166f693e322ab619
```

```



> **Observation:** The short, readable 7-letter word was successfully scrambled into a 32-character hexadecimal string. Without the key, the original message is completely obscured.

### Phase 2: Decryption (Unlocking the Data)

* **Input Ciphertext:** `d95651edb36e8790166f693e322ab619`
* **Operation:** `AES Decrypt`
* **Resulting Output:** `welcome`

> **Observation:** By applying the exact same **Key** and **IV** configuration, the mathematical operation perfectly reversed the scramble, retrieving the original plaintext.

---

## 4. Key Takeaways

1. **Symmetric Consistency:** Symmetric encryption requires both parties to share and maintain absolute secrecy of the exact same key.
2. **Data Integrity:** Changing even a single digit of the ciphertext or key during decryption results in a completely broken or corrupted output, proving that encryption protects against unauthorized tampering.
