%%%
title = "Blind BBS Signatures"
abbrev = "Blind BBS Signatures"
ipr= "trust200902"
area = "Internet"
workgroup = "CFRG"
submissiontype = "IETF"
keyword = [""]

[seriesInfo]
name = "Internet-Draft"
value = "draft-irtf-cfrg-bbs-blind-signatures-latest"
status = "informational"
stream = "IETF"

[[author]]
initials = "V."
surname = "Kalos"
fullname = "Vasilis Kalos"
#role = "editor"
organization = "MATTR"
  [author.address]
  email = "vasilis.kalos@mattr.global"

[[author]]
initials = "G."
surname = "Bernstein"
fullname = "Greg M. Bernstein"
#role = "editor"
organization = "Grotto Networking"
  [author.address]
  email = "gregb@grotto-networking.com"
%%%

.# Abstract

This document defines an extension to the BBS Signature scheme that supports blind digital signatures, i.e., signatures over messages not known to the Signer.

{mainmatter}

# Introduction

Blind signatures are cryptographic protocols that allow for a signer to create a signature over content without actually knowing the content. They form a useful cryptographic primitive particularly in situations that are privacy sensitive. The concept has existed for quite some time and is well explained in Chaum's 1985 popular article "Security without identification: transaction systems to make big brother obsolete" [@Chaum85]. In [@RFC9474], "RSA Blind Signatures", the RSA signature scheme was extended to provide for blind signing. In this document the BBS digital signature scheme, as defined in [@!I-D.irtf-cfrg-bbs-signatures], is extended to provide blind BBS signatures.

Like BBS signatures blind BBS signatures work with a three party model of *Signer*, *Prover*, and *Verifier*. The blind BBS protocol defined here has the following useful properties:

1. Provides a signature over an ordered set of messages from the *Prover* that are kept secret from the *Signer* via a statistically hiding cryptographic commitment.
2. The *Signer* will produce a signature for the *Prover*, only if the later can prove knowledge of the set of messages they choose. This will be done through a zero-knowledge proof-of-knowledge of the ordered set of secret *Prover* messages. The *Signer* will not issue a signature without this proof of knowledge.
3. The Blind BBS signature produced is of the same size as current BBS signatures based on the same elliptic curve.
4. In addition to the *Prover* provided secret messages, the *Signer* can optionally sign over an additional ordered set of messages of their choosing. This is sometimes know as a "partially blind" signature.
5. Using the Blind BBS signature created by the *Signer* the *Prover* can disclose any subset of both the secret *Prover* messages or the *Signer*'s messages and prove that these were in the signed sets.
6. Without knowledge of the ordered set of secret messages no selective disclosure proof can be generated even solely for a subset of the *Signer* messages. (within the security assumptions of the BBS signature scheme).

While the core BBS protocol allows a prover to either disclose or withhold a message from a verifier, this specification allows for **committed disclosure** of a message [@Vision2025]. In this case, the prover provides a commitment (computationally binding and perfectly hiding) to the message along with proof that the commitment corresponds to a particular message in the signature. This enables a prover to demonstrate properties of credential attributes without revealing the underlying attribute values.

The idea behind this committed-disclosure extension for BBS is that it also accommodates further zero-knowledge proof (ZKP) extensions for predicate proofs -- e.g. range proofs or different pseudonyms -- in a modular, plug-and-play style. Such extensions are out of scope of this specification.

## Blind BBS Protocol Overview

The presented protocol, compared to the scheme defined in [@!I-D.irtf-cfrg-bbs-signatures], introduces an additional communication step between the *Prover* and the *Signer*. An overview of the protocol is given below.

1. The *Prover* will start by constructing a "hiding" commitment to the ordered set of messages they want to get a signature on (i.e., a commitment which reveals no information about the committed values), together with a proof of correctness of that commitment.
2. The *Prover* will send the (commitment, proof) pair to the *Signer*, who, upon receiving the pair, will attempt to verify the commitment's proof of correctness.
3. If successful, they will use it in generating a blind BBS signature over the messages committed by the *Prover*, including the *Signer*'s own messages if any.
4. The *Signer* will send the blind signature along with its additional ordered messages (if any) to the *Prover*
5. The *Prover* can choose to selectively disclose or commit to any subset of either its own messages, kept secret from the *Signer* and messages provided by the *Signer* in the signature. They also furnish a ZKP that the these disclosed messages were included in the signature.
6. The *Verifier* verifies the proof received from the *Prover* based on the *Signer*'s public key.

Note: Cryptographic *commitments* are used for two distinct purposes in this specification. One, as a mechanism for the prover to get a blind signature from an signer, i.e., the prover is getting a signature over some data it is not revealing to the signer. And, two, as mechanism to furnish less information from the prover to the verifier by providing a commitment along with a ZKP about that commitment.  For example, instead of providing a date of birth, the prover provides a commitment to that date of birth along with ZKP that indicates that the provers age lies in a particular range.

Below is a basic diagram describing the main entities involved in the scheme.
!---
~~~ ascii-art
 (3) Blind Sign                                          (1) Commit
     +-----                                                +-----
     |    |                                                |    |
     |    |                                                |    |
     |   \ /                                               |   \ /
  +----------+                                          +-----------+
  |          |                                          |           |
  |          |                                          |           |
  |          |<-(2)* Commitment + Proof of Correctness--|           |
  |  Signer  |                                          |   Prover  |
  |          |--(4)* Send signature + msgs + coms------>|           |
  |          |                                          |           |
  |          |                                          |           |
  +----------+                                          +-----------+
                                                              |
                                                              |
                                                              |
                                                      (5)* Send proof
                                                              +
                                                       disclosed msgs
                                                              |
                                                              |
                                                             \ /
                                                        +-----------+
                                                        |           |
                                                        |           |
                                                        |           |
                                                        |  Verifier |
                                                        |           |
                                                        |           |
                                                        |           |
                                                        +-----------+
                                                           |   / \
                                                           |    |
                                                           |    |
                                                           +-----
                                                      (6) ProofVerify
~~~
!---
Figure: Basic diagram capturing the main entities involved in using the scheme.

**Note** The protocols implied by the items annotated by an asterisk are out of scope for this specification

This document, in addition to defining the operation for creating and verifying a commitment, also details a core signature generation operation, different from the one presented in [@!I-D.irtf-cfrg-bbs-signatures], meant to handle the computation of the blind signature. The document will also define a new BBS Interface, which is needed to handle the different inputs, i.e., messages committed by the *Prover* or chosen by the Signer etc.. Signature verification uses the BBS core operation; the proof operations are defined in this document.

## Example Blind BBS Applications

By allowing the *Prover* to acquire a valid signature over messages not known to the Signer, blind signatures address some limitations of their plain digital signature counterparts. In the BBS Signature scheme, knowledge of a valid signature and set of signed messages allows generation of BBS proofs. As a result, a signature compromise (for example by a Signer database leakage, a phishing attack etc.,) can lead to impersonation of the *Prover* by malicious actors (especially in cases involving "long-lived" signatures, as in digital credentials applications etc.,). Using Blind BBS Signatures on the other hand, the *Prover* can commit to a secret message (for example, a private key) before issuance, guaranteeing that no one will be able to generate a valid BBS proof without knowledge of that secret message.

Furthermore, applications like Privacy Pass ([@I-D.ietf-privacypass-protocol]) may require a signature to be "scoped" to a specific audience or session (as to require "fresh" signatures for different sessions etc.,). However, simply sending an audience or session identifier to the Signer (to be included in the signature), will compromise the privacy guarantees that these applications try to enforce. Using blind signing, the Prover will be able to require signatures bound to those values, without having to reveal them to the Signer.

## Example Committed Disclosure Applications

Privacy is enhanced via the **committed disclosure** mechanism along with an external ZKP proof of some predicate. In this case rather than selectively disclosing a signed message to the verifier the prover provides a (computationally binding and perfectly hiding) commitment along with a ZKP concerning some aspect (the predicate) of the committed value.

For an example, consider a prover who must demonstrate that they are over 18 years old. Rather than revealing the credential attribute containing their date of birth, the prover generates a proof consisting of:

1. A BBS presentation proof according to step 5 of (#blind-bbs-protocol-overview), in which the corresponding attribute remains hidden,
2. The commitment `C` as part of the above proof,
3. A proof of knowledge of the opening of `C`, together with a proof that the committed value is equal to the hidden message contained in the BBS signature,
4. An additional range proof `P` showing that the committed birth date in `C` corresponds to an age greater than or equal to 18.

The generation of predicate proofs (item 4) is outside the scope of this specification. However, this specification defines:

* How Pedersen commitments are generated for attributes subject to predicates (item 2),
* How equality proofs between committed values and credential attributes are constructed (item 3).

For this reason, the `BlindProofGen` procedure outputs, in addition to the proof `proof` sent to the verifier, the tuple `add_zkp_info`, containing the committed messages and the opening information required to reconstruct Pedersen commitments. This information is never sent to the verifier. Instead, it is retained by the prover and later used to generate predicate proofs.

Committed disclosure allows for the modular addition of proving possession of a device key, range proofs, and pseudonyms as discussed in [@Vision2025]. These would all be implemented as an additional predicate ZKP along with the committed disclosure ZKP specified here.

## Terminology

Terminology defined by [@!I-D.irtf-cfrg-bbs-signatures] applies to this draft.

Additionally, the following terminology is used throughout this document:

blind\_signature
: The blind digital signature output.

commitment
: A point of G1, representing a Pedersen commitment ([@P91]) constructed over a vector of messages, as described e.g., in [@BG18].

committed\_messages
: A list of messages committed by the Prover to a commitment.

commitment\_proof
: A zero knowledge proof of correctness of a commitment: a proof of knowledge of an opening of the commitment, encoded as a compact non-interactive argument (NARG) string of [@!I-D.irtf-cfrg-sigma-protocols] (see (#commitment-proof-relation) and (#commitment-fiat-shamir)).

secret\_prover\_blind
: A random scalar used to blind (i.e., randomize) the commitment constructed by the prover.

signer\_blind
: A random scalar used by the signer to optionally re-blind the received commitment.

NONE
: An empty function input indicator, used to specify that one of the OPTIONAL inputs of a procedure is not provided by the calling operation.

## Notation

Notation defined by [@!I-D.irtf-cfrg-bbs-signatures] applies to this draft.

Additionally, the following notation and primitives are used:

list.append(elements)
: Append either a single element or a list of elements to the end of a list, maintaining the same order of the list's elements as well as the appended elements. For example, given `list = [a, b, c]` and `elements = [d, a]`, the result of `list.append(elements)` will be `[a, b, c, d, a]`.

# Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [@!RFC2119] [@!RFC8174] when, and only when, they appear in all capitals, as shown here.

# BBS Signature Scheme Operations

This document makes use of various operations defined by the BBS Signature Scheme document [@!I-D.irtf-cfrg-bbs-signatures]. For clarity, whenever an operation will be used defined in [@!I-D.irtf-cfrg-bbs-signatures], it will be prefixed by "BBS." (e.g., "BBS.CoreVerify" etc.). More specifically, the operations used are the following:

- `BBS.CoreVerify`: Refers to the `CoreVerify` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 3.6.2].
- `BBS.create_generators`: Refers to the `create_generators` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.1.1].
- `BBS.calculate_random_scalars`: Refers to the `calculate_random_scalars` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.2.1].
- `BBS.hash_to_scalar`: Refers to the `hash_to_scalar` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.2.2].
- `BBS.calculate_domain`: Refers to the `calculate_domain` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.2.3].
- `BBS.serialize`: Refers to the `serialize` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.2.5.1].
- `BBS.signature_to_octets`: Refers to the `signature_to_octets` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.2.5.2].
- `BBS.octets_to_signature`: Refers to the `octets_to_signature` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.2.5.3].
- `BBS.octets_to_pubkey`: Refers to the `octets_to_pubkey` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.2.5.6].

