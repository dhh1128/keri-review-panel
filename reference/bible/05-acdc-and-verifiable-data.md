# 05 — ACDC and Verifiable Data {#acdc}

## Thesis {#thesis}

An Authentic Chained Data Container (ACDC) is not a credential format in the W3C-VC or SD-JWT sense. It is a fragment of a distributed property graph whose nodes commit to their own content by SAID, whose edges are typed and carry operators, and whose authority is bound not to a signing key but to an issuer's key state anchored in a KEL.

Its goal is not data privacy as such but "the more general goal of protection from the unpermissioned exploitation of data" (ACDC spec > Disclosure Mechanisms, L1659). A critique that measures ACDC against a pure-privacy or pure-ZK yardstick measures the wrong thing.

## Status {#status}

Markers are load-bearing in the edge operators, where the specification's branches and the discussions disagree, and where keripy's two evaluators share `DI2I` and the default rule but part on `I1I` and `DI1I`, revoked far nodes, string-valued edges, schema pins and nesting depth. Registrar and Observer are unbuilt, and bulk issuance sits in an annex of undeclared force.

## 1. What an ACDC fundamentally is {#what-an-acdc-is}

An ACDC is an ordered nested field map, serializable in JSON, CBOR, MGPK or CESR, and "One important feature of the fields maps used by ACDC is that they all MUST include a field with a SAID" (ACDC spec > ACDC Message Fields, L2982). It has no type field, because "the Schema, `s`, field itself is the type field" (ACDC spec > Type-is-schema, L182). Field maps are insertion-ordered, never lexicographic (ACDC spec > Ordered Nested Field Maps, L10), which answers the JSON canonicalization fragility of [chapter 07, section 6.4](07-shibboleths-and-anti-patterns.md#json-canonicalization).

### Top-level field order (MUST) {#field-order}

The order is `[v, t, d, u, i, rd, s, a, A, e, r]` (ACDC spec > Field Ordering, L32), the required fields `[v, d, i, s]` (L36), and an ACDC MUST NOT have both a non-empty `a` and a non-empty `A` (L106, L110).

`t` may be omitted only from a non-CESR-native `acm`, yet both branches also say "It MUST be present in any `acm` message that uses a CESR serialization kind, namely JSON, CBOR, and MGPK" (ACDC spec > Message Type Field, L72 @`f0bd097de`). [proposal] The editor rules that list an error for CESR alone: "`t` is always a required field for native CESR." ([ACDC spec conversations > issue #222](https://github.com/trustoverip/kswg-acdc-specification/issues/222#issuecomment-7357282760), comment of 2026-12-02, R-083).

#### Field label restrictions {#field-label-restrictions}

[spec-next] Only `v1.1` @`2362e48a1` constrains labels: "A field label in an ACDC MUST NOT, therefore, contain the character `-`" (ACDC spec > Field Label Restrictions, L63 @`2362e48a1`), because a compact disclosure path replaces `/` with `-`, and a lone `_` is reserved for an edge hop (L65). `v1.1` says nothing about already-issued ACDCs that break these rules; that is the open question. The disclosure path is a negotiation construct, not an ACDC field ([chapter 08, section 4](08-presentation-architectures-and-ipex.md#disclosure-paths)).

## 2. SAIDs and SAIDification {#saids}

"A digital signature on a SAID makes a verifiable cryptographic non-repudiable commitment that is equivalent to a commitment on the full serialization of the associated block from which the SAID was derived" (ACDC spec > SAID Fields, L81). Nested SAIDs let one top-level commitment bind a tree.

[code] keripy pads the id field with `#` to the digest's size (`sad[label] = clas.Dummy * Matter.Sizes[code].fs`, keripy `core/coring.py`, `Saider._derive`, L3899 @`80f77b73b`), digests, and injects the result; `Saider.verify` (L3930-3973 @`80f77b73b`) fails closed.

There MUST be one way to compute a compactifiable section's SAID: the most compact form SAID, computed depth-first from leaves to trunk (ACDC spec > Most compact form SAID, L130-151). Its stability under compaction "is essential to Graduated Disclosure" (L136).

A schema's SAID sits in `$id`, whose value MUST be the bare SAID, not a URI (ACDC spec > Schema ID Field Label, L186-210).

### The UUID field as a blinding factor {#uuid-blinding}

Without the `u` field, "an adversary may be able to reconstruct the block contents merely from the SAID... and the Schema... using a rainbow or dictionary attack" (ACDC spec > UUID Fields, L89), because schema-allowed values may be far fewer than the digest's strength. So a public compact ACDC "only provides compactness, not privacy" (ACDC spec > Targeted Public-attribute, L501); see [chapter 07, section 10.2](07-shibboleths-and-anti-patterns.md#compact-not-private). A top-level `u` makes an ACDC private, and an empty one marks the metadata variant (ACDC spec > ACDC Variants, L120-174). `v1.1` renames the field Unique Entropy (UE) with unchanged substance, so a search of `v1.1` for UUID finds nothing; this chapter quotes `main` and says UUID.

## 3. Static, immutable schema {#static-schema}

"dynamic Schema references or dynamic Schema generation mechanisms MUST NOT be used" (ACDC spec > Static Schema, L194). A mutable schema enables a schema revocation attack, "effectively revok[ing] all the ACDCs that use that dynamic Schema reference" (L196), and a semantic malleability attack (L198). Hence "all Schemas MUST be static, i.e., Schemas MUST be SADs and therefore verifiable against their SAIDs" (L200), and dereferencing the `$schema` dialect URI "would be an attack vector" (ACDC spec > Schema dialect, L226). See [chapter 07, section 10.3](07-shibboleths-and-anti-patterns.md#schema-dereference).

The `$id` SAID is "the normative determiner" in validation; the semver `version` is "informative" (ACDC spec > Schema Versioning, L230). "Unavailable does not mean insecure or unverifiable. ACDCs MUST be verifiable when available" (ACDC spec > Schema Availability, L242).

[code] keripy's V2 validator enforces both: Draft 2020-12 "validation uses only locally available schemas" (keripy `acdc/scheming.py`, `validateSchema`, L780), an uncached one raises `MissingSchemaError` for the caller to escrow (`_resolveSchema`, L457-459), and a schema must recompute to its claimed SAID (`_verifySchemer`, L238-288), carry a `major.minor.patch` version (`_checkVersion`, L105) and use no dynamic keyword (`_inspectSchema`, L204-208). IPEX V2, through `acdc/evaluating.py`, and blind issuance call it; the CLI's `vdr/verifying.py` does not ([section 5.1](#module-disagreement)).

## 4. Attribute section `a` vs aggregate section `A` {#attribute-vs-aggregate}

The choice between these two disclosure mechanisms fixes at issuance what can ever be disclosed separately.

The attribute section `a` is a labeled field map with reserved labels `d, u, i, dt` (ACDC spec > Attribute Section, L260). An Issuee `i` makes the ACDC Targeted (L312); without one it is "issued 'to whom it may concern'" (L330). Its labels are public, so it supports partial disclosure, a withheld block travelling as its SAID.

The aggregate section's "compact value is an aggregate / AGID (Aggregate ID), NOT a SAID" (ACDC spec > Aggregate Section, L661). It is an array of blinded blocks whose labels live inside them, so order "is not correlated to the actual order" (L694). The AGID is a digest over the list of block SAIDs (L712-747). A partially disclosed block "exposes, at the very least, the labels of other fields in its enclosing block," and a selectively disclosed one does not (L2733).

### The deciding question {#deciding-question}

[practice] "Does hiding the field labels or positions buy you anything?" (bakobo/schema `docs/choosing-attribute-vs-aggregate.md`). The same document says "an aggregate can disclose one element with no issuee", which is true of the mechanism; whether keripy's V2 IPEX accepts such a presentation of a registry-backed credential is untested ([section 4.1](#age-credential)).

[proposal] Sam orders the choice by issuer first: "If two pieces of information have different issuers then they must be in different ACDCs and then a blindable edge enables graduated disclosure." ([keripy conversations > discussion #1550](https://github.com/WebOfTrust/keripy/discussions/1550#discussioncomment-17909785), comment of 2026-08-05, R-034).

The SEDI age credential is the aggregate's natural case: bakobo/schema's `sedi-age` is Sam's Age schema, "reproduced byte for byte" (bakobo/schema `sedi-age/index.md`, L3 @`cfcbdcc7a`), with "blinded boolean blocks for thresholds 13, 14, 15, 16, 18, 21, 40, 62, 65, 67 and 70" (same).

#### Where the aggregate's guarantee stops {#aggregate-guarantee-limit}

[spec] "The verifier does still learn how many elements the section has and which were withheld — the count and positions are structural, not blinded" (ACDC spec > Graduated Disclosure, L5051-5053). Hiding cardinality needs chained ACDCs (L2739).

### 4.1 The age credential, the reference implementation, and two findings {#age-credential}

Both findings come from reading code paths, not running them: the one keripy IPEX test that presents an Age credential gives it no threshold blocks, only the issuee at position 1 (keripy `tests/sedi/test_ipex_sedi.py`, L3764-3769). The path is `acdc/ipexing.py`, which keripy's CLI does not call ([section 5.1](#verifying-ground-truth)).

#### Finding 1: presentation-registry discovery does not read the aggregate {#age-finding-grant}

[code] Age requires `rd` (keripy `tests/sedi/test_sedi.py`, L1180 @`80f77b73b`), so it is registry-backed, and keripy represents a withheld aggregate element as its SAID (keripy `core/mapping.py`, `Aggor.disclose`, L1899-1900). IPEX V2 looks for a presentation-registry declaration only in the attribute section: "The presentation signal lives at the top level of the attribute" block (keripy `acdc/ipexing.py`, `_presentationRegistries`, L1652), and a compact or partially disclosed `A` yields no declaration rather than a refusal (keripy `tests/acdc/test_ipexing.py`, `test_ipex_v2_finds_attribute_presentation_registry`, L8469-8478). So this check does not force an over-21 proof to disclose the other thresholds; whether the rest of the grant path accepts such a proof is untested. The converse fails silently: "Only the top-level attribute pair declares a presentation registry." (L8432), so an `i`/`rd` pair in an aggregate element declares nothing ([chapter 10](10-presentation-registries.md)).

#### Finding 2: the aggregate issuee is read from a fixed position {#age-finding-issuee}

[code] keripy reads an aggregate's issuee "for aggregative ACDC .sad["A"][1]['i']" (keripy `core/serdering.py`, L2830) inside a bare `except` that returns `None` (L2837-2844 @`80f77b73b`), and the Age schema does not constrain `A`'s positions (keripy `tests/sedi/test_sedi.py`, L1204-1493 @`80f77b73b`). So an Age whose element 1 is withheld or misplaced reads as untargeted, which "lets a holder withhold element 1 and present a targeted credential as an untargeted affidavit" (bakobo/schema `this.i` > `@lkfnoess`, L2144-2147 @`cfcbdcc7a`). Presentation-registry discovery on the V2 path does not read `A` (Finding 1), so it does not close this hole; whether anything else on that path does was not traced.

[proposal] The position is the editor's intent: "The issuee in an ACDC with Agg section (selectively disclosable) is the "i" field in the second (index 1) attribute block." ([keripy conversations > PR #1505](https://github.com/WebOfTrust/keripy/pull/1505#issuecomment-4981932724), comment of 2026-07-15, R-025). Neither branch states it beyond an example (ACDC spec > Aggregate Section > Composed Schema for selectively disclosable Aggregate section > JSON Serialization, L914, L930), so on this chapter's reading a schema must pin element 1 itself.

#### Sam's sparse-Merkle-tree proposal {#age-smt-proposal}

[proposal] Discussion [#1098](https://github.com/WebOfTrust/keripy/discussions/1098) proposes instead an SMT whose root is an attribute, with a salted leaf per date on which a predicate holds, so "A proof-of-age is given by an inclusion proof of a given predicate leaf in the SMT." It rejects ZKP predicates on detectability: "a static SMT predicate proof preserves KERI's security properties, whereas a dynamic ZKP predicate proof defeats them." The fixture's booleans go stale — "Over21 True if age>=21 else False" (keripy `tests/sedi/test_sedi.py`, L1385 @`80f77b73b`) — and are remedied by reissuance, while dated leaves stay correct; nothing read says which design is the plan.

[code] keripy has a sparse Merkle tree, the SAIDed Info Tree (`sit/`, raw/22), whose design note lists "age range proofs" among its uses (keripy `sit/design.md`, L619), but it does not cite #1098 and nothing outside `sit/` uses it.

## 5. Edges, chaining, and the operator families {#edges}

The far node is the ACDC whose SAID is in `n` (ACDC spec > Edge Section, L1172); reserved labels are `[d, u, n, s, o, w]` (L1149); and the far node MUST validate against both its own schema and the edge's `s` (L1176).

### The edge schema constraint is enforced {#edge-schema-enforced}

[code] keripy reads the edge `s` as a schema the far node must satisfy, not a "SAID that must equal the far node's own schema SAID." (keripy `vdr/verifying.py`, `evaluateEdge`, L456, citing keripy issue #1534). Both evaluators enforce it, a failing far node is decided against rather than escrowed (L498-505), and an `s` on an enclosing group binds every edge below it: "Conjunction, not override: an inherited pin is a floor" (L465). That group-level `s` is a keripy extension, since ACDC "reserves [d, u, o, w] on a group and defines no `s` there" (L277).

#### The m-ary operators {#m-ary-operators}

Edge-groups take `AND` (default), `OR`, `NAND`, `NOR`, `AVG` and `WAVG` (ACDC spec > Edge Section, L1099-1116). [code] Both keripy evaluators reduce only `AND` and `OR`, through one shared table, `MAryReducers = dict(AND=reduceAnd, OR=reduceOr)` (keripy `acdc/chaining.py`, L189), over valid, invalid and unknown, and "the Kleene reading below is keripy's default rather than protocol." (L25-26), overridable per profile. Any other group operator makes the group a non-retryable unknown, and an authored empty group is malformed (keripy `vdr/verifying.py`, `reduceGroup`, L384-407; `acdc/evaluating.py`, `_evaluateGroupEdge`, L678-683). The shared module holds only this algebra; each evaluator walks the Edge Section and evaluates unary operators in its own code.

#### The unary operators {#unary-operators}

| Op | Spec gloss | Default | Marker |
|---|---|---|---|
| `I2I` | Issuer-To-Issuee: this ACDC's Issuer AID MUST be the Issuee AID of the far node | Yes (targeted far node) | [spec] |
| `NI2I` | Not-Issuer-To-Issuee: no such requirement | Yes (untargeted far node) | [spec] |
| `DI2I` | Delegated-Issuer-To-Issuee: this Issuer MUST be the Issuee AID or a delegated AID of the Issuee | No | [spec] |
| `NOT` | logical NOT — inverts far node validity | No | [spec] |
| `E1E` | IssueE-To-IssueE: "The Issuee AID of this ACDC MUST be the Issuee AID of the node this Edge points to" | No | [spec-next], [code] |
| `I1I` | none; in keripy, the two Issuers are equal | No | [proposal], [code] (v2 only) |
| `DI1I` | none; in keripy, this Issuer is the far Issuer or a delegated AID of it | No | [proposal], [code] (v2 only) |

#### E1E, the fifth unary operator {#e1e}

[spec-next] `E1E` is in `v1.1` (ACDC spec > Edge, L1206 @`2362e48a1`) and not `main`. "This is an identity relation on the two ACDCs' Issuees and places no constraint on either ACDC's Issuer" (L1206): where `I2I` and `DI2I` bind this Issuer to the far Issuee, `E1E` binds the two Issuees, for one subject holding credentials from different issuers, "a relationship the delegative `I2I` Operator cannot express" (L1223). Sam proposed it in keripy discussion [#1515](https://github.com/WebOfTrust/keripy/discussions/1515), keripy implemented it, and `v1.1` then defined it.

[proposal] He later proposed `I1I` and a delegated `DI1I`: "the leaf edge to the core is both E1E and I1I  that is issuee is issuee and issuer is issuer." (keripy discussion #1515, comment of 2026-10-01). Neither branch defines them. [code] keripy's v2 path implements both, `IssuerIdentityEdgeOps = ("I1I", "DI1I")` (keripy `acdc/evaluating.py`, L19), `DI1I` through the same delegation climb as `DI2I` (L539-570), composing with the delegative operator and `E1E`; the v1 path refuses either as unrecognized ([section 5.1](#module-disagreement)). So the SEDI fixtures' leaf edges `"o": ["E1E", "DI1I", "NI2I"]` (keripy `tests/sedi/test_sedi.py`, L5876 and five more) are evaluable on v2 only.

#### The default operator {#default-gate}

[spec] A targeted far node defaults to `I2I` and an untargeted one to `NI2I`, and in a list "the latest Operator... in the list takes precedence" (L1186). On `main` @`f0bd097de` L1197 the default fires unless `o` includes "any of the `I2I`, `NI2I` or `DI2I` Operators"; `v1.1` @`2362e48a1` L1209 adds `E1E` to that list. Under `main`'s gate an `E1E`-only edge would gain a delegative `I2I`; keripy follows `v1.1`, its v2 path adding `I1I` and `DI1I` to the gate (keripy `acdc/evaluating.py`, L20).

[proposal] The default is to change: "The change of default is to land in v1.1 of the ACDC spec." ([ACDC spec conversations > issue #205](https://github.com/trustoverip/kswg-acdc-specification/issues/205#issuecomment-5268897690), comment of 2026-08-12, R-030), the new default being `NI2I`, because "most of the vLEIs in the wild depend on the default to `I2I`" (same). Neither `v1.1` nor keripy carries it yet; once it lands, a validator must read an ACDC's version before an operator-less edge.

#### How far `DI2I` reaches {#di2i-depth}

[proposal] The specification's `DI2I` admits "any delegated AIDs of the Issuee of the node to which the Edge points" (ACDC spec > Edge Section, L1209) without saying how deep. Sam rules any depth, bounded by the delegated AIDs' `DND` and `DID` traits ([chapter 03, section 8](03-key-management-and-identifier-lifecycle.md#config-traits)): "This is how we are safe, not by interpreting the `DI2I` operator as only being for children not grandchildren." ([keripy conversations > PR #1564](https://github.com/WebOfTrust/keripy/pull/1564#issuecomment-5158683549), comment of 2026-08-02, R-015). His earlier comment on the same PR agreeing to "limit DI2I to one layer children not all the way down" ([keripy conversations > PR #1564](https://github.com/WebOfTrust/keripy/pull/1564#issuecomment-5137135970), comment of 2026-07-30, R-015) is withdrawn, but neither branch says so.

[code] Both keripy evaluators implement the any-depth reading (keripy `vdr/verifying.py`, `verifyChain`, L891-932; `acdc/evaluating.py`, L510-537): equality satisfies `DI2I` outright, and otherwise the near Issuer must be "an anchored descendant of" the far Issuee, which fails when the ancestry "crosses an identifier configured with the Do Not Delegate trait" (keripy `core/eventing.py`, `Kevery.isDelegated`, L4304-4308). Missing KEL or anchor evidence escrows.

### 5.1 verifying.py ground truth — gloss versus enforced behavior {#verifying-ground-truth}

`Verifier.verifyChain` (keripy `vdr/verifying.py`) is what the CLI runs.

- Five operators are recognized: `UnaryOps = ('I2I', 'NI2I', 'DI2I', 'E1E', 'NOT')` (keripy `vdr/verifying.py`, `Verifier.UnaryOps`, L67). `I1I` and `DI1I` are not among them.
- Any other token refuses the edge before the far node is looked up: `unknown = [cand for cand in ops if cand not in self.UnaryOps]` (`verifyChain`, L832). The result is a non-retryable unknown, not a malformed ACDC, so an `OR` sibling can still decide the group. The comment calls this "keripy's choice where the spec is silent" (L825) and notes "Reverses #1552's skip; needs S. Smith's buy-in via ACDC #201" (L830); no ruling is recorded.
- In a list, the delegative operators `I2I`, `NI2I` and `DI2I` are exclusive and the latest wins, `op = next((cand for cand in reversed(ops) if cand in self.DelegativeOps), None)` (L850), while `E1E` composes with the winner.
- If `o` is absent, empty, or holds none of `I2I`, `NI2I`, `DI2I` and `E1E`, the default is inferred: `op = 'I2I' if creder.iseaid is not None else 'NI2I'` (L865), reading an aggregate far node's issuee at the fixed position of [section 4.1](#age-credential).
- `I2I` is plain string equality, `if op == 'I2I' and issuer != farIssuee:` (L952), refused without escrow. A multi-hop chain of authority is an emergent property of the edge walk, not of an operator.
- `E1E` is enforced ahead of the standardizing branch: `if farIssuee is None or issuee is None or issuee != farIssuee:` (L886). Its code comment calling `E1E` normative on `v1.1` (L64) was written by the corpus's author, so the marker rests on the specification text.
- `DI2I` is implemented at any depth through the delegation climb of [section 5](#di2i-depth) (L891-932).
- `NOT` is recognized and unimplemented. It raises `UnsupportedOperatorError` (L871-873), a non-retryable unknown, because "escrowing would promise a retry that can never succeed." (L870).
- `NI2I` skips the binding by construction and requires only that the far node be issued.

#### Chain revocation propagates on one path {#chain-revocation}

`vdr/verifying.py` decides against a chain through a revoked far node: `if state.et in (Ilks.rev, Ilks.brv):` yields an invalid verdict carrying `RevokedChainError` (keripy `vdr/verifying.py`, `evaluateEdge`, L517-520). The v2 path does not judge it ([section 5.1](#module-disagreement)).

#### A second implementation, and its scoping caveat {#second-implementation}

keripy's v2 grant path, `acdc/ipexing.py`, hands the DAG walk and Edge Section to `EdgeEvaluator` in `acdc/evaluating.py` (keripy `acdc/ipexing.py`, L501-507), but its `loadHandlers` (L2369) has no caller in `src/keri`; keripy's commands load V1. A [code] claim sourced to either module is about tested code, not a shipped command. See [chapter 08, section 6](08-presentation-architectures-and-ipex.md#two-ipex).

[proposal] Sam wants Edge Section validation in a layer of its own: "I agree that the edge logic should be at its own layer and have its one verification function" ([keripy conversations > PR #1681](https://github.com/WebOfTrust/keripy/pull/1681#issuecomment-6201960001), comment of 2026-10-15, R-080), staged so as to "build a a more cleanly layered validation stack with I2I in the edge validation." ([keripy conversations > PR #1681](https://github.com/WebOfTrust/keripy/pull/1681#issuecomment-6202006921), comment of 2026-10-15, R-080), keeping `I2I` in verification meanwhile for backward compatibility. [code] The v2 path has one, "ACDC Edge Section evaluation independent of a disclosure protocol." (keripy `acdc/evaluating.py`, L2), holding the `I2I` default (L474-476) and called on every grant with no caller switch (keripy `acdc/ipexing.py`, L737). The v1 `Verifier` does not use it.

#### Where the two modules agree, and where they differ {#module-disagreement}

[code] The v1 `Verifier` and the v2 `EdgeEvaluator` read the shared operators alike: v2 also refuses an unrecognized token as a non-retryable unknown, `unrecognized = [item for item in operators if item not in UnaryEdgeOps]` (keripy `acdc/evaluating.py`, `_evaluateLeafEdge`, L415), resolves a list latest-wins among the delegative three (L478-484) and applies the same default (L474-476), so `["I2I", "NI2I"]` is `NI2I` to both. They agree too on `DI2I`, `NOT`, `E1E`, `I2I`, the m-ary reductions and inherited pins, and differ on nine things:

- `I1I` and `DI1I`, evaluated by v2 and refused by v1, so a SEDI leaf edge `["E1E", "DI1I", "NI2I"]` can pass a v2 grant, as in an IPEX test (keripy `tests/sedi/test_ipex_sedi.py`, L3662), and fails v1 credential processing.
- A revoked far node. v1 refuses it ([section 5.1](#chain-revocation)); in `acdc/ipexing.py` "No registry-state policy lives here." (`IpexHandler`, L465): the state goes to `Baser.exrs` for an application or EGF evaluator (L470-471), and the grant passes.
- A pin naming the far node's own schema. v1 skips it (`if farCreder.schema != nodeSchema:`, L486); v2 checks every pin, `for edgeSchemaId, edgeSchema in resolvedPins:` (`acdc/evaluating.py`, L577).
- An inline schema-document pin, which v2 accepts when it recomputes to its `$id` (L429-439) and v1 cannot read, a non-retryable unknown (L470-483).
- The schema validator: v1's `schemer = Schemer(raw=scraw)` (`Verifier.processCredential`, L218) against v2's stricter `scheming.validateSchema` of [section 3](#static-schema).
- A string-valued Edge. v1 treats every one as a compact Edge, a non-retryable unknown (`evaluateSection`, L310-331); v2 asks the near node's schema whether it names a far node or an Edge block (`acdc/scheming.py`, `classifyEdge`, L673) and evaluates the first (`acdc/evaluating.py`, L636-661).
- The shape of `e`. v1 accepts a list of Edge Section blocks (`processCredential`, L227-239) and passes a compact section unwalked (`evaluateSection`, L343-350); in v2 "An expanded Edge Section is one top-level Edge-group block." (`EdgeEvaluator.walk`, L228), so a list is malformed, and a compact `e` is a non-retryable unknown (L352-356).
- Far-node evidence. v1's far node must be a saved credential (`verifyChain`, L838); v2's must be disclosed in the same grant, and one missing refuses rather than escrows the grant when it decides the verdict (`acdc/ipexing.py`, `IpexHandler.verify`, L756-758).
- Nesting depth. `vdr/verifying.py` stops at `MaxEdgeGroupDepth = 8` (keripy `vdr/eventing.py`, L73); no bound was found in `acdc/evaluating.py` or `acdc/ipexing.py`, so Python's recursion limit is the only stop.

Neither branch of the specification says what to do with an unrecognized operator. See [chapter 08, section 13](08-presentation-architectures-and-ipex.md#ground-truth).

#### DAG acyclicity is not checked, by design {#dag-acyclicity}

No code in `src/keri` rejects a cycle. The v1 side says why: SAID-based references "make a cycle infeasible to construct, so this is not a cycle guard" (keripy `vdr/eventing.py`, L69-70). On the v2 side a memo placeholder "prevents unexpected re-entry from recursing indefinitely" (keripy `acdc/evaluating.py`, `EdgeEvaluator._evaluateNode`, L318), so a re-entered node reads as a non-retryable unknown (L334-335) rather than being refused as a cycle. On this chapter's reading the argument holds as long as the digest does, since closing a cycle would mean finding content that contains its own future SAID.

### 5.2 The same-holder binding pattern {#same-holder-binding}

[practice] In a holder-issued presentation, "`I2I` requires the presenter to be the issuee of both source credentials." (bakobo/schema `sedi-present-age-portrait/index.md`, L5), pinned as `"const": "I2I"` (bakobo/schema `sedi-present-age-portrait.schema.json`, L152-153).

Where the state issues both credentials, `I2I` is wrong: "Its required `coreIdentity` edge links to Core with `E1E` and `NI2I`." (bakobo/schema `sedi-age/index.md`, L3 @`cfcbdcc7a`). Sam's fixture builds the same edge with `DI1I` added, `"o": ["E1E", "DI1I", "NI2I"]` (keripy `tests/sedi/test_sedi.py`, L5967), which keripy's v2 path evaluates and its v1 path refuses ([section 5](#e1e)). Choose the operator that states the relation rather than dropping the edge; the older advice in Bakobo's decision record to bind at presentation instead predates `E1E`.

#### E1E still rests on a forward branch {#e1e-tier-caution}

No operator in `main` binds two state-issued credentials about one subject, so a schema that requires `E1E`, as bakobo's `sedi-guardian` `citizen` edge does (bakobo/schema `sedi-guardian.schema.json`, L284, L317), builds on a forward branch; Sam's Age schema leaves the operator unconstrained (keripy `tests/sedi/test_sedi.py`, L1520-1527 @`80f77b73b`). The `NI2I` beside `E1E` makes the list mean "same issuee, issuer unconstrained" under either branch's gate.

#### Standing edges as a correlation point {#standing-edges}

[proposal] An edge a credential always carries lets verifiers join on the far node's SAID. Sam's answers: "With bulk issuance, each presentation context consisting of discloser and disclosee gets its own set of SEDI credentials and standing edges." ([keripy conversations > discussion #1515](https://github.com/WebOfTrust/keripy/discussions/1515#discussioncomment-17681089), comment of 2026-07-18, R-066), and "an edge can also be blinded, which means that disclosure of the edge itself can be held back" ([keripy conversations > discussion #1515](https://github.com/WebOfTrust/keripy/discussions/1515#discussioncomment-17682012), comment of 2026-07-18, R-066).

## 6. Rules and Ricardian contracts {#rules}

The rule section `r` is a Ricardian contract, "both human and machine-readable and referenceable by a cryptographic digest" (ACDC spec > Rule Section, L1239). Rules are terminal with a legal `l` field, rule-groups nest, and reserved labels are `[d, u, l]` (L1265-1300).

[practice] In Bakobo's GCD a verifier "MUST NOT impute a delegator's approval of delegated authority to a delegate without understanding and enforcing the rules of these extra rules." (bakobo/schema `gcd.schema.json`, `a.gfw`, L79).

### Rules are not machine-enforced {#rules-not-enforced}

keripy's `Verifier` does not evaluate rules — "disclosure rules not enforced in `Verifier`" (keripy-knowledge `20-crosswalk.md`) — so a rule binds a human or an application policy engine.

## 7. The graduated-disclosure ladder {#graduated-disclosure}

Graduated disclosure is "disclose enough to enable more disclosure, which in turn may enable even more disclosure" (ACDC spec > Graduated Disclosure, L1747). The rungs (L1749-1774):

1. Compact — a SAID commitment; compactness, not privacy.
2. Metadata — commits to Issuer, Schema, Edges and Rules of a private ACDC without its SAID, and "When metadata ACDC is disclosed, only Discloser commitments attach, NOT Issuer commitments" (ACDC spec > Metadata ACDC, L168-172).
3. Partial — SAID plus salty nonce.
4. Nested partial — per-block `d` and `u` at different depths (L633).
5. Full.
6. Selective — the aggregate of [section 4](#attribute-vs-aggregate).
7. Bulk-issued instances ([section 9](#bulk-issuance)).

"All the Graduated Disclosure mechanisms MAY be used in combination" (L1775).

### Worked examples in the standardizing branch {#ladder-worked-examples}

[spec] `main`'s annex (@`f0bd097de`, L4988-5098) separates "how an issuer *plans* for disclosure by the way it structures the credential, and how a holder *performs* disclosure at presentation while a verifier checks it" (L4991-4993). "Every disclosure level... verifies to the same top-level SAID, so what the credential commits to never changes as disclosure progresses" (L5095-5098).

Merkle Tree Certificate inclusion proofs share the vocabulary and not the job: "A Merkle inclusion proof establishes placement in a history. A SAID establishes identity of content" (papers `acdc-and-mtc.md` > 3.2 Trees, structure, and meaning).

## 8. Contractually-protected disclosure {#contractual-disclosure}

Two mechanisms attach obligations to disclosed data (ACDC spec, L1783-1792).

### Chain-Link Confidentiality (CLC) {#chain-link-confidentiality}

The offer discloses metadata and terms, and full disclosure follows agreement, so "the disclosed data has 'strings attached.'" Each Disclosee "in turn, is the Discloser to the next," and terms MUST propagate. [practice] Bakobo's SEDI rule: "This binds each downstream recipient reached through the edge section of a presentation." (bakobo/schema `sedi-id/rules.json`, L3 @`cfcbdcc7a`). Sam's fixtures leave every rule section empty (keripy `tests/sedi/test_sedi.py`, L4381-4393), so that language is Bakobo's, not the specification author's.

#### Contingent Disclosure {#contingent-disclosure}

A rule obliges disclosure, by the Discloser or an escrow agent, when a contingency such as breach is met: "Recourse via Full Disclosure of PII is latent... but never realized until the conditions of the contingency is satisfied" (L1792).

Contracts carry weight because "There is no cryptographic mechanism that precludes statistical correlation among a set of colluding Verifiers" (ACDC spec > Bulk-issued, L2785), so unlinkability without contractual protection is "an exercise in diminishing returns". The layered argument is [chapter 06, section 4](06-governance-ecosystems-and-interop.md#layered-privacy).

## 9. Registries and TELs {#registries}

A TEL is "a hash-chained data structure of sealed transaction events" anchored in a KEL, so its events are "also securely attributable to the KEL's controller" (ACDC spec > TEL Overview, L1918), and "the verifiability of transaction events in the TEL persists in spite of changes to Key States in the sealing KEL" (L1920). TEL events need no signature, since "the digest in the seal in the KEL is cryptographically equivalent to signing the transaction event itself" (L1946).

### The registry-dependent issuance lifecycle {#registry-lifecycle}

[spec] `main` @`f0bd097de` (L4852-4986) walks `rip` → `acm` → `bup` → verify → revoke. "The inception commits to no credential state: it is a vacuous placeholder that reveals nothing about what will later be issued" (L4865-4867), and a credential's SAID "is not known in advance; it is produced by issuance, not assumed" (L4890-4892). In a `bup`, "Only the blinded block's SAID travels in the `bup`; neither the credential SAID nor the word `issued` appears" (L4917-4918), and a later revocation uses an independent nonce. The boundary: "This is confidentiality of registry state, not anonymity of the credential — issuer, registry, and issuance chronology remain linkable, which is the intended, auditable trade-off" (L4983-4985). The lifecycle is Issuer-controlled throughout, with no Issuee-controlled registry, which matters to [chapter 10](10-presentation-registries.md).

#### Revocation is a state, not a deletion {#revocation-state}

[code] keripy keeps a revoked credential: "Log this and continue instead of the previous exception so we save a revoked credential" (keripy `vdr/verifying.py`, `Verifier.processCredential`, L208), and reads state from the TEL, not a list. `Tever`/`Tevery` implement registries with `vcp`, `iss`/`rev` and `bis`/`brv` events (keripy `vdr/eventing.py`).

### Registrar, Observer, and no phone-home {#registrar-observer}

A Registrar under the Issuer publishes the registry; an Observer under the Validators caches it, syncing on state change and not at validation, which "protects against forced validator-to-issuer correlation of ACDC usage, i.e., no forced phone home validation" (ACDC spec > TEL Registrars and TEL Observers, L1693). Running them is [chapter 11](11-infrastructure-and-operations.md).

[architect] Sam calls the split the witness and watcher structure one layer up: "we have witnesses that are controlled by controllers, watchers that are controlled by verifiers. We split the verification between two places. We do the same thing with ACDCs" (KERIConf26 caption, Sam Smith, The Digital Identity Tradespace, 16:48). Observers cache state and detect nothing; detecting a presenter's key compromise is the presentation registry of [chapter 10](10-presentation-registries.md).

[proposal] Sam reads the Registrar's place "under the auspices of the ACDC Issuer" (ACDC spec, L1693) as patronage: "So the term does not imply phone home." Isolation "happens at the Observer boundary not the Registrar boundary." ([ACDC spec conversations > issue #220](https://github.com/trustoverip/kswg-acdc-specification/issues/220#issuecomment-7053084001), comment of 2026-11-20, R-082).

#### Bulk updates as a privacy requirement {#bulk-updates}

[architect] Batching, a performance note in the specification (L1695), is a privacy requirement: "if you want to make it so that it's not statistically correlatable, you have to do it in a bulk or herd privacy protected way." (KERIConf26 caption, Sam Smith, The Digital Identity Tradespace, 33:14). The residue he names is collusion between a malicious observer and issuer: "There's no technical thing that makes it impossible in this, but what it does is it means that there's no easy way for them to do it" (KERIConf26 caption, Sam Smith, The Digital Identity Tradespace, 34:46).

#### Implementation status of Registrar and Observer {#registrar-observer-status}

Neither exists. `keri-foundation/observer` and `keri-foundation/registrar` are placeholders, keripy's `acdc/registraring.py` is a local registry manager, not a service: its `Registrar` is a "Small facade for V2 registry inception and blindable state updates." (keripy `acdc/registraring.py`, `Registrar`, L347), and keripy has no observer. Beneath them, keripy implements the blindable `bup`, `BlindState` (keripy `core/structing.py`; `acdc/messaging.py`, `blindate()`), and the `RegBaser`/`WebRegBaser` stores. Nothing specifies the Observer protocol, discovery, or batch window, so "the Observer handles that" is not an answer.

### Binding ACDC state to issuer key state {#key-state-binding}

ACDCs are "not directly signed by the Issuer... bound to the Issuer's Key State... and the Issuer's Key State is signed. This enables the Key State of the Issuer to change independently of the ACDC state" (ACDC spec > Binding to Key State, L1673). Validity is judged "AS OF its KEL anchor's sequence position, not current key state or wall-clock" (keripy-knowledge `30-invariants.md` > H1; `Tever.verifyAnchor`), the defense against [chapter 07, section 11](07-shibboleths-and-anti-patterns.md#retrograde-attack)'s retrograde attack.

[spec] The Dossier specification puts it for outsiders: "The signature exists on the anchoring key event, not on the dossier" (Dossier spec > How a Dossier Is Issued: Anchoring, Not Attached Signatures, L27-28). The partition is by lifespan: a token bears a signature "because its lifetime is measured in seconds and it is never expected to outlive a key rotation" (L657), and an ephemeral dossier MAY too. So the accurate rule is not that ACDCs are never signed but that nothing expected to outlive a rotation is authenticated by an attached signature.

#### Credential processing does not check the issuer against the registry {#verifyanchor-hypothesis}

[code] `processCredential` stores the source triple the parser hands it, `self.reger.logCred(creder, prefixer, seqner, saider)` (keripy `vdr/verifying.py`, `Verifier.saveCredential`, L758), and never verifies it, as recon landmine L15 suspected (keripy-knowledge `31-landmines.md` > L15). That is not the whole gap L15 feared, because the credential's state comes from its TEL, whose issuance is anchored in the registry controller's KEL (`self.pre = ked["ii"]`, keripy `vdr/eventing.py`, `Tever`, L880), so what goes unchecked is the credential's own `i`. It feeds the issuer index, `issuer = creder.israid.encode("utf-8")` (keripy `vdr/verifying.py`, L761), and is never compared with the registry's controller, so a credential naming issuer X in a registry controlled by Y is saved and indexed under X, as keripy issue #1730 reports. Whether the V2 registry check covers the issuer is open (raw/16).

### Blindable state (BLID) {#blindable-state}

A blinded state block `[d, u, td, ts]` takes `u` from an Issuer–Discloser shared salt keyed by sequence number, so "an observer cannot correlate state to event updates" (ACDC spec > Blinded State Disclosure, L2043-2135). Placeholder updates and blind updates after revocation "decorrelate the time of revocation" (L2324).

#### `upd` is deprecated and still specified {#upd-deprecated}

[proposal] "We are going to drop support for `upd` in v1.1" ([keripy conversations > PR #1612](https://github.com/WebOfTrust/keripy/pull/1612#issuecomment-5259378594), comment of 2026-08-11, R-036), because "a blindable update can be unblinded by merely attaching the unblinded attribute block." ([keripy conversations > discussion #1566](https://github.com/WebOfTrust/keripy/discussions/1566#discussioncomment-17846317), comment of 2026-07-30, R-036). Both branches still define it (ACDC spec > Registry Message Types and Fields, L2161 @`2362e48a1`). [code] keripy's V2 TEL "only supports registry inception and blind updates" (keripy `acdc/regeventing.py`, L121), while `acdc/messaging.py` still builds `upd` (L78-104).

#### Registry transfer, approved and unspecified {#registry-transfer}

[proposal] An `xfr` event would move control "from the issuer AID defined in the `rip` to a new controller issuer defined in the `xfr`", and "This event must doubly anchored." ([keripy conversations > discussion #1566](https://github.com/WebOfTrust/keripy/discussions/1566#discussioncomment-17846317), comment of 2026-07-30, R-037); "I already discussed `xfr` with the community and got approval. so was planning to add it to ACDC v1.1." ([keripy conversations > discussion #1566](https://github.com/WebOfTrust/keripy/discussions/1566#discussioncomment-17856451), comment of 2026-07-31, R-037). Neither branch nor keripy has either, and which two logs carry the anchor is unstated; until then a registry's incepting issuer controls it for life.

#### TEL anchors follow first-seen {#tel-anchor-first-seen}

[proposal] "anchoring TEL events should follow the idempotent first seen rule used for KEL events." ([keripy conversations > PR #1612](https://github.com/WebOfTrust/keripy/pull/1612#issuecomment-5373529636), comment of 2026-08-21, R-038). [code] keripy's `putAnchor` keeps "the earliest verified sealing event for this TEL event" by sequence number (keripy `acdc/registering.py`, `putAnchor`, L58-64), which picks a different anchor from Sam's rule when a later seal is verified first; that case is untested.

### Bulk issuance {#bulk-issuance}

A holder gets copies of one credential, each to a different AID, so contexts cannot be joined through it (ACDC spec > Annex > Bulk-issued Private ACDCs, L2765); see [chapter 12, section 8](12-confidentiality-and-secure-messaging.md#bulk-issuance-privacy).

#### What landed, and its status {#bulk-landed}

[spec] Each member's blinding factor comes from one shared salt on a path that "is therefore `k.`, that is, the textual representation of the index `k`" (ACDC spec > Annex > Bulk-issued Private ACDCs > Basic Bulk Issuance Procedure, L2811), over qb64 operands, with Blake3-256 unless negotiated otherwise (L2818). [proposal] Every bulk MUST sits under `## Annex`, whose force neither branch declares, and Sam wants it moved: "For the v1.1 spec I would think we will want to move Bulk issuance from the annex so as to be normative." ([ACDC spec conversations > PR #204](https://github.com/trustoverip/kswg-acdc-specification/pull/204#issuecomment-5273991502), comment of 2026-08-12, R-045). It has not moved.

#### Independent registries: pre-created, not derived {#bulk-independent-registries}

[proposal] The specification does not say how a bulk set's registries are made (`main` L2897). Pre-created `rip`s with a salty `u` mean "This enables the Issuer to fully decorrelate the registry state updates from any data in the ACDC.", at the cost that "The `rd` field value is not derivable from the salt with a path." ([keripy conversations > PR #1576](https://github.com/WebOfTrust/keripy/pull/1576#issuecomment-5195334135), comment of 2026-08-05, R-040); SEDI chose that, and "The State would only update registries in bulk." (same, R-041). Against an open shared-registry PR he restated it: "What SEDI needs is independent registry bulk issuance." ([keripy conversations > PR #1786](https://github.com/WebOfTrust/keripy/pull/1786#issuecomment-7231663727), comment of 2026-11-28, R-081). Deriving each registry's blinding factor from the bulk salt is proposed, with the path unsettled among `k.s`, `k.` and `k|` ([ACDC spec conversations > PR #204](https://github.com/trustoverip/kswg-acdc-specification/pull/204#pullrequestreview-4922214480), review of 2026-08-13, R-044).

#### Revocation is universal across the set {#bulk-revocation}

[proposal] "In a bulk issued set this means that all members of the set MUST be revoked." ([keripy conversations > discussion #1574](https://github.com/WebOfTrust/keripy/discussions/1574#discussioncomment-17938568), comment of 2026-08-07, R-042). A compromised key is handled by rotation, because "if the keys get compromised then the keystate is changed not the ACDC state." (same); a compromised shared salt means "the whole set has to be abandoned." (same).

## 10. IPEX — the issuance and presentation exchange {#ipex}

"The difference between exchange types is the information disclosed, not the mechanism" (L1797), in a non-normative section (L1795). Routes, keripy's two state machines and spurn are [chapter 08, section 6](08-presentation-architectures-and-ipex.md#two-ipex). A commitment to any variant commits to the top-level sections of all variants, and "A commitment to the top-level SAID of the compact version... is equivalent to a commitment to the hash tree root," so the Issuer MUST sign or seal the most compact SAID (ACDC spec > Issuer Commitment Rules, L1843).

### Bespoke and disclosure-specific ACDCs {#bespoke-acdcs}

A Discloser may issue its own ACDC that edges to another and names the Disclosee as Issuee, attaching obligations "without requiring any new tooling" (ACDC spec, L1860). [practice] "Bespoke" "names an ISSUANCE PATTERN, not a credential TYPE" (bakobo/schema `this.i` > `@sdp3wk`, L1950-1960 @`cfcbdcc7a`). See [chapter 08, section 3](08-presentation-architectures-and-ipex.md#bespoke-origin).

## 11. Real-world credential patterns and what schemas enforce {#applied-patterns}

### vLEI {#vlei}

[practice] vLEI (ISO 17442-3) chains GLEIF to QVIs to legal entities to roles with edges that const-pin far-node schemas (public-schema `vLEI/acdc/legal-entity-vLEI-credential.json`, L99; `ecr-authorization-vlei-credential.json`, L114). "A verifier receiving an employee's credential can traverse the chain back to GLEIF without consulting a trust registry." (papers `acdc-vc-diff.md` > Real-World Validation).

#### Telco schemas stopped pinning far-node schemas {#telco-unpinned}

[practice] Provenant's telco edges no longer pin (commit `2c8e834e2`): tn-alloc's `issuer` edge is "Intentionally generic — does not constrain the schema of the identity credential." (public-schema `tn-alloc/index.md` > Edge structure, L51). Since keripy still checks whatever `s` an edge carries ([section 5](#edge-schema-enforced)), on this chapter's reading restricting `s` moved from schema to verifier policy.

#### SEDI {#sedi}

[practice] "The state endorses an identity; it does not create one." (bakobo/schema `sedi-id/index.md` > Purpose, L15-17 @`cfcbdcc7a`). Its state-issued credentials are Sam's IAR, Core, Residence and Age; the others "are Bakobo profiles for the November SEDI Summit; they are not Sam's schemas or statements of Utah policy." (bakobo/schema `README.md` > Status, L65). The older `sedi-id`, with its four attributes, is "Superseded for new issuance" (bakobo/schema `sedi-id/index.md`, L3). Statute and governance are [chapter 06, section 3](06-governance-ecosystems-and-interop.md#sedi).

Core requires an unblinded boolean `primary` (bakobo/schema `sedi-core.schema.json`, `a.required`, L67-81) that cannot be withheld while `a` is expanded (keripy `tests/sedi/test_sedi.py`, L587). Residence is separate because "a single residence block would force over-disclosure on every verifier who only needs jurisdiction." (bakobo/schema `sedi-id/index.md`, L70-71), and the image is "Facial Image Proof Value as SAID of typed media block" (bakobo/schema `sedi-core.schema.json`, L293), a commitment rather than a locator. Whether `legalPresenceStatus` is an endorsed attribute conflicts with the governance artifact's `noOverAssertion` clause, unresolved (`raw/11` section 9 item 3).

#### The Utah delegation chain {#utah-delegation-chain}

The Utah chain, "Root AID -> Org Unit (division/department/program) -> Issuing Agent" (keripy `tests/sedi/test_sedi.py`, L3165-3166), is a chain of credentials, not KERI delegation: every AID is made with `incept`, and the file has no `delcept` or `dip`. Each credential edges to its issuer's with `"o": "I2I"` (L3598-3605, L3997-4004), and leaves reach the chain through Core. The two meanings of delegation are [chapter 13, section 2](13-authority-authorization-and-agents.md#two-delegations). The fixture's "SEDI AID Replace Schema" (L200) replaces an AID by credential for a holder who has lost control of it,; when it is preferred to rotation is unstated.

[practice] Bakobo's `sedi-guardian` names the guardian as issuee and the ward in a separately disclosable block, with "There is no guardian-to-ward edge." (bakobo/schema `sedi-guardian/index.md`, L3), and `rd` "MANDATORY; guardianship terminates dynamically" (bakobo/schema `sedi-guardian.schema.json`, L43).

#### GCD {#gcd}

[practice] Bakobo's GCD 3.1.0 is a delegation credential that does not require KEL delegation: "A GCD credential is a standard targeted ACDC; its authorization and constraint mechanics do not depend on the issuee being KEL-anchored to the issuer." (bakobo/schema `gcd/index.md` > Purpose, L9 @`cfcbdcc7a`). public-schema's GCD page still carries an older version. GCD requires `rd` because "a GCD is authority evidence, so secure discovery of its revocation registry wins here." (bakobo/schema `gcd/index.md` > Schema, L37-40). Its `constraints` container is `"additionalProperties": true` (bakobo/schema `gcd.schema.json`, L130) and fail-closed by the verifier's duty: "This container remains FAIL-CLOSED, but the obligation runs to the verifier, not to schema validation" (L128). GCD says "these credentials do not support graduated disclosure. All constraints must be disclosed every time a verifier is evaluating delegated authority" (bakobo/schema `gcd/index.md`, L86), since partial disclosure would loosen the gate. The authority model is [chapter 13](13-authority-authorization-and-agents.md).

#### The Dossier {#dossier}

A Dossier's issuer attests composition by anchoring: "The issuer does not necessarily attest to the veracity of the claims within the evidence, but rather to the integrity and composition of the collection itself" (Dossier spec > The Role of the Issuer, L83). Joint issuance uses weighted thresholds (`MxN`, `RMxN`, `MxQ`, `RMxQ`) in an edge-group's `o` and "relies on logic within the ACDC layer," not multisig. The normative schema SAIDs are `ENroDvI_lXRUa3p1UCxU6Pxp0DWDS1yZNexCq_1TQlcj` (base, which gained the `attest` and `manifest` properties) and `ECRjgun8t3cay_YBiVxEY-qXKCz37oUrvE5GvmySwxCh` (endorsement); anything naming an earlier SAID (`EKuLzS…`, `ECpZgR2Y…` or `EAfn0gRM…`) does not resolve to these. Foreign material needs a wrapper ACDC: "Direct reference to non-ACDC material without a wrapper is NOT RECOMMENDED." A wrapper whose `content_digest` is an xSAID MUST carry a `filename`, because the SAID travels in the filename (Dossier spec > Foreign Artifact Wrappers, L256-261). See [chapter 07, section 10.4](07-shibboleths-and-anti-patterns.md#foreign-credentials).

A presentation finds its dossier structurally: "the dossier under evaluation MUST be the only ACDC that no other ACDC in the set points to" (Dossier spec > The Dossier as Graph Root, L98). It says ACDC "already requires" a single origin node (L100), but only the forward branch does: [spec-next] "That DAG MUST have exactly one source node, called the origin node." (ACDC spec > DAG of ACDCs, L1821 @`2362e48a1`); `main` @`f0bd097de` has no such text. The dossier rule is no evidence that ACDC `main` mandates one origin.

[practice] Provenant's dossier base (`$id` `EHxI61CGs7FRuStz8P6QWJyMK4u2bGH1LQqIXsA4bT7q`) says "A dossier SHOULD NOT include an issuee; all evidence MUST be carried in e, never in a." (public-schema `dossier-base/dossier-base.schema.json`, L5) and "When phase transitions, a new dossier version SHOULD be issued." (L127). bakobo/schema publishes a third base (`EFf_1u…`).

#### The negative corpus {#negative-corpus}

[practice] bakobo/schema's CI rejects, among others, a GCD without `rd` or a `validUntil` backstop, a block missing its blinding nonce, and a presentation with a non-`I2I` operator or without `rd`; an unknown key in GCD's `constraints` is valid (bakobo/schema `gcd/index.md`, L143-144).

## 12. What ACDC corrects, and what remains uncertain {#corrections-and-uncertainty}

### Where ACDC corrects outsider priors {#outsider-priors}

ACDC's text rejects signing credentials directly (L1675), phone-home revocation (L1693), dynamic schemas (L194), compact-as-private (L501), bundled multi-claim credentials, which a graph of ACDCs refactors, "obviating the need for Selective Disclosure," (L2739), centralized namespace registries (L2936), over-investment in unlinkability (L2785), and privacy as the end goal (L1659).

### Where the ground truth is softer than the prose {#softer-ground-truth}

The gaps in sections 4.1 and 5.1 are implementation maturity on keripy's 2.1-dev line, not protocol defects: ACDC's constraints "are constraints of *youth*, not of *architecture*" (papers `wtbo.md` > 6. The Transition Problem: A Comparison of Trajectories). The Age credential is where two deliberate rules meet — hide nothing that could conceal a presentation-registry declaration, and disclose one threshold without the others — and keripy settles it in code by recognizing a declaration only in `a` ([section 4.1](#age-finding-grant)). Neither specification branch states that choice, so another implementation may make the other one.

## Sources {#sources}

- ACDC spec — Authentic Chained Data Containers (ACDC) specification, Trust Over IP. trustoverip/kswg-acdc-specification, spec/spec-body.md. `main` @`f0bd097de` (2026-08-28) supports every unmarked or [spec] citation, including the annex's Graduated Disclosure and Registry-Dependent Issuance Lifecycle examples. `v1.1` @`2362e48a1` (2026-09-11) supports the [spec-next] citations, which carry that commit in their locator. Mined in raw/03.
- ACDC spec conversations — Sam Smith's comments and reviews in trustoverip/kswg-acdc-specification issues and pull requests, as spec editor. Numbers used: issue #205, PR #204, issue #220, issue #222. Each citation gives the comment URL and date; comment bodies were read from the 2026-10-14 fetch cached under `.ignored/sam-rulings-cache/`, except issues #220 and #222, read from `gh api` on 2026-12-03. [proposal] unless the text at a pin carries them. Mined in raw/21.
- bakobo/schema — Bakobo's applied ACDC schema corpus (SEDI, GCD, the `docs/` decision notes and the `this.i` decision record), Bakobo. bakobo/schema, repository root, main @`cfcbdcc7a` (2026-10-02). Evidence about what real schemas do, not about what the specification requires. Mined in raw/11.
- Dossier spec — Dossier specification, Trust Over IP. trustoverip/kswg-dossier-specification, spec/dossier-spec-body.md, main @`6fcf84127` (2026-10-13), status v0.7 Draft, a single-author draft on the standardizing line. The `operators-ref` edge-operators reference beside it is untracked and unpinnable. Mined in raw/04.
- keri-foundation observer and registrar — placeholder repositories for the Observer and Registrar services, KERI Foundation. keri-foundation/observer and keri-foundation/registrar, checked 2026-09-01 (no pin recorded). Mined in raw/14.
- KERIConf26 caption — hand-edited auto-captions of Sam Smith's KERI Conference 2026 talk The Digital Identity Tradespace. keri-foundation/CONF26-subtitles, subtitles/*.fixed.srt, at an unrecorded commit. Near-wording only: evidence of intent and framing, never of a design detail; see `raw/14` section 0 before quoting it onward. Mined in raw/14.
- keripy — KERI reference implementation, WebOfTrust. WebOfTrust/keripy, src/keri and tests/. `main` @`740cef879` (2026-12-02) supports [code] claims by default; every citation into `vdr/verifying.py`, `acdc/evaluating.py`, `acdc/ipexing.py`, `acdc/scheming.py`, `core/eventing.py`, `sit/`, `tests/acdc/test_ipexing.py` and `tests/sedi/test_ipex_sedi.py` was read at it. Unstamped citations into files unchanged since `main` @`94f5423a3` (2026-10-30), among them `acdc/chaining.py`, `vdr/eventing.py`, `core/serdering.py`, `core/mapping.py`, `acdc/regeventing.py`, `acdc/registering.py`, `acdc/registraring.py`, `acdc/messaging.py` and `tests/sedi/test_sedi.py`, were read at that pin and hold at the later one. A locator marked `@80f77b73b` (2026-10-01) was read at that pin and not re-read since. `__version__` is `2.1.0-dev1`. The edge-reduction code merged in keripy PR #1681 and the `DI2I` implementation merged in PR #1564 were written by the corpus's author, so their comments about what the specification says are an interested party's claims, and markers here rest on the specification text instead. The SEDI test fixtures (`tests/sedi/test_sedi.py`, `tests/sedi/test_ipex_sedi.py`) are evidence of what the spec author intends credentials to look like, not library behavior. Mined in raw/09, raw/11, raw/16 and raw/22.
- keripy conversations — Sam Smith's comments in WebOfTrust/keripy issues, pull requests and discussions. Numbers used: PR #1505, discussion #1550, PR #1564, discussion #1515, discussion #1566, PR #1612, PR #1576, discussion #1574, PR #1681, PR #1786. Each citation gives the comment URL and date; comment bodies were read from the 2026-10-14 fetch cached under `.ignored/sam-rulings-cache/`, at their edited text, except PR #1681, read from the 2026-11-03 fetch, and PR #1786, read from `gh api` on 2026-12-03. [proposal] throughout. Mined in raw/21.
- keripy discussion #1098 — ACDC with Static Age Predicate Proof SMT, Sam Smith. https://github.com/WebOfTrust/keripy/discussions/1098, created 2025-10-27, last edited 2026-09-26, fetched 2026-10-03; without its edit history it is evidence of his position at the last edit. Mined in raw/11 and raw/16.
- keripy discussion #1515 — New Unary Edge Operators to Support SEDI, Sam Smith. https://github.com/WebOfTrust/keripy/discussions/1515, opened 2026-07-17; comments of 2026-07-18 and 2026-10-01 read. Mined in raw/09, raw/11 and raw/21.
- keripy-knowledge — keripy knowledge base (`20-crosswalk.md`, `30-invariants.md`, `31-landmines.md`), Daniel Hardman. dhh1128/keripy, branch `knowledge` @`9489ac9bd`. Recon findings such as landmine L15 are hypotheses at the commit they were made against (`60ab9e08d`), not facts at the current pin. Mined in raw/08.
- papers — Daniel Hardman's papers (`acdc-vc-diff.md`, `acdc-and-mtc.md`, `wtbo.md`). dhh1128/papers, repository root, main @`68a5e2f76` (2026-10-03). The author's framing, not normative text. Mined in raw/05 and raw/06.
- public-schema — Provenant's public ACDC schema corpus (vLEI, telco, dossier base). provenant-dev/public-schema, repository root, main @`95a07e544` (2026-06-16). Evidence about what real schemas do, not about what the specification requires. Mined in raw/11.
