# A Guide to Security Notions in Modern Encryption: IND-CPA, IND-CCA1, and IND-CCA2

## IND-CPA (Indistinguishability under Chosen Plaintext Attack)

Simple Example: The Color Guessing Game
Imagine you have 2 locked boxes: Box A (red) and Box B (blue). You can't see inside them.

The Game:

1. You can ask to see encrypted versions of any colors you want (chosen plaintext)
2. Then I randomly pick either Box A or Box B and give you its encrypted contents
3. You must guess which box I picked

```
Insecure Example (like ECB mode):

If you ask for encryption of RED → you get "XYZ123"
If you ask for encryption of BLUE → you get "ABC789"

Now when I give you encrypted box contents "XYZ123"
You instantly know it's Box A (RED)

Secure Example (IND-CPA secure):

Each encryption is randomized:
RED → "KJ78" or "MN92" or "PL15" (different each time)
BLUE → "QW34" or "RT67" or "YU89" (different each time)

When you get "MN92", you can't tell if it's RED or BLUE
because you've never seen this exact ciphertext before
```

Key insight: In IND-CPA, even after seeing many plaintext-ciphertext pairs, you can't tell which message was encrypted.

## IND-CCA (Indistinguishability under Chosen Ciphertext Attack)

Simple Example: The Magic Box with Self-Destruct

Same color guessing game, but now:

Additional Rule: You can ask me to decrypt any ciphertext EXCEPT the challenge one (it self-destructs after the challenge)

```
Insecure Example (malleable encryption):

You see challenge ciphertext: "MN92"
You can't ask to decrypt "MN92" directly (self-destruct)
But you modify it slightly: "MN93"
I decrypt "MN93" and tell you it's RED
Now you know "MN92" must also be RED (since small change preserved meaning)

Secure Example (IND-CCA secure):

Encryption includes authentication/tamper-proofing:
"MN92" has a MAC (message authentication code)
If you modify it to "MN93", the MAC verification fails
I just say "Invalid ciphertext" - no decryption result
You learn nothing about "MN92"

```
Key insight: In IND-CCA, even if you can decrypt other ciphertexts (but not the target), you still can't determine what the target ciphertext contains.

---
### Real-World Analogies
IND-CPA Analogy: The Opaque Envelopes
You see me put letters in opaque envelopes. Even though you know I sometimes write "ATTACK" and sometimes "RETREAT", when I hand you a sealed envelope, you can't tell which one it contains.

IND-CCA Analogy: Tamper-Evident Seals
Same as above, but now envelopes have tamper-evident seals. You can ask me to open other envelopes (even ones you bring), but if you try to tamper with the target envelope to make it look like another one, the seal breaks and I refuse to open it.


### CPA (Chosen Plaintext Attack)
Access: Can encrypt arbitrary messages

IND-CPA: Standard encryption security (AES-CBC, etc.)

```
Attacker can: Get encryptions of ANY plaintext they want
Attacker can't: Get ANY decryptions
Result: Can't distinguish challenge ciphertext
```

### CCA1 (Chosen Ciphertext Attack - "Lunchtime Attack")
Access: Can decrypt BEFORE seeing challenge, but not after

IND-CCA1: Security against pre-challenge decryption queries
```
Attacker can:
- Phase 1: Get decryptions of ANY ciphertext
- Phase 2: See challenge ciphertext
- Phase 3: Can ONLY encrypt new messages (no more decryptions)

Named "lunchtime" because attacker has decryption access before challenge (like during lunch break), but loses it afterward
```

### CCA2 (Adaptive Chosen Ciphertext Attack)
Access: Can decrypt anytime EXCEPT the challenge ciphertext

IND-CCA2: Strongest standard notion (what people usually mean by "CCA secure")

```
Attacker can:
- Before challenge: Get ANY decryptions
- After challenge: Get ANY decryptions EXCEPT challenge ciphertext
- Can adaptively choose ciphertexts based on previous responses
```


---

### Real-World Usage

| Security Level | What it prevents | Used in |
|----------------|------------------|---------|
| IND-CPA | Pattern recognition, frequency analysis | Disk encryption, TLS 1.2 |
| IND-CCA1 | Lunchtime attacks, some side-channel | Some smart cards |
| IND-CCA2 | Adaptive attacks, padding oracles | TLS 1.3, modern crypto |

---

### Security Hierarchy

```
IND-CPA < IND-CCA1 < IND-CCA2
(least secure)         (most secure)

IND-CPA: Can't learn from chosen plaintexts
IND-CCA1: Can't learn from chosen plaintexts OR chosen ciphertexts (before challenge)
IND-CCA2: Can't learn from chosen plaintexts OR chosen ciphertexts (anytime except target)

IND-CPA:  [Encrypt anything] → Challenge → [Encrypt anything]
                              (No decryption ever)

IND-CCA1: [Decrypt anything] → Challenge → [Encrypt only]
                              (Decryption stops here)

IND-CCA2: [Decrypt anything] → Challenge → [Decrypt anything except target]
                              (Decryption continues adaptively)



Strongest
    ↑
IND-CCA2 / NM-CCA2
    ↑
IND-CCA1 / NM-CCA1
    ↑
IND-CPA / NM-CPA
    ↑
Semantic Security
    ↑
(EAV - eavesdropping only)
Weakest
```

Simple takeaway:

IND-CPA: Randomization prevents pattern matching

IND-CCA: Authentication prevents ciphertext manipulation