# Sigma Protocol Operations {#sigma-protocol-operations}

The commitment proof and the presentation proof are Sigma protocols for linear relations, as defined in [@!I-D.irtf-cfrg-sigma-protocols], made non-interactive with the Fiat-Shamir transformation of [@!I-D.irtf-cfrg-fiat-shamir]. All proofs use the compact NARG string format and the `sigma-proofs_Shake128_BLS12381` ciphersuite ([@!I-D.irtf-cfrg-sigma-protocols, section 8]), for both BBS ciphersuites. Implementations of the BLS12-381-SHA-256 ciphersuite therefore also need SHAKE128. The operations and definitions used are the following:

- Relation notation (`Relation Name(...)`, `Witness:`, `Equations:`) and the AND composition of relations: defined in [@!I-D.irtf-cfrg-sigma-protocols, section 3.4].
- `ValidateInstance`: defined in [@!I-D.irtf-cfrg-sigma-protocols, section 3.5].
- `SerializeLinearRelation`: defined in [@!I-D.irtf-cfrg-sigma-protocols, section 3.6]. It is not called directly by this document, but it determines the challenge, since the serialized instance is absorbed by `DeriveChallenge`.
- `DeriveChallenge`: defined in [@!I-D.irtf-cfrg-sigma-protocols, section 5.2]. It is called by `ProveCompact` and `VerifyCompact`.
- `ProveCompact` and `VerifyCompact`: defined in [@!I-D.irtf-cfrg-sigma-protocols, section 5.5].
- `Group.serialize` and `Group.deserialize`: defined in [@!I-D.irtf-cfrg-sigma-protocols, section 2.3.1], with the BLS12-381 G1 encoding of [@!I-D.irtf-cfrg-sigma-protocols, section 8.2.1]. Scalars use the encoding of [@!I-D.irtf-cfrg-sigma-protocols, section 8.2.2].
- The tag format: [@!I-D.irtf-cfrg-sigma-protocols, section 5.1]. The tags defined in this document carry the `CMPT` flavor marker and the ciphersuite identifier.
- `DeriveSessionID`: defined in [@!I-D.irtf-cfrg-fiat-shamir, section 5.1]. It derives the session identifier from a tag.
- The XOF duplex sponge: defined in [@!I-D.irtf-cfrg-fiat-shamir, section 4.2], instantiated with SHAKE128 as in [@!I-D.irtf-cfrg-fiat-shamir, section 9.1].
- For test vectors only: the seeded PRNG of Appendix A.1 of [@!I-D.irtf-cfrg-sigma-protocols], initialized with each vector's `nonceTag` (see (#test-vectors)).

This document is aligned with draft-irtf-cfrg-sigma-protocols-04 and draft-irtf-cfrg-fiat-shamir-04. The test vectors depend on the exact instance serialization and duplex sponge of those versions.



# Scheme Definition

## Commitment Operations

<!-- Should we call these blind commitment operations since they are used for blind signing and not for
committed disclosure?-->

### Commitment Computation

