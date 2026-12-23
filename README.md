# Tampered Records Case Kit

Three copies of the **official Blockcerts sample certificate** for the lesson *Analyse Cases of Tampered Records*. No coding, wallet or account needed.

| File | What changed | Expected verifier result |
| --- | --- | --- |
| `sample-certificate.json` | Nothing. Official sample from [cert-verifier-js](https://github.com/blockchain-certificates/cert-verifier-js) (`test/fixtures/v2/mainnet-valid-2.0.json`, MIT licence). | **Verified** |
| `sample-certificate-edited.json` | One letter of the name: `Arhontidis` to `Arhontidiz`. | **Computed hash does not match remote hash** |
| `sample-certificate-edited-rehashed.json` | Same edit, and the file's `targetHash` rewritten to the new hash. | **Invalid Merkle Receipt. Proof hash did not match Merkle root** |

## Try it

1. Click **Code → Download ZIP** and unzip it.
2. Open [blockcerts.org](https://www.blockcerts.org/) and scroll to the verifier.
3. Upload one file at a time. Wait 10–30 seconds for every step to finish.

The verifier needs the internet to fetch the Bitcoin transaction ([2378076e…, block 508180](https://blockstream.info/tx/2378076e8e140012814e98a2b2cb1af07ec760b239c1d6d93ba54d658a010ecd)) and the issuer's public keys. The certificate is a sample for education. It is not an MIT diploma, and it names a sample recipient, not a real graduate.

## What this does and doesn't show

It shows that a hash anchored on a blockchain makes **later edits** detectable. It doesn't show that the certificate was **true** when issued, or that the issuer is a real university. Those need checks outside the blockchain.