This operation is used by the Prover to create a `commitment` to a set of messages (`committed_messages`), that they intend to include in the blind signature. Note that this operation returns both the serialized combination of the commitment and its proof of correctness (`commitment_with_proof`, a Sigma proof for the relation of (#commitment-proof-relation), computed as described in (#core-commitment-computation)), as well as the random scalar used to blind the commitment (`secret_prover_blind`).

```
(commitment_with_proof, secret_prover_blind) = Commit(
                                                   committed_messages,
                                                   api_id)

Inputs:

- committed_messages (OPTIONAL), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets. If not supplied
                    it defaults to the empty array ("()").
- api_id (OPTIONAL), octet string. If not supplied it defaults to the
                     empty octet string ("").

Outputs:

- (commitment_with_proof, secret_prover_blind), a tuple comprising from
                                                an octet string and a
                                                random scalar in that
                                                order.

Procedure:

1. committed_message_scalars = messages_to_scalars(
                                             committed_messages, api_id)

2. blind_generators = BBS.create_generators(
                                  length(committed_message_scalars) + 1,
                                  "BLIND_" || api_id)

3. return CoreCommit(blind_generators,
                             committed_message_scalars, api_id)
```

### Commitment Validation and Deserialization

The following is a helper operation used by the `BlindSign` procedure ((#blind-signature-generation)) to validate an optional commitment. An absent commitment is represented by the empty octet string and returns `Identity_G1`, which contributes nothing during `BlindSign`. A supplied commitment must pass verification.

```
commitment = deserialize_and_validate_commit(commitment_with_proof,
                                               blind_generators, api_id)

Inputs:

- commitment_with_proof (OPTIONAL), octet string. If it is not supplied
                                    it defaults to the empty octet
                                    string ("").
- blind_generators (OPTIONAL), vector of points of G1. If it is not
                               supplied it defaults to the empty set
                               ("()").
- api_id (OPTIONAL), octet string. If not supplied it defaults to the
                     empty octet string ("").

Parameters:

- (octet_point_length, octet_scalar_length), defined by the ciphersuite.

Outputs:

- commitment, a point of G1; or INVALID.

Procedure:

1. if commitment_with_proof is the empty string (""), return Identity_G1

2. com_res = octets_to_commitment_with_proof(commitment_with_proof)
3. if com_res is INVALID, return INVALID

4. (commitment, commitment_proof) = com_res
5. if length(commitment_proof) !=
        (length(blind_generators) + 1) * octet_scalar_length,
        return INVALID

6. validation_res = CoreCommitVerify(commitment, commitment_proof,
                                               blind_generators, api_id)
7. if validation_res is INVALID, return INVALID
8. return commitment
```

## Blind BBS Signatures Interface

The following section defines a BBS Interface for blind BBS signatures. The identifier of the Interface is defined as `ciphersuite_id || BLIND_H2G_HM2S_`, where `ciphersuite_id` is the unique identifier of the BBS ciphersuite used, as defined in [@!I-D.irtf-cfrg-bbs-signatures, section 6]. Each BBS Interface MUST define operations to map the input messages to scalar values and to create the generator set, required by the core operations. The input messages to the defined Interface will be mapped to scalars using the `messages_to_scalars` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.1.2]. The generators will be created using the `create_generators` operation defined in [@!I-D.irtf-cfrg-bbs-signatures, section 4.1.1].

`VerifyBlindSign` uses `BBS.CoreVerify`; the other interface operations use the core operations defined below.

### Blind Signature Generation

This operation returns a BBS blind signature from a secret key (SK), over a `header`, a set of `messages` and optionally a commitment value (see (#terminology)). If supplied, the commitment value must be accompanied by its proof of correctness (`commitment_with_proof`, as outputted by the `Commit` operation defined in (#commitment-computation)).

The `BlindSign` operation makes use of the `FinalizeBlindSign` procedure defined in (#finalize-blind-sign) and the `B_calculate` procedure defined in (#calculate-b-value). The `B_calculate` is defined to return an array of elements, to establish extendability of the scheme by allowing the `B_calculate` operation to return more elements than just the point to be signed.

```
blind_signature = BlindSign(SK, PK, commitment_with_proof, header,
                                                               messages)

Inputs:

- SK (REQUIRED), a secret key in the form outputted by the KeyGen
                 operation.
- PK (REQUIRED), an octet string of the form outputted by SkToPk
                 provided the above SK as input.
- commitment_with_proof (OPTIONAL), an octet string, representing a
                                    serialized commitment and
                                    commitment_proof, as the first
                                    element outputted by the Commit
                                    operation. If not supplied, it
                                    defaults to the empty string ("").
- header (OPTIONAL), an octet string containing context and application
                     specific information. If not supplied, it defaults
                     to an empty string ("").
- messages (OPTIONAL), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets. If not supplied, it
                    defaults to the empty array ("()").

Parameters:

- api_id, the octet string ciphersuite_id || "BLIND_H2G_HM2S_", where
          ciphersuite_id is defined by the ciphersuite and
          "BLIND_H2G_HM2S_"is an ASCII string composed of 15 bytes.
- (octet_point_length, octet_scalar_length), defined by the ciphersuite.

Outputs:

- blind_signature, a blind signature encoded as an octet string; or
                   INVALID.


Deserialization:

1. L = length(messages)

// Calculate the number of committed messages, if any.
2. M = length(commitment_with_proof)
3. if M != 0, M = M - octet_point_length - 2 * octet_scalar_length
4. if M < 0 or M mod octet_scalar_length != 0, return INVALID
5. M = M / octet_scalar_length

Procedure:

1.  generators = BBS.create_generators(L + 1, api_id)
2.  blind_generators = BBS.create_generators(M + 1, "BLIND_" || api_id)

3.  commitment = deserialize_and_validate_commit(commitment_with_proof,
                                               blind_generators, api_id)
4.  if commitment is INVALID, return INVALID

5.  message_scalars = messages_to_scalars(messages, api_id)

6.  res = B_calculate(PK, generators, blind_generators, commitment, message_scalars, header, api_id)
7.  if res is INVALID, return INVALID
8.  (B) = res

9.  blind_sig = FinalizeBlindSign(SK, B, api_id)
10. if blind_sig is INVALID, return INVALID
11. return blind_sig
```

### Blind Signature Verification

This operation validates a blind BBS signature (`signature`), given the Signer's public key (`PK`), a header (`header`), a set of messages (`messages`), including first the messages chosen by the Issuer and then the ones chosen (and committed to) by the Prover and if used, the `secret_prover_blind` as returned by the `Commit` operation ((#commitment-computation)).

This operation makes use of the `CoreVerify` operation as defined in [@!I-D.irtf-cfrg-bbs-signatures, section 3.6.2].

```
result = VerifyBlindSign(PK, signature, header, messages,
                          blind_messages, secret_prover_blind)

Inputs:

- PK (REQUIRED), an octet string of the form outputted by the SkToPk
                 operation.
- signature (REQUIRED), an octet string of the form outputted by the
                        Sign operation.
- header (OPTIONAL), an octet string containing context and application
                     specific information. If not supplied, it defaults
                     to an empty string.
- messages (OPTIONAL), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets. If not supplied, it
                    defaults to the empty array "()".
- blind_messages (OPTIONAL), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets. If not supplied, it
                    defaults to the empty array "()".
- secret_prover_blind (OPTIONAL), a scalar value. If not supplied it
                                  defaults to zero "0".


Parameters:

- api_id, the octet string ciphersuite_id || "BLIND_H2G_HM2S_", where
          ciphersuite_id is defined by the ciphersuite and
          "BLIND_H2G_HM2S_"is an ASCII string composed of 15 bytes.

Outputs:

- result: either VALID or INVALID

Deserialization:

1. L = length(messages)
2. M = length(blind_messages)

Procedure:

1. generators = BBS.create_generators(L + 1, api_id)
2. blind_generators = BBS.create_generators(M + 1, "BLIND_" || api_id)

3. signer_scalars = messages_to_scalars(messages, api_id)

4. committed_message_scalars = messages_to_scalars(blind_messages,
                    api_id)

5. proof_scalars = signer_scalars.append(secret_prover_blind)
                                          .append(committed_message_scalars)

6. res = BBS.CoreVerify(PK,
                        signature,
                        generators.append(blind_generators),
                        header,
                        proof_scalars,
                        api_id)
7. return res
```

### Proof Generation

This operation creates a BBS proof, which is a zero-knowledge, proof-of-knowledge, of a BBS signature, while optionally disclosing any subset of the signed messages (either chosen by the Issuer or committed by the Prover). In addition, this operation can generate commitments to un-revealed messages and include with the BBS proof that these commitments correspond to specific un-revealed messages. These commitments can be used in subsequent ZKPs outside the scope of this specification .

When this operation furnishes disclosed commitment values it will also return an additional bundle of information for use in external ZKPs [@Vision2025].  This *add_zkp_info* includes the committed message scalars and the random scalars, from these the disclosed commitments may be recomputed. The  *add_zkp_info*  should never be exposed, i.e., it is NOT to be sent to the verifier. The *add_zkp_info* structure has the following form:

```
add_zkp_info = {
  committed_message_scalars: (REQUIRED) Array of Scalars,
  commitment_rands: (REQUIRED) Array of Scalars
}
```

The operation will accept two sets of messages: `issuer_messages` from the issuer and the blind signed messages `blind_messages` from the prover.

Furthermore, the operation also expects the `secret_prover_blind` (as returned from the `Commit` operation defined in (#commitment-computation)) value. If the BBS signature is generated using a commitment value, then the `secret_prover_blind` returned by the `Commit` operation used to generate the commitment should be provided to the `ProofGen` operation (otherwise the resulting proof will be invalid).

This operation makes use of the `CoreProofGen` operation as defined in (#core-proof-generation).

The operation will also accept two arrays that indicate the intended handling of each message, `issuer_message_disclosures` and  `blind_message_disclosures` respectively. Each entry corresponds to an issuer or blind message and can take one of the three values `DISCLOSE`, `HIDE` and `COMMIT`. A `DISCLOSE` value indicates that `messages[i]` will be revealed to the Verifier. Correspondingly, a `HIDE` value indicates that `messages[i]` will not be disclosed to the Verifier. Finally, a `COMMIT` value indicates that only a commitment to `messages[i]` will be disclosed to the Verifier, where  `messages[i]` is either `issuer_messages` or `blind_messages`.

An example of the `issuer_message_disclosures` input array is the following,

```
issuer_message_disclosures = [DISCLOSE, HIDE, HIDE, COMMIT, COMMIT,
    DISCLOSE,DISCLOSE, COMMIT, DISCLOSE
]
```

```
[proof, add_zkp_info] = BlindProofGen(PK,
                      signature,
                      header,
                      ph,
                      issuer_messages,
                      blind_messages,
                      issuer_message_disclosures,
                      blind_message_disclosures,
                      secret_prover_blind)

Inputs:

- PK (REQUIRED), an octet string of the form outputted by the SkToPk
                 operation.
- signature (REQUIRED), an octet string of the form outputted by the
                        Sign operation.
- header (OPTIONAL), an octet string containing context and application
                     specific information. If not supplied, it defaults
                     to an empty string.
- ph (OPTIONAL), an octet string containing the presentation header. If
                 not supplied, it defaults to an empty string.
- issuer_messages (OPTIONAL), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets. If not supplied, it
                    defaults to the empty array "()".
- blind_messages (OPTIONAL), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets. If not supplied, it
                    defaults to the empty array "()".
- issuer_message_disclosures (OPTIONAL), a vector containing values of
                            DISCLOSE, HIDE or COMMIT.If not supplied, it
                            defaults to the empty map "{}".
- blind_message_disclosures (OPTIONAL), a vector containing values of
                            DISCLOSE, HIDE or COMMIT.If not supplied, it
                            defaults to the empty map "{}".
- secret_prover_blind (OPTIONAL), a scalar value. If not supplied it
                                  defaults to zero "0".


Parameters:

- api_id, the octet string ciphersuite_id || "BLIND_H2G_HM2S_", where
          ciphersuite_id is defined by the ciphersuite and
          "BLIND_H2G_HM2S_"is an ASCII string composed of 15 bytes.

Outputs:

- proof, an octet string; or INVALID.
- add_zkp_info, a structure containing an array of committed message scalars
                used in committed disclosure, and the array of random scalars
                used to create the respective commitments.

Deserialization:

1. L = length(issuer_messages)
2. if length(issuer_message_disclosures) != L, return INVALID
3. M = length(blind_messages)
4. if length(blind_message_disclosures) != M, return INVALID
5. if any value in issuer_message_disclosures is not one of DISCLOSE,
   HIDE, or COMMIT, return INVALID
6. if any value in blind_message_disclosures is not one of DISCLOSE,
   HIDE, or COMMIT, return INVALID

7. let issuer_disclosed_indexes be the integers i in 0..L - 1 so
   that issuer_message_disclosures[i] = DISCLOSE, in
   ascending order.
8. let issuer_commitment_indexes be the integers i in 0..L - 1 so
   that issuer_message_disclosures[i] = COMMIT, in
   ascending order.
9. let blind_disclosed_indexes be the integers i in 0..M - 1 so
   that blind_message_disclosures[i] = DISCLOSE, in
   ascending order.
10. let blind_commitment_indexes be the integers i in 0..M - 1 so
   that blind_message_disclosures[i] = COMMIT, in
   ascending order.

Procedure:

1. generators = BBS.create_generators(L + 1, api_id)
2. blind_generators = BBS.create_generators(M + 1, "BLIND_" || api_id)
3. issuer_scalars = messages_to_scalars(issuer_messages, api_id)
4. blind_scalars = messages_to_scalars(blind_messages, api_id)
6. proof_scalars = issuer_scalars.append(secret_prover_blind)
                                          .append(blind_scalars)

7. proof_disclosed_indexes = [] // empty array
8. proof_commitment_indexes = [] // empty array

9.  for (i = 0, i < length(issuer_disclosed_indexes), i++)
      proof_disclosed_indexes.append(issuer_disclosed_indexes[i])

10. for (i = 0, i < length(blind_disclosed_indexes), i++)
      proof_disclosed_indexes.append(blind_disclosed_indexes[i] + L + 1)

11.  for (i = 0, i < length(issuer_commitment_indexes), i++)
      proof_commitment_indexes.append(issuer_commitment_indexes[i])

12. for (i = 0, i < length(blind_commitment_indexes), i++)
      proof_commitment_indexes.append(blind_commitment_indexes[i] + L + 1)

13. proof_with_add_zkp_info = CoreProofGen(PK,
                        signature,
                        generators.append(blind_generators),
                        header,
                        ph,
                        proof_scalars,
                        proof_disclosed_indexes,
                        proof_commitment_indexes,
                        api_id)
14. return proof_with_add_zkp_info
```

### Proof Verification

The ProofVerify operation validates a BBS proof, given the Signer's public key (PK), a header and presentation header values, an array of disclosed messages (the ones provided by the Signer and the ones committed by the prover) and a map `message_disclosures` describing how each signed message index is presented to the Verifier. In addition, the `BlindProofVerify` operation defined in this section accepts the integer `issuer_known_messages_no`, representing the total number of signed messages known by the Signer.

This operation makes use of the `CoreProofVerify` operation as defined in (#core-proof-verification).

```
result = BlindProofVerify(PK,
                          proof,
                          header,
                          ph,
                          issuer_known_messages_no,
                          disclosed_messages,
                          message_disclosures)

Inputs:

- PK (REQUIRED), an octet string of the form outputted by the SkToPk
                 operation.
- proof (REQUIRED), an octet string of the form outputted by the
                    ProofGen operation.
- header (OPTIONAL), an optional octet string containing context and
                     application specific information. If not supplied,
                     it defaults to the empty octet string ("").
- ph (OPTIONAL), an octet string containing the presentation header. If
                 not supplied, it defaults to the empty octet
                 string ("").
- issuer_known_messages_no (OPTIONAL), a non-negative integer. If not
                                       supplied, it defaults to 0.
- disclosed_messages (OPTIONAL), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets. If not
                    supplied, it defaults to the empty array ("()").
- message_disclosures (OPTIONAL), a map between message indexes and one
                                   of the DISCLOSE, HIDE or COMMIT
                                   values. If not supplied, it defaults
                                   to the empty map "{}".

Parameters:

- api_id, the octet string ciphersuite_id || "BLIND_H2G_HM2S_", where
          ciphersuite_id is defined by the ciphersuite and
          "BLIND_H2G_HM2S_"is an ASCII string composed of 15 bytes.
- (octet_point_length, octet_scalar_length), defined by the ciphersuite.

Outputs:

- result, either VALID or INVALID.

Deserialization:

1. total_msgs_no = length(message_disclosures)
2. if issuer_known_messages_no > total_msgs_no, return INVALID
3. if the keys of message_disclosures are not exactly the integers
   0..total_msgs_no - 1, return INVALID
4. if any value in message_disclosures is not one of DISCLOSE, HIDE,
   or COMMIT, return INVALID

5. let disclosed_indexes be the integers i in 0..total_msgs_no - 1 so
   that message_disclosures[i] = DISCLOSE, in
   ascending order.
6. let commitment_indexes be the integers i in 0..total_msgs_no - 1 so
   that message_disclosures[i] = COMMIT, in
   ascending order.
7. if length(disclosed_indexes) != length(disclosed_messages),
    return INVALID
8. let proof_index(i) be i if i < issuer_known_messages_no,
    and i + 1 otherwise.
9. proof_disclosed_indexes = (proof_index(i) for i in disclosed_indexes)
10. proof_commitment_indexes = (proof_index(i) for i in commitment_indexes)

Procedure:

1. generators = BBS.create_generators(
                                  issuer_known_messages_no + 1, api_id)
2. blind_generators = BBS.create_generators(
                               total_msgs_no - issuer_known_messages_no + 1,
                               "BLIND_" || api_id)

3. message_scalars = messages_to_scalars(disclosed_messages, api_id)

4. result = CoreProofVerify(
                        PK,
                        proof,
                        generators.append(blind_generators),
                        header,
                        ph,
                        message_scalars,
                        proof_disclosed_indexes,
                        proof_commitment_indexes,
                        api_id)
5. return result
```

## Core Operations

Sigma notation and operations follow (#sigma-protocol-operations). BBS utilities follow [@!I-D.irtf-cfrg-bbs-signatures].

### Commitment Proof Relation {#commitment-proof-relation}

The issuance proof establishes knowledge of the committed message scalars and the blinding factor:

```
Relation CommitmentProof(Q_2, J_1, ..., J_M, C):
  Witness: secret_prover_blind, msg_1, ..., msg_M
  Equations:
    C = secret_prover_blind * Q_2 + msg_1 * J_1 + ... + msg_M * J_M
```

Here `M` is the number of committed messages, and `(Q_2, J_1, ..., J_M) = BBS.create_generators(M + 1, "BLIND_" || api_id)`.

### Commitment Fiat-Shamir Instantiation {#commitment-fiat-shamir}

`CoreCommit` and `CoreCommitVerify` use:

```
tag = I2OSP(length(api_id), 8) || api_id
      || "COMMIT_CMPT-with-sigma-proofs_Shake128_BLS12381"
```

`commitment_with_proof` encodes `C` followed by the NARG string. Its length is `octet_point_length + (M + 2) * octet_scalar_length` octets.

### Core Commitment Computation {#core-commitment-computation}

<!-- Once again this is only used for blind signing commitment. Should we rename? -->

```
(commitment_with_proof, secret_prover_blind) = CoreCommit(blind_generators,
                                              committed_message_scalars,
                                              api_id)

Inputs:

- blind_generators (REQUIRED), vector of pseudo-random points in G1.
- committed_message_scalars (OPTIONAL), a vector of scalars. If not supplied,
                                 it defaults to the empty array ("()").
- api_id (OPTIONAL), an octet string. If not supplied it defaults to the
                     empty octet string ("").

Parameters:

- rng, a cryptographically secure random number generator.

Outputs:

- (commitment_with_proof, secret_prover_blind), a tuple comprising from
                                                an octet string and a
                                                random scalar in that
                                                order; or INVALID.

Deserialization:

1. M = length(committed_message_scalars)
2. if length(blind_generators) != M + 1, return INVALID
3. (Q_2, J_1, ..., J_M) = blind_generators
4. (msg_1, ..., msg_M) = committed_message_scalars

Procedure:

1. (secret_prover_blind) = BBS.calculate_random_scalars(1)
2. C = Q_2 * secret_prover_blind + J_1 * msg_1 + ... + J_M * msg_M

3. if C == Identity_G1, return INVALID
4. instance = CommitmentProof(Q_2, J_1, ..., J_M, C)
5. if ValidateInstance(instance) fails, return INVALID
6. witness = (secret_prover_blind, msg_1, ..., msg_M)
7. narg_string = ProveCompact(tag, instance, witness, rng)

8. commitment_with_proof = commitment_with_proof_to_octets(C,
                                                            narg_string)
9. return (commitment_with_proof, secret_prover_blind)
```


### Core Commitment Verification

```
result = CoreCommitVerify(commitment, commitment_proof,
                                               blind_generators, api_id)

Inputs:

- commitment (REQUIRED), a commitment.
- commitment_proof (REQUIRED), a commitment_proof.
- blind_generators (REQUIRED), vector of pseudo-random points in G1.
- api_id (OPTIONAL), octet string. If not supplied it defaults to the
                     empty octet string ("").


Outputs:

- result: either VALID or INVALID

Deserialization:

1. M = length(blind_generators) - 1
2. if M < 0, return INVALID
3. (Q_2, J_1, ..., J_M) = blind_generators

Procedure:

1. if commitment == Identity_G1, return INVALID
2. instance = CommitmentProof(Q_2, J_1, ..., J_M, commitment)
3. if ValidateInstance(instance) fails, return INVALID
4. if VerifyCompact(tag, instance, commitment_proof) fails or is
                                            false, return INVALID
5. return VALID
```


### Finalize Blind Sign

This operation computes a blind BBS signature from a secret key (`SK`) and the
point to be signed (`B`). The operation also accepts the identifier of the BBS
Interface that calls this core operation.

```
blind_signature = FinalizeBlindSign(SK, B, api_id)

Inputs:

- SK (REQUIRED), a secret key in the form outputted by the KeyGen
                 operation.
- B (REQUIRED), a point of G1, different than Identity_G1.
- api_id (OPTIONAL), an octet string. If not supplied it defaults to the
                     empty octet string ("").

Outputs:

- blind_signature, a blind signature encoded as an octet string; or
                   INVALID.

Definitions:

1. signature_dst, an octet string representing the domain separation
                  tag: api_id || "H2S_" where "H2S_" is an ASCII string
                  composed of 4 bytes.

Procedure:

1. if B is Identity_G1, return INVALID
2. e_octs = BBS.serialize((SK, B))
3. e = BBS.hash_to_scalar(e_octs, signature_dst)
4. A = B * (1 / (SK + e))
5. return BBS.signature_to_octets((A, e))
```

### Core BBS Proof Relation {#core-bbs-proof-relation}

The following G1 relation, together with the pairing check in (#core-proof-verification), proves knowledge of a BBS signature over disclosed and undisclosed messages. Extensions can add equations sharing its message witnesses using the AND composition convention in the section "Specifying the relation" of [@!I-D.irtf-cfrg-sigma-protocols].

```
Relation BbsProof(
      domain, msg_i1, ..., msg_iR,
      P1, Q_1, G_i1, ..., G_iR, G_j1, ..., G_jU,
      Abar, Bbar, D):
  Witness: e, r1, r3, m_j1, ..., m_jU
  Equations:
    Bbar = -e * Abar + r1 * D
    P1 + domain * Q_1 + msg_i1 * G_i1 + ... + msg_iR * G_iR
      = r3 * D - m_j1 * G_j1 - ... - m_jU * G_jU
```

The signed vector has `L` scalars, including `secret_prover_blind`. The disclosed indexes `(i1, ..., iR)` are strictly increasing in `[0, L)`. Their ordered complement is `(j1, ..., jU)`, with `U = L-R`.

`Q_1 = generators[0]`, `G_ik = generators[ik+1]`, and `G_jk = generators[jk+1]`. `msg_ik` is the disclosed scalar at index `ik`; `P1` is the fixed BBS ciphersuite point.

### Presentation Proof Relation {#presentation-proof-relation}

Committed disclosure extends `BbsProof` with openings of commitments to selected undisclosed signed messages. Each opening uses the relation:

```
Relation SignedMessageCommitment(Y_0, Y_1, C):
  Witness: m, s
  Equations:
    C = s * Y_0 + m * Y_1
```

The commitment indexes `(c1, ..., cN)` are strictly increasing in `[0, L)` and disjoint from the disclosed indexes. `BbsProofWithCommitments` is the AND composition of `BbsProof` followed by `N` copies of `SignedMessageCommitment`, in increasing `h` order. In copy `h`, `C` is named `C_h`, `s` is named `s_h`, and `m` is the `BbsProof` witness of the message at index `c_h`. `Y_0` and `Y_1` are shared by all copies, with `(Y_0, Y_1) = BBS.create_generators(2, "COM_DIS_" || api_id)`.

The elements of `BbsProofWithCommitments` are thus those of `BbsProof` followed by `Y_0, Y_1, C_1, ..., C_N`, and its witness is that of `BbsProof` followed by `s_1, ..., s_N`. When `N = 0`, the relation is `BbsProof`.

### Presentation Fiat-Shamir Instantiation {#presentation-fiat-shamir}

`CoreProofGen` and `CoreProofVerify` use:

```
tag = I2OSP(length(api_id), 8) || api_id
      || "BLINDPROOF_CMPT-with-sigma-proofs_Shake128_BLS12381-"
      || I2OSP(length(ph), 8) || ph
```

The proof encodes `(Abar, Bbar, D, C_1, ..., C_N)` followed by the NARG string. Its length is `(3 + N) * octet_point_length + (4 + U + N) * octet_scalar_length` octets.

### Core Proof Generation

```
[proof, add_zkp_info] = CoreProofGen(PK, signature, generators,
                                     header, ph, messages,
                                     disclosed_indexes,
                                     commitment_indexes, api_id)

Inputs:

- PK (REQUIRED), an octet string of the form outputted by the SkToPk
                 operation.
- signature (REQUIRED), an octet string of the form outputted by the
                        Sign operation.
- generators (REQUIRED), vector of pseudo-random points in G1.
- header (OPTIONAL), an octet string containing context and application
                     specific information. If not supplied, it defaults
                     to the empty octet string ("").
- ph (OPTIONAL), an octet string containing the presentation_header. If
                 not supplied, it defaults to the empty octet
                 string ("").
- messages (OPTIONAL), a vector of scalars representing the messages.
                       If not supplied, it defaults to the empty
                       array ("()").
- disclosed_indexes (OPTIONAL), vector of non-negative integers in
                                ascending order. Indexes of disclosed
                                messages. If not supplied, it defaults
                                to the empty array ("()").
- commitment_indexes (OPTIONAL), vector of non-negative integers in
                                 ascending order. Indexes of committed
                                 messages. If not supplied, it defaults
                                 to the empty array ("()").
- api_id (OPTIONAL), an octet string. If not supplied it defaults to the
                     empty octet string ("").

Parameters:

- P1, fixed point of G1, defined by the ciphersuite.
- rng, a cryptographically secure random number generator.
- Y_0 and Y_1, fixed points of G1 computed as
  (Y_0, Y_1) = BBS.create_generators(2, "COM_DIS_" || api_id)

Outputs:

- proof, an octet string; or INVALID.
- add_zkp_info, a structure containing an array of committed message scalars
                used in committed disclosure, and the array of random scalars
                used to create the respective commitments.

Deserialization:

1. signature_result = BBS.octets_to_signature(signature)
2. if signature_result is INVALID, return INVALID
3. (A, e) = signature_result
4. L = length(messages)
5. if length(generators) != L + 1, return INVALID
6. (Q_1, G_1, ..., G_L) = generators
7. if commitment_indexes is not a strictly ascending list of integers
    in 0..L - 1, return INVALID
8. if disclosed_indexes is not a strictly ascending list of integers
    in 0..L - 1, return INVALID
9. if disclosed_indexes and commitment_indexes are not disjoint,
    return INVALID
10. N = length(commitment_indexes)
11. R = length(disclosed_indexes)
12. U = L - R
13. (i1, ..., iR) = disclosed_indexes
14. (c1, ..., cN) = commitment_indexes
15. (j1, ..., jU) = (0, 1, ..., L - 1) \ disclosed_indexes

Procedure:

1. domain = BBS.calculate_domain(PK, (Q_1, G_1, ..., G_L),
                                                        header, api_id)
2. B = P1 + domain * Q_1 + messages[0] * G_1 + ...
                                           + messages[L-1] * G_L
3. (r1, r2) = BBS.calculate_random_scalars(2)
4. if r2 == 0, return INVALID
5. r3 = r2^(-1) (mod r)
6. D = B * r2
7. Abar = A * (r1 * r2)
8. Bbar = D * r1 - Abar * e
9. for P in (Abar, Bbar, D),
                              if P == Identity_G1, return INVALID

10. (s_1, ..., s_N) = BBS.calculate_random_scalars(N)
11. for h in (1, ..., N):
      C_h = s_h * Y_0 + messages[c_h] * Y_1
      if C_h == Identity_G1, return INVALID
12. instance = BbsProofWithCommitments(
                    domain, messages[i1], ..., messages[iR],
                    P1, Q_1, G_(i1+1), ..., G_(iR+1),
                    G_(j1+1), ..., G_(jU+1),
                    Abar, Bbar, D, Y_0, Y_1, C_1, ..., C_N),
                omitting Y_0 and Y_1 if N = 0
13. if ValidateInstance(instance) fails, return INVALID
14. witness = (e, r1, r3, messages[j1], ..., messages[jU],
                                                       s_1, ..., s_N)
15. narg_string = ProveCompact(tag, instance, witness, rng)
16. proof = proof_to_octets(Abar, Bbar, D, (C_1, ..., C_N), narg_string)
17. add_zkp_info = {committed_message_scalars:
                                   (messages[c1], ..., messages[cN]),
                    commitment_rands: (s_1, ..., s_N)}
18. return [proof, add_zkp_info]
```

### Core Proof Verification

```
result = CoreProofVerify(PK, proof, generators, header, ph,
                         disclosed_messages, disclosed_indexes,
                         commitment_indexes, api_id)

Inputs:

- PK (REQUIRED), an octet string of the form outputted by the SkToPk
                 operation.
- proof (REQUIRED), an octet string of the form outputted by the
                        ProofGen operation.
- generators (REQUIRED), vector of pseudo-random points in G1.
- header (OPTIONAL), an optional octet string containing context and
                     application specific information. If not supplied,
                     it defaults to the empty octet string ("").
- ph (OPTIONAL), an octet string containing the presentation_header. If
                 not supplied, it defaults to the empty octet
                 string ("").
- disclosed_messages (OPTIONAL), a vector of scalars representing the
                                 messages. If not supplied, it defaults
                                 to the empty array ("()").
- disclosed_indexes (OPTIONAL), vector of non-negative integers in
                                ascending order. Indexes of disclosed
                                messages. If not supplied, it defaults
                                to the empty array ("()").
- commitment_indexes (OPTIONAL), vector of non-negative integers in
                                 ascending order. Indexes of committed
                                 messages. If not supplied, it defaults
                                 to the empty array ("()").
- api_id (OPTIONAL), an octet string. If not supplied it defaults to the
                     empty octet string ("").

Parameters:

- P1, fixed point of G1, defined by the ciphersuite.
- Y_0 and Y_1, fixed points of G1 computed as (Y_0, Y_1) = BBS.create_generators(2, "COM_DIS_" || api_id)
- BP2, fixed point of G2, defined by the ciphersuite.

Outputs:

- result, either VALID or INVALID.

Deserialization:

1. W = BBS.octets_to_pubkey(PK)
2. if W is INVALID, return INVALID
3. L = length(generators) - 1
4. if L < 0, return INVALID
5. (Q_1, G_1, ..., G_L) = generators
6. N = length(commitment_indexes)
7. R = length(disclosed_indexes)
8. if length(disclosed_messages) != R, return INVALID
9. if commitment_indexes is not a strictly ascending list of integers
    in 0..L - 1, return INVALID
10. if disclosed_indexes is not a strictly ascending list of integers
    in 0..L - 1, return INVALID
11. if disclosed_indexes and commitment_indexes are not disjoint,
    return INVALID
12. U = L - R
13. (i1, ..., iR) = disclosed_indexes
14. (c1, ..., cN) = commitment_indexes
15. (j1, ..., jU) = (0, 1, ..., L - 1) \ disclosed_indexes
16. (msg_i1, ..., msg_iR) = disclosed_messages
17. proof_res = octets_to_proof(proof, U, N)
18. if proof_res is INVALID, return INVALID
19. (Abar, Bbar, D, commitments, narg_string) = proof_res
20. (C_1, ..., C_N) = commitments

Procedure:

1. domain = BBS.calculate_domain(PK, (Q_1, G_1, ..., G_L),
                                                        header, api_id)
2. instance = BbsProofWithCommitments(
                    domain, msg_i1, ..., msg_iR,
                    P1, Q_1, G_(i1+1), ..., G_(iR+1),
                    G_(j1+1), ..., G_(jU+1),
                    Abar, Bbar, D, Y_0, Y_1, C_1, ..., C_N),
                omitting Y_0 and Y_1 if N = 0
3. if ValidateInstance(instance) fails, return INVALID
4. if VerifyCompact(tag, instance, narg_string) fails or is false,
                                                     return INVALID
5. if e(Abar, W) * e(Bbar, -BP2) != Identity_GT, return INVALID
6. return VALID
```

# Utilities

## Messages to Scalars

The `messages_to_scalars` operation is used to map a list of messages to their respective scalar values, which are required by the Blind BBS Signatures Interface in (#blind-bbs-signatures-interface). To accommodate additional ZKPs via the committed disclosure mechanism some messages may be treated as "raw" scalar values and others may be  "hashed". Each raw message value has a corresponding flag to indicate how it should be processed by this operation.

```
msg_scalars = messages_to_scalars(messages, api_id)

Inputs:

- messages (REQUIRED), a vector of objects of the form
                    {flag: string, value: octets}, with flag values in
                    the set ["HASH", "RAW"], and value the raw
                    individual message octets.
- api_id (OPTIONAL), octet string. If not supplied it defaults to the
                     empty octet string ("").

Parameters:

- r, the scalar-field order defined by the ciphersuite.

Outputs:

- msg_scalars, a list of scalars; or INVALID.

Definitions:

1. map_dst, an octet string representing the domain separation tag:
            api_id || "MAP_MSG_TO_SCALAR_AS_HASH_" where
            "MAP_MSG_TO_SCALAR_AS_HASH_" is an ASCII string comprised of
            26 bytes.

ABORT if:

1. length(messages) > 2^64 - 1

Procedure:

1. L = length(messages)
2. for i in (1, ..., L):
3.     message = messages[i-1]
4.     if message.flag == "RAW":
5.         msg_scalar_i = OS2IP(message.value)
6.         if msg_scalar_i >= r, return INVALID
7.     else if message.flag == "HASH":
8.         msg_scalar_i = BBS.hash_to_scalar(message.value, map_dst)
9.     else: return INVALID
10. return (msg_scalar_1, ..., msg_scalar_L)
```

The `MAP_TO_SCALAR_ID` of the above operation is defines as,

```
MAP_TO_SCALAR_ID = "RHM2S_"
```

to  indicate that it can pass through "Raw" values as scalars, as well as "Hash" messages to scalars.


## Calculate B value

```
res  = B_calculate(PK, generators, blind_generators, commitment,
                   message_scalars, header, api_id)

Inputs:

- PK (REQUIRED), an octet string of the form outputted by the SkToPk
                 operation.
- generators (REQUIRED), an array of at least one point from the
                         G1 group.
- blind_generators (OPTIONAL), vector of pseudo-random points in G1. If
                               not supplied it defaults to the empty
                               array.
- commitment (OPTIONAL), a point from the G1 group. If not supplied it
                         defaults to the Identity_G1 point.
- message_scalars (OPTIONAL), an array of scalar values. If not
                              supplied, it defaults to the empty
                              array ("()").
- header (OPTIONAL), an octet string containing context and application
                     specific information. If not supplied, it defaults
                     to an empty string.
- api_id (OPTIONAL), an octet string. If not supplied it defaults to the
                     empty octet string ("").

Parameters:

- P1, fixed point of G1, defined by the ciphersuite.

Outputs:

- res, an array of a single element from the G1 subgroup, or INVALID.

Deserialization:

1. L = length(message_scalars)
2. M = length(blind_generators) - 1
3. if length(generators) != L + 1, return INVALID
4. if M < 0, return INVALID
5. (Q_1, H_1, ..., H_L) = generators
6. (msg_1, ..., msg_L) = message_scalars
7. (Q_2, J_1, ..., J_M) = blind_generators

Procedure:

1. domain = BBS.calculate_domain(PK, (Q_1, H_1, ..., H_L, Q_2, J_1, ..., J_M),
                                                         header, api_id)
2. B = P1 + Q_1 * domain + H_1 * msg_1 + ... + H_L * msg_L + commitment
3. if B is Identity_G1, return INVALID
4. return (B)
```

## Serialize

### Commitment with Proof to Octets

```
commitment_octets = commitment_with_proof_to_octets(commitment,
                                                    narg_string)

Inputs:

- commitment (REQUIRED), a point of G1.
- narg_string (REQUIRED), an octet string, representing a compact NARG
                          string.

Outputs:

- commitment_octets, an octet string or INVALID.

Procedure:

1. commitment_octs = Group.serialize((commitment))
2. if commitment_octs is INVALID, return INVALID
3. return commitment_octs || narg_string
```

### Octets to Commitment with Proof

```
commitment = octets_to_commitment_with_proof(commitment_octs)

Inputs:

- commitment_octs (REQUIRED), an octet string in the form outputted from
                              the commitment_with_proof_to_octets
                              operation.

Parameters:

- (octet_point_length, octet_scalar_length), defined by the ciphersuite.
- r, non-negative integer. The prime order of the G1 and G2 groups,
      defined by the ciphersuite.
- subgroup_check_G1, operation that on input a point P returns VALID if
                     P is a valid point of the G1 subgroup, otherwise it
                     returns INVALID (see (#notation)).

Outputs:

- commitment, a commitment in the form (C, narg_string), where C a point
              of G1 and narg_string an octet string, representing a
              compact NARG string.

Procedure:

1. commitment_len_floor = octet_point_length + 2 * octet_scalar_length
2. if length(commitment_octs) < commitment_len_floor, return INVALID

3. C_octets = commitment_octs[0..(octet_point_length - 1)]
4. points = Group.deserialize(C_octets)
5. if points is INVALID, return INVALID
6. (C) = points
7. if C == Identity_G1, return INVALID

8. narg_string = commitment_octs[octet_point_length..
                                        (length(commitment_octs) - 1)]
9. return (C, narg_string)
```

### Proof to Octets

```
proof_octets = proof_to_octets(Abar, Bbar, D, commitments, narg_string)

Inputs:

- Abar, Bbar, D (REQUIRED), points of G1.
- commitments (REQUIRED), a vector of points of G1.
- narg_string (REQUIRED), the compact NARG string.

Outputs:

- proof_octets, an octet string.

Procedure:

1. return Group.serialize((Abar, Bbar, D).append(commitments))
                                                        || narg_string
```

### Octets to Proof

```
proof = octets_to_proof(proof_octets, U, N)

Inputs:

- proof_octets (REQUIRED), an octet string.
- U (REQUIRED), the non-negative number of undisclosed messages.
- N (REQUIRED), the non-negative number of disclosed commitments.

Parameters:

- (octet_point_length, octet_scalar_length), defined by the ciphersuite.

Outputs:

- (Abar, Bbar, D, commitments, narg_string), or INVALID.

Procedure:

1. if length(proof_octets) != (3 + N) * octet_point_length
                  + (4 + U + N) * octet_scalar_length, return INVALID
2. offset = (3 + N) * octet_point_length
3. points = Group.deserialize(proof_octets[0..offset-1])
4. if points is INVALID, return INVALID
5. for P in points, if P == Identity_G1, return INVALID
6. (Abar, Bbar, D, C_1, ..., C_N) = points
7. narg_string = proof_octets[offset..length(proof_octets)-1]
8. return (Abar, Bbar, D, (C_1, ..., C_N), narg_string)
```

# Privacy Considerations

The privacy considerations discussed in [@!I-D.irtf-cfrg-bbs-signatures, section 5] apply to this draft as well.

## Total Number and Index of Committed Messages

When a Prover submits a commitment to the Signer, the Prover's committed messages are "perfectly" (statistically) hidden from the Signer. However, the proof of the committed messages, which is also sent from the Prover to the Signer, contains the number of committed messages.

In the proof sent from the Prover to the Verifier the number of committed messages can be inferred. In addition, indexes of disclosed and committed messages are revealed to the Verifier. In [@!I-D.irtf-cfrg-bbs-signatures, section 5.2] the threats to unlinkability and mitigations for this information with respect to Signer messages is discussed. These threats and mitigations apply to the Prover total number of committed messages and the disclosed and committed indexes as well.

# Application Considerations

## Input Validity Checks

Applications using `CoreProofGen` (as defined in (#core-proof-generation)) only as a subroutine of `BlindProofGen` (as defined in (#proof-generation)), or `CoreProofVerify` (as defined in (#core-proof-verification)) only as a subroutine of `BlindProofVerify` (as defined in (#proof-verification)), can skip the checks of the `commitment_indexes` and `disclosed_indexes` inputs performed in the corresponding core operation, since the inputs provided by the calling operation will always have the correct form. However, if applications intend to use either core operation in different contexts, those checks must be applied.

# Security Considerations

Security considerations detailed in [@!I-D.irtf-cfrg-bbs-signatures, section 6] apply to this draft as well.

## Prover Blind Factor

The random scalar value `secret_prover_blind` calculated and returned by the `Commit` operation is responsible for "hiding" the committed messages (otherwise, in many practical applications, the Signer may be able to retrieve them). Furthermore, it guarantees that the entity generating the BBS proof (see `BlindProofGen` defined in (#proof-generation)) has knowledge of that factor. As a result, the `secret_prover_blind` MUST remain private by the Prover and it MUST be generated using a cryptographically secure pseudo-random number generator. See [@!I-D.irtf-cfrg-bbs-signatures, section 6.7] on recommendations and requirements for implementing the `BBS.calculate_random_scalars` operation (which is used to calculate the `secret_prover_blind` value).

## Key Binding

One natural use case for the blind signatures extension of the BBS scheme is key binding. In the context of BBS Signatures, key binding guarantees that only entities in control of a specific private key can compute BBS proofs. This can be achieved by committing to the private key prior to issuance, resulting in a BBS signature that includes that key as one of the signed messages. Creating a BBS proof from that signature will then require knowledge of that key (similar to any signed message). The Prover MUST NOT disclose that key as part of a proof generation procedure. Note also that the `secret_prover_blind` value returned by the `Commit` operation defined in (#commitment-computation) (see (#prover-blind-factor)), has a similar property, i.e., it's knowledge is required to generate a proof from a blind signature. Many applications however, requiring key binding, mandate that the same private key is used among multiple signatures, whereas the `secret_prover_blind` is uniquely generated for each blind signature issuance request. In those cases, a commitment to a private key must be used, as described above.

# Ciphersuites

This document uses the `BBS_BLS12381G1_XOF:SHAKE-256_SSWU_RO_` and `BBS_BLS12381G1_XMD:SHA-256_SSWU_RO_` defined in [@!I-D.irtf-cfrg-bbs-signatures, section 7.2.1] and [@!I-D.irtf-cfrg-bbs-signatures, section 7.2.2] correspondingly.

# Test Vectors

Messages are `[flag, value]` pairs with `HASH` or `RAW` flags and hex-encoded values. Disclosures are `DISCLOSE`, `HIDE`, or `COMMIT`.

The signature randomizers (`r1`, `r2`), issuance blinding factor, and committed-disclosure blinding scalars retain the mocked BBS randomness determined by the supplied seed and dst. Sigma proof nonces instead use the seeded test PRNG of [@!I-D.irtf-cfrg-sigma-protocols], initialized with the per-vector `nonceTag` below. The nonce order is the combined relation's witness order. For issuance, `s_tilde` is first, followed by `m_tildes`. For presentations, the order is `e_Tilde`, `r1_Tilde`, `r3_Tilde`, the hidden-message nonces, and the committed-disclosure blinding nonces.

To replay the retained BBS randomness, the test harness makes one call to the BBS mocked sampler with the recorded `count`, `SEED`, and `DST`; it does not restart the mocked sampler for each sampling call in the production algorithm. For a presentation this legacy batch contains `5 + U + 2*N` scalars: use entries `0` and `1` for `r1` and `r2`, and entries `[5+U, 5+U+N)` for `s_1, ..., s_N`. For issuance, the legacy batch contains `M + 2` scalars, where `M` includes all committed message scalars and any prover pseudonym secrets; use entry `0` as `secret_prover_blind`. The other legacy entries are unused. All Sigma nonces are drawn from the separate `nonceTag` stream. This adapter applies only to deterministic test-vector generation.

## BLS12-381-SHA-256

### Generators

```
api_id = {{ $generatorFixtures.bls12-381-sha-256.generators.api_id }}

P1 = {{ $generatorFixtures.bls12-381-sha-256.generators.P1 }}
Q_1 = {{ $generatorFixtures.bls12-381-sha-256.generators.Q1 }}

Generators = {

H_0 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[0] }}
H_1 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[1] }}
H_2 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[2] }}
H_3 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[3] }}
H_4 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[4] }}
H_5 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[5] }}
H_6 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[6] }}
H_7 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[7] }}
H_8 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[8] }}
H_9 = {{ $generatorFixtures.bls12-381-sha-256.generators.MsgGenerators[9] }}

}
```

### Blind Generators

```
api_id = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.api_id }}

P1 = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.P1 }}
Q_2 = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.Q2 }}

Blind Generators = {

J_1 = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.MsgGenerators[0] }}
J_2 = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.MsgGenerators[1] }}
J_3 = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.MsgGenerators[2] }}
J_4 = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.MsgGenerators[3] }}
J_5 = {{ $generatorFixtures.bls12-381-sha-256.blindGenerators.MsgGenerators[4] }}

}
```

### Blind Commitment

Mocked random scalar parameters

```
seed = {{ $commitmentFixtures.bls12-381-sha-256.commit001.mockRngParameters.SEED }}
dst = {{ $commitmentFixtures.bls12-381-sha-256.commit001.mockRngParameters.commit.DST }}
```

#### {{ # $commitmentFixtures.bls12-381-sha-256.commit001.caseName }}

```
Commitment Label: commit001

blindMessages = {{ $commitmentFixtures.bls12-381-sha-256.commit001.blindMessages }}
proverBlind = {{ $commitmentFixtures.bls12-381-sha-256.commit001.proverBlind }}

Trace:

s_tilde = {{ $commitmentFixtures.bls12-381-sha-256.commit001.trace.random_scalars.s_tilde }}
m_tildes = {{ $commitmentFixtures.bls12-381-sha-256.commit001.trace.random_scalars.m_tildes }}

nonceTag = {{ $commitmentFixtures.bls12-381-sha-256.commit001.mockRngParameters.commit.nonceTag }}
commitmentWithProof = {{ $commitmentFixtures.bls12-381-sha-256.commit001.commitmentWithProof }}
```

#### {{ # $commitmentFixtures.bls12-381-sha-256.commit002.caseName }}

```
Commitment Label: commit002

blindMessages = {{ $commitmentFixtures.bls12-381-sha-256.commit002.blindMessages }}
proverBlind = {{ $commitmentFixtures.bls12-381-sha-256.commit002.proverBlind }}

Trace:

s_tilde = {{ $commitmentFixtures.bls12-381-sha-256.commit002.trace.random_scalars.s_tilde }}
m_tildes = {{ $commitmentFixtures.bls12-381-sha-256.commit002.trace.random_scalars.m_tildes }}

nonceTag = {{ $commitmentFixtures.bls12-381-sha-256.commit002.mockRngParameters.commit.nonceTag }}
commitmentWithProof = {{ $commitmentFixtures.bls12-381-sha-256.commit002.commitmentWithProof }}
```

### Signature Test Vectors

In a signature test vector, the Commitment Label names the Blind Commitment test vector whose `commitmentWithProof` (with its `proverBlind`) the signature uses. Signatures without a commitment have no Commitment Label.

#### {{ # $signatureFixtures.bls12-381-sha-256.signature001.caseName }}

```
Signature Label: signature001

secretKey = {{ $signatureFixtures.bls12-381-sha-256.signature001.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-sha-256.signature001.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-sha-256.signature001.header }}
messages = {{ $signatureFixtures.bls12-381-sha-256.signature001.messages }}

Commitment Label: commit001
commitmentWithProof = {{ $signatureFixtures.bls12-381-sha-256.signature001.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-sha-256.signature001.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-sha-256.signature001.proverBlind }}

Trace:

B = {{ $signatureFixtures.bls12-381-sha-256.signature001.trace.B }}
domain = {{ $signatureFixtures.bls12-381-sha-256.signature001.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-sha-256.signature001.signature }}
```

#### {{ # $signatureFixtures.bls12-381-sha-256.signature002.caseName }}

```
Signature Label: signature002

secretKey = {{ $signatureFixtures.bls12-381-sha-256.signature002.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-sha-256.signature002.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-sha-256.signature002.header }}
messages = {{ $signatureFixtures.bls12-381-sha-256.signature002.messages }}

Commitment Label: commit002
commitmentWithProof = {{ $signatureFixtures.bls12-381-sha-256.signature002.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-sha-256.signature002.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-sha-256.signature002.proverBlind }}

Trace:

B = {{ $signatureFixtures.bls12-381-sha-256.signature002.trace.B }}
domain = {{ $signatureFixtures.bls12-381-sha-256.signature002.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-sha-256.signature002.signature }}
```

#### {{ # $signatureFixtures.bls12-381-sha-256.signature003.caseName }}

```
Signature Label: signature003

secretKey = {{ $signatureFixtures.bls12-381-sha-256.signature003.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-sha-256.signature003.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-sha-256.signature003.header }}
messages = {{ $signatureFixtures.bls12-381-sha-256.signature003.messages }}

Commitment Label: commit001
commitmentWithProof = {{ $signatureFixtures.bls12-381-sha-256.signature003.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-sha-256.signature003.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-sha-256.signature003.proverBlind }}

Trace:

B = {{ $signatureFixtures.bls12-381-sha-256.signature003.trace.B }}
domain = {{ $signatureFixtures.bls12-381-sha-256.signature003.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-sha-256.signature003.signature }}
```

#### {{ # $signatureFixtures.bls12-381-sha-256.signature004.caseName }}

```
Signature Label: signature004

secretKey = {{ $signatureFixtures.bls12-381-sha-256.signature004.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-sha-256.signature004.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-sha-256.signature004.header }}
messages = {{ $signatureFixtures.bls12-381-sha-256.signature004.messages }}

Commitment Label: commit002
commitmentWithProof = {{ $signatureFixtures.bls12-381-sha-256.signature004.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-sha-256.signature004.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-sha-256.signature004.proverBlind }}

Trace:

B = {{ $signatureFixtures.bls12-381-sha-256.signature004.trace.B }}
domain = {{ $signatureFixtures.bls12-381-sha-256.signature004.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-sha-256.signature004.signature }}
```

#### {{ # $signatureFixtures.bls12-381-sha-256.signature005.caseName }}

```
Signature Label: signature005

secretKey = {{ $signatureFixtures.bls12-381-sha-256.signature005.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-sha-256.signature005.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-sha-256.signature005.header }}
messages = {{ $signatureFixtures.bls12-381-sha-256.signature005.messages }}

commitmentWithProof = {{ $signatureFixtures.bls12-381-sha-256.signature005.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-sha-256.signature005.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-sha-256.signature005.proverBlind }}

Trace:

B = {{ $signatureFixtures.bls12-381-sha-256.signature005.trace.B }}
domain = {{ $signatureFixtures.bls12-381-sha-256.signature005.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-sha-256.signature005.signature }}
```

### Proof Test Vectors

Mocked random scalar parameters

```
seed = {{ $proofFixtures.bls12-381-sha-256.proof001.mockRngParameters.SEED }}
dst = {{ $proofFixtures.bls12-381-sha-256.proof001.mockRngParameters.proof.DST }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof001.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof001.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof001.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof001.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof001.presentationHeader }}

messageDisclosures =

0: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof001.messageDisclosures[9] }}


blindMessageDisclosures  =

0: {{ $proofFixtures.bls12-381-sha-256.proof001.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof001.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof001.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof001.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof001.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof001.trace.challenge }}


L = {{ $proofFixtures.bls12-381-sha-256.proof001.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof001.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof001.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof002.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof002.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof002.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof002.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof002.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof002.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-sha-256.proof002.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof002.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof002.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof002.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof002.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof002.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof002.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof002.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof002.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof003.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof003.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof003.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof003.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof003.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof003.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-sha-256.proof003.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof003.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof003.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof003.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof003.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof003.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof003.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof003.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof003.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof004.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof004.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof004.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof004.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof004.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof004.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-sha-256.proof004.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof004.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof004.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof004.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof004.blindMessageDisclosures[4] }}


Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof004.trace.challenge }}


L = {{ $proofFixtures.bls12-381-sha-256.proof004.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof004.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof004.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof005.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof005.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof005.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof005.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof005.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof005.messageDisclosures[9] }}

blindMessageDisclosures  = []

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof005.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof005.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof005.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof005.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof006.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof006.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof006.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof006.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof006.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof006.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-sha-256.proof006.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof006.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof006.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof006.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof006.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof006.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof006.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof006.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof006.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof007.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof007.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof007.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof007.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof007.presentationHeader }}

messageDisclosures = []

blindMessageDisclosures  = []

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof007.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof007.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof007.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof007.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof008.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof008.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof008.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof008.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof008.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof008.messageDisclosures[9] }}


blindMessageDisclosures  = null

L = {{ $proofFixtures.bls12-381-sha-256.proof008.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof008.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof008.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof009.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof009.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof009.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof009.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof009.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof009.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-sha-256.proof009.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof009.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof009.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof009.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof009.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof009.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof009.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof009.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof009.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof010.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof010.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof010.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof010.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof010.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof010.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-sha-256.proof010.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof010.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof010.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof010.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof010.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof010.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof010.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof010.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof010.proof }}
```

#### {{ # $proofFixtures.bls12-381-sha-256.proof011.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-sha-256.proof011.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-sha-256.proof011.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-sha-256.proof011.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-sha-256.proof011.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-sha-256.proof011.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-sha-256.proof011.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-sha-256.proof011.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-sha-256.proof011.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-sha-256.proof011.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-sha-256.proof011.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-sha-256.proof011.trace.challenge }}

L = {{ $proofFixtures.bls12-381-sha-256.proof011.L }}

nonceTag = {{ $proofFixtures.bls12-381-sha-256.proof011.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-sha-256.proof011.proof }}
```

## BLS12-381-SHAKE-256

### Generators

```
api_id = {{ $generatorFixtures.bls12-381-shake-256.generators.api_id }}

P1 = {{ $generatorFixtures.bls12-381-shake-256.generators.P1 }}
Q1 = {{ $generatorFixtures.bls12-381-shake-256.generators.Q1 }}

Generators = {

H_0 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[0] }}
H_1 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[1] }}
H_2 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[2] }}
H_3 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[3] }}
H_4 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[4] }}
H_5 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[5] }}
H_6 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[6] }}
H_7 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[7] }}
H_8 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[8] }}
H_9 = {{ $generatorFixtures.bls12-381-shake-256.generators.MsgGenerators[9] }}

}
```

### Blind Generators

```
api_id = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.api_id }}

P1 = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.P1 }}
Q_2 = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.Q2 }}

Blind Generators = {

J_1 = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.MsgGenerators[0] }}
J_2 = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.MsgGenerators[1] }}
J_3 = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.MsgGenerators[2] }}
J_4 = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.MsgGenerators[3] }}
J_5 = {{ $generatorFixtures.bls12-381-shake-256.blindGenerators.MsgGenerators[4] }}

}
```

### Blind Commitment

Mocked random scalar parameters

```
seed = {{ $commitmentFixtures.bls12-381-shake-256.commit001.mockRngParameters.SEED }}
dst = {{ $commitmentFixtures.bls12-381-shake-256.commit001.mockRngParameters.commit.DST }}
```

#### {{ # $commitmentFixtures.bls12-381-shake-256.commit001.caseName }}

```
Commitment Label: commit001

blindMessages = {{ $commitmentFixtures.bls12-381-shake-256.commit001.blindMessages }}
proverBlind = {{ $commitmentFixtures.bls12-381-shake-256.commit001.proverBlind }}

Trace:

s_tilde = {{ $commitmentFixtures.bls12-381-shake-256.commit001.trace.random_scalars.s_tilde }}
m_tildes = {{ $commitmentFixtures.bls12-381-shake-256.commit001.trace.random_scalars.m_tildes }}

nonceTag = {{ $commitmentFixtures.bls12-381-shake-256.commit001.mockRngParameters.commit.nonceTag }}
commitmentWithProof = {{ $commitmentFixtures.bls12-381-shake-256.commit001.commitmentWithProof }}
```

#### {{ # $commitmentFixtures.bls12-381-shake-256.commit002.caseName }}

```
Commitment Label: commit002

blindMessages = {{ $commitmentFixtures.bls12-381-shake-256.commit002.blindMessages }}
proverBlind = {{ $commitmentFixtures.bls12-381-shake-256.commit002.proverBlind }}

Trace:

s_tilde = {{ $commitmentFixtures.bls12-381-shake-256.commit002.trace.random_scalars.s_tilde }}
m_tildes = {{ $commitmentFixtures.bls12-381-shake-256.commit002.trace.random_scalars.m_tildes }}

nonceTag = {{ $commitmentFixtures.bls12-381-shake-256.commit002.mockRngParameters.commit.nonceTag }}
commitmentWithProof = {{ $commitmentFixtures.bls12-381-shake-256.commit002.commitmentWithProof }}
```

### Signature Test Vectors

In a signature test vector, the Commitment Label names the Blind Commitment test vector whose `commitmentWithProof` (with its `proverBlind`) the signature uses. Signatures without a commitment have no Commitment Label.

#### {{ # $signatureFixtures.bls12-381-shake-256.signature001.caseName }}

```
secretKey = {{ $signatureFixtures.bls12-381-shake-256.signature001.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-shake-256.signature001.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-shake-256.signature001.header }}
messages = {{ $signatureFixtures.bls12-381-shake-256.signature001.messages }}

Commitment Label: commit001
commitmentWithProof = {{ $signatureFixtures.bls12-381-shake-256.signature001.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-shake-256.signature001.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-shake-256.signature001.proverBlind }}

B = {{ $signatureFixtures.bls12-381-shake-256.signature001.trace.B }}
domain = {{ $signatureFixtures.bls12-381-shake-256.signature001.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-shake-256.signature001.signature }}
```

#### {{ # $signatureFixtures.bls12-381-shake-256.signature002.caseName }}

```
secretKey = {{ $signatureFixtures.bls12-381-shake-256.signature002.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-shake-256.signature002.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-shake-256.signature002.header }}
messages = {{ $signatureFixtures.bls12-381-shake-256.signature002.messages }}

Commitment Label: commit002
commitmentWithProof = {{ $signatureFixtures.bls12-381-shake-256.signature002.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-shake-256.signature002.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-shake-256.signature002.proverBlind }}

B = {{ $signatureFixtures.bls12-381-shake-256.signature002.trace.B }}
domain = {{ $signatureFixtures.bls12-381-shake-256.signature002.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-shake-256.signature002.signature }}
```

#### {{ # $signatureFixtures.bls12-381-shake-256.signature003.caseName }}

```
secretKey = {{ $signatureFixtures.bls12-381-shake-256.signature003.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-shake-256.signature003.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-shake-256.signature003.header }}
messages = {{ $signatureFixtures.bls12-381-shake-256.signature003.messages }}

Commitment Label: commit001
commitmentWithProof = {{ $signatureFixtures.bls12-381-shake-256.signature003.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-shake-256.signature003.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-shake-256.signature003.proverBlind }}

B = {{ $signatureFixtures.bls12-381-shake-256.signature003.trace.B }}
domain = {{ $signatureFixtures.bls12-381-shake-256.signature003.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-shake-256.signature003.signature }}
```

#### {{ # $signatureFixtures.bls12-381-shake-256.signature004.caseName }}

```
secretKey = {{ $signatureFixtures.bls12-381-shake-256.signature004.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-shake-256.signature004.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-shake-256.signature004.header }}
messages = {{ $signatureFixtures.bls12-381-shake-256.signature004.messages }}

Commitment Label: commit002
commitmentWithProof = {{ $signatureFixtures.bls12-381-shake-256.signature004.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-shake-256.signature004.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-shake-256.signature004.proverBlind }}

B = {{ $signatureFixtures.bls12-381-shake-256.signature004.trace.B }}
domain = {{ $signatureFixtures.bls12-381-shake-256.signature004.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-shake-256.signature004.signature }}
```

#### {{ # $signatureFixtures.bls12-381-shake-256.signature005.caseName }}

```
secretKey = {{ $signatureFixtures.bls12-381-shake-256.signature005.signerKeyPair.secretKey }}
publicKey = {{ $signatureFixtures.bls12-381-shake-256.signature005.signerKeyPair.publicKey }}

header = {{ $signatureFixtures.bls12-381-shake-256.signature005.header }}
messages = {{ $signatureFixtures.bls12-381-shake-256.signature005.messages }}

commitmentWithProof = {{ $signatureFixtures.bls12-381-shake-256.signature005.commitmentWithProof }}

blindMessages = {{ $signatureFixtures.bls12-381-shake-256.signature005.blindMessages }}

proverBlind = {{ $signatureFixtures.bls12-381-shake-256.signature005.proverBlind }}

B = {{ $signatureFixtures.bls12-381-shake-256.signature005.trace.B }}
domain = {{ $signatureFixtures.bls12-381-shake-256.signature005.trace.domain }}

signature = {{ $signatureFixtures.bls12-381-shake-256.signature005.signature }}
```

### Proof Test Vectors


Mocked random scalar parameters

```
seed = {{ $proofFixtures.bls12-381-shake-256.proof001.mockRngParameters.SEED }}
dst = {{ $proofFixtures.bls12-381-shake-256.proof001.mockRngParameters.proof.DST }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof001.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof001.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof001.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof001.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof001.presentationHeader }}

messageDisclosures =

0: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof001.messageDisclosures[9] }}


blindMessageDisclosures  =

0: {{ $proofFixtures.bls12-381-shake-256.proof001.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof001.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof001.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof001.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof001.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof001.trace.challenge }}


L = {{ $proofFixtures.bls12-381-shake-256.proof001.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof001.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof001.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof002.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof002.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof002.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof002.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof002.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof002.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-shake-256.proof002.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof002.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof002.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof002.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof002.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof002.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof002.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof002.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof002.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof003.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof003.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof003.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof003.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof003.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof003.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-shake-256.proof003.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof003.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof003.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof003.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof003.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof003.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof003.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof003.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof003.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof004.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof004.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof004.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof004.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof004.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof004.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-shake-256.proof004.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof004.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof004.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof004.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof004.blindMessageDisclosures[4] }}


Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof004.trace.challenge }}


L = {{ $proofFixtures.bls12-381-shake-256.proof004.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof004.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof004.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof005.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof005.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof005.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof005.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof005.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof005.messageDisclosures[9] }}

blindMessageDisclosures  = []

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof005.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof005.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof005.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof005.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof006.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof006.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof006.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof006.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof006.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof006.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-shake-256.proof006.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof006.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof006.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof006.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof006.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof006.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof006.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof006.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof006.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof007.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof007.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof007.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof007.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof007.presentationHeader }}

messageDisclosures = []

blindMessageDisclosures  = []

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof007.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof007.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof007.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof007.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof008.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof008.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof008.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof008.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof008.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof008.messageDisclosures[9] }}


blindMessageDisclosures  = null

L = {{ $proofFixtures.bls12-381-shake-256.proof008.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof008.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof008.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof009.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof009.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof009.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof009.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof009.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof009.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-shake-256.proof009.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof009.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof009.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof009.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof009.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof009.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof009.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof009.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof009.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof010.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof010.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof010.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof010.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof010.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof010.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-shake-256.proof010.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof010.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof010.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof010.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof010.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof010.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof010.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof010.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof010.proof }}
```

#### {{ # $proofFixtures.bls12-381-shake-256.proof011.caseName }}

```
Based on signature: {{ $proofFixtures.bls12-381-shake-256.proof011.signatureFile }}
signerPublicKey = {{ $proofFixtures.bls12-381-shake-256.proof011.signerPublicKey }}

header = {{ $proofFixtures.bls12-381-shake-256.proof011.header }}
presentationHeader =  {{ $proofFixtures.bls12-381-shake-256.proof011.presentationHeader }}

messageDisclosures =
0: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[4] }}
5: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[5] }}
6: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[6] }}
7: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[7] }}
8: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[8] }}
9: {{ $proofFixtures.bls12-381-shake-256.proof011.messageDisclosures[9] }}


blindMessageDisclosures  =
0: {{ $proofFixtures.bls12-381-shake-256.proof011.blindMessageDisclosures[0] }}
1: {{ $proofFixtures.bls12-381-shake-256.proof011.blindMessageDisclosures[1] }}
2: {{ $proofFixtures.bls12-381-shake-256.proof011.blindMessageDisclosures[2] }}
3: {{ $proofFixtures.bls12-381-shake-256.proof011.blindMessageDisclosures[3] }}
4: {{ $proofFixtures.bls12-381-shake-256.proof011.blindMessageDisclosures[4] }}

Trace:

random_scalars:

r_1 = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.randomScalars.r1 }}
r_2 = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.randomScalars.r2 }}
e_tilde = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.randomScalars.e_Tilde }}
r1_tilde = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.randomScalars.r1_Tilde }}
r3_tilde = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.randomScalars.r3_Tilde }}
m_tilde_scalars = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.randomScalars.m_tilde_scalars }}

domain = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.domain }}
challenge = {{ $proofFixtures.bls12-381-shake-256.proof011.trace.challenge }}

L = {{ $proofFixtures.bls12-381-shake-256.proof011.L }}

nonceTag = {{ $proofFixtures.bls12-381-shake-256.proof011.mockRngParameters.proof.nonceTag }}
proof = {{ $proofFixtures.bls12-381-shake-256.proof011.proof }}
```


# IANA Considerations

This document does not make any requests of IANA.

{backmatter}

# Acknowledgements

The authors would like to thank Michele Orrù for moving the commitment and presentation proofs of this document to the Sigma protocols of [@!I-D.irtf-cfrg-sigma-protocols], and for the accompanying specification fixes and test vectors.

# Document History

-00

* Initial Version

-01

* Change `committed_messages` to `committed_message_scalars` in `CoreCommit`
* Added explanatory text
* Added test vectors

-02

* Expanded privacy and security considerations
* Updated the introduction

-03

* Add committed disclosure functionality and explanatory text
* Editorial fixes

-04

* Fixed generator counts, scalar ordering, and disclosure indexing in blind signature and proof operations
* Corrected inputs, outputs, and undefined variables in core operations
* Unified commitment terminology and simplified proof serialization
* Add message_to_scalar function that supports "raw" scalar pass through
* API updates for BlindVerify, ProofGen for separate issuer and blind messages
* Update test vectors (not independently verified yet)
* Editorial fixes

-05

* More editorial fixes
* Formalize BBS.serialize call in proof_to_octets
* Fix and improve array formatting in test vectors

-06

* Use compact Sigma proofs ([@!I-D.irtf-cfrg-sigma-protocols]) for the commitment proof and the presentation proof, with a new proof serialization
* Add a section listing the Sigma protocol and Fiat-Shamir operations used, aligned with the -04 revisions of those drafts
* Validate commitment lengths before deriving generator counts
* Correct message scalar indexing and reject non-canonical RAW scalars
* Update all test vectors for the Sigma proofs; label the commitment test vectors and show which commitment each signature test vector uses
* Editorial fixes, including test vector case names and generator labels

<reference anchor="Chaum85" target="https://dl.acm.org/doi/pdf/10.1145/4372.4373">
 <front>
   <title>Security without identification: transaction systems to make big brother obsolete</title>
   <author initials="D." surname="Chaum" fullname="David Chaum">
    </author>
    <date year="1985"/>
 </front>
 <seriesInfo name="In" value="Commun. ACM"/>
 <seriesInfo name="vol" value="10" />
 <seriesInfo name="pages" value="1030-1044"/>
</reference>

<reference anchor="P91" target="https://ia.cr/2023/275">
  <front>
    <title>Non-Interactive and Information-Theoretic Secure Verifiable Secret Sharing</title>
    <author initials="T." surname="Pedersen" fullname="Torden Pryds Pedersen">
      <organization>Aarhus University</organization>
    </author>
    <date year="1991"/>
  </front>
  <seriesInfo name="In" value="CRYPTO"/>
</reference>

<reference anchor="BG18" target="https://link.springer.com/chapter/10.1007/978-3-319-76581-5_19">
  <front>
    <title>Efficient Batch Zero-Knowledge Arguments for Low Degree Polynomials</title>
    <author initials="J." surname="Bootle" fullname="Jonathan Bootle">
      <organization>University College London</organization>
    </author>
    <author initials="J." surname="Groth" fullname="Jens Groth">
      <organization>University College London</organization>
    </author>
    <date year="2018"/>
  </front>
  <seriesInfo name="In" value="CRYPTO"/>
</reference>
<reference anchor="Vision2025" target="https://eprint.iacr.org/2025/1981">
  <front>
  <title>Vision: A Modular Framework for Anonymous Credential Systems</title>
  <author surname="Lehmann" fullname="Anja Lehmann" />
  <author surname="Sidorenko" fullname="Andrey Sidorenko" />
  <author surname="Zacharakis" fullname="Alexandros Zacharakis" />
  <date year="2025" />
  </front>
</reference>
<reference anchor="LegacyBinding2026" target="https://eprint.iacr.org/2026/965">
  <front>
  <title>Device Binding for Anonymous Credentials on Legacy Phones</title>
  <author surname="Celi" fullname="Sof&#237;a Celi" />
  <author surname="Lehmann" fullname="Anja Lehmann" />
  <author surname="Levin" fullname="Shai Levin" />
  <author surname="Zacharakis" fullname="Alexandros Zacharakis" />
  <date year="2026" />
  </front>
</reference>
