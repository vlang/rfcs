- Topic Name: `toolchain-and-package-signing`
- Start Date: 2026-12-22
- RFC PR: [vlang/rfcs#00000](https://github.com/vlang/rfcs/pull/00000)
- V Issue: [vlang/v#00000](https://github.com/vlang/v/issues/00000)

# Summary

Give every artifact the V toolchain and vpm distribute an authenticated,
checkable origin:

- signed release manifests for the `v` compiler and the standard library
  shipped with it;
- a signed vpm registry index, with the registry key pinned by the client;
- a lockfile that carries the registry checkpoint it was resolved against;
- reproducible builds and independently signed rebuild attestations;
- a key hierarchy that can rotate, revoke and migrate to post-quantum
  signatures without breaking old clients.

The first implementation slice is deliberately small: verify the vpm registry
index signature in the client, using a key the client already trusts, instead
of the key the registry serves about itself. The rest is tracked separately.

# Motivation

Today the V toolchain trusts transport, not signatures:

- `v up` runs `git pull --rebase https://github.com/vlang/v master`. It
  verifies nothing about the commit it receives beyond TLS and Git's own
  object hashes.
- Release artifacts in CI are published with `.sha256` sidecars. A checksum
  served next to the artifact it describes proves transport integrity, not
  origin: a compromised release host can replace both.
- The vpm registry signs its canonical index with ed25519 and serves the
  signature at `/signature.sig`, but the client never checks it. The index
  also advertises its own `public_key`, so the current answer to "which key
  signed this" is "whatever key the server sent".
- `v.mod.lock` records the resolved commit and a SHA-256 of the module content,
  and the hash is checked after a clone. That is a good integrity primitive,
  but the lock contains no statement from the registry: a compromised
  registry can influence what is resolved in the first place.
- `v audit` reads an advisory feed that is not itself signed. An attacker who
  can edit the feed can hide a vulnerability instead of reporting it.

The threat is not only a malicious maintainer. It is a compromised GitHub
account or release, a mirror, a CI runner, a package registry, or a local
cache. Signatures do not prevent those compromises; they make the result
detectable, attributable and revocable.

# Guide-level explanation

After this proposal, a V user meets signing in four places.

## Updating the compiler

`v up` fetches the release manifest for the target commit, verifies its
signatures, checks that the manifest covers the commit and the artifacts it is
about to use, and only then updates. A manifest that is missing, expired, or
signed by an unknown key is an error, not a warning.

A user can inspect the result:

```sh
v version --json
# { "version": "0.5.4", "commit": "...", "manifest": "verified", ... }
```

## Installing modules

`v install` verifies the registry index against a pinned key before it uses
metadata from that registry. `v install --locked` additionally verifies that
the lockfile's recorded registry checkpoint is consistent with the index it
sees, so a registry cannot quietly rewrite the past.

A changed registry key is a hard error with a recovery path:

```
vpm: the registry at https://vpm.vlang.io is signed by a key this client
does not trust. The trusted key is ...; the served key is ...
If the registry rotated its key, verify the rotation notice at
https://vlang.io/security and run `v pm key rotate <file>`.
```

## Checking what is installed

`v pm verify` re-hashes the installed modules and compares them with
`v.mod.lock`. It reports modules that match, modules that drifted, and modules
that the lock does not know about.

## Independent rebuilds

A user who rebuilds a module can produce an attestation signed with their own
key:

```sh
v pm attest <module> --key ~/.config/v/rebuild.key
```

Attestations are separate files. They are never written into the official
manifest, so trust does not collapse back onto one party.

# Reference-level explanation

## Threat model

In scope:

- a compromised release host, mirror or registry;
- a compromised maintainer account or CI token;
- substitution of an artifact while keeping the old metadata;
- rollback to an older, validly signed release;
- a stolen signing key, and the need to revoke it;
- long-term forgery risk from a future quantum adversary.

Out of scope for the first iteration:

- a compromised developer machine that produces a validly signed but
  malicious build (reproducibility and review are the mitigations);
- a fully compromised root key without a surviving custodian;
- denial of service.

## Trust hierarchy

Borrow the role separation that TUF uses, rather than one omnipotent key:

```
root (offline, threshold, PQ-hybrid)
├── release key      signs V toolchain manifests
├── registry key     signs vpm index, snapshot and timestamp metadata
├── advisory key     signs security advisories
└── rebuilder keys   sign independent attestations (not trusted by default)
```

Requirements:

- The root is offline, held by several custodians, and threshold-signed.
  A single stolen laptop must not be able to mint a new root.
- Subkeys are delegated by the root and have an expiry.
- Every subkey is bound to the root by a cross-signed attestation, the same
  shape as Odyssey Linux's `odyssey-key-attestation.txt`: the root signs the
  subkey, and the subkey signs the root.
- The root can revoke a subkey. A revocation is itself signed and published
  in two places.
- Public keys are published at `vlang.io/security` and in a keys repository,
  never only next to the artifacts they verify.

## Metadata and signature envelopes

A signature envelope is versioned and algorithm-agile:

```json
{
  "schema": "v-signature/v1",
  "signed": { "path": "v-release.json", "sha256": "..." },
  "signatures": [
    { "alg": "ed25519", "key_id": "release-2026", "sig": "..." },
    { "alg": "ml-dsa-65", "key_id": "release-2026-pq", "sig": "..." }
  ]
}
```

Rules:

- The `signed` entry names the exact bytes that were signed, by path and
  SHA-256. A verifier never re-encodes JSON to check a signature; it verifies
  the bytes it received.
- Unknown algorithms are skipped, but at least one algorithm the verifier
  understands must verify.
- A manifest has an expiry and a version. A stale manifest is rejected, so a
  mirror cannot serve an old release forever.
- Algorithm identifiers are registered in the RFC, not inferred from key size.

## Algorithms and crypto agility

Start with Ed25519 plus ML-DSA-65 (FIPS 204) as a hybrid pair. `x.crypto.mldsa`
and `x.crypto.slhdsa` already exist in the V ecosystem, so no new primitive is
required for the first step. SHA-256 is used for content addressing; SHA-512
and SHA3-512 can be added to the manifest as a second digest when the format
version moves.

Rationale for hybrid rather than PQ-only: classical verifiers must keep
working during the transition, and a PQ-only signature would make every old V
installation unable to check a new release. Both signatures must verify.

## vpm verification

The registry already has the pieces:

- `Registry.canonical_json()` defines exactly what is signed;
- `Registry.signature()` produces the hex ed25519 signature;
- `Registry.verify_signature(public_key, sig)` verifies it;
- `/config.json` publishes `public_key`.

What changes:

1. A new `GET /index.json` route serves `canonical_json()` verbatim.
2. The client fetches `/index.json`, `/signature.sig` and `/config.json`,
   verifies the signature over the received bytes, and caches the result for
   the process.
3. The trust anchor is a pin, not the served key:
   - a key shipped in the V installation for the default registries;
   - a per-host pin in `$VMODULES/.vpm/registry-keys/` for other registries,
     established on first use (trust on first use) and never silently
     replaced.
4. A key change is an error unless accompanied by a rotation statement signed
   by the old key.
5. Module metadata fetched from `/<module>/@v/...` is cross-checked against
   the verified index: the name, version and checksum must match. This is what
   binds a per-module response to the signed whole.
6. Unsigned registries keep working only when the user configured them
   explicitly and no pin exists; the client prints a warning. The default
   registries are never allowed to be unsigned.

## Compiler releases and `v up`

A release manifest lists:

```json
{
  "schema": "v-release/v1",
  "version": "0.5.4",
  "commit": "<full sha>",
  "source": { "path": "v-0.5.4.tar.gz", "sha256": "..." },
  "artifacts": [
    { "os": "linux", "arch": "x86_64", "path": "v_linux_amd64.zip", "sha256": "..." }
  ],
  "sbom": { "path": "v-0.5.4.spdx.json", "sha256": "..." },
  "bootstrap": { "stage0_sha256": "...", "stage1_sha256": "..." },
  "expires_at": "2027-06-22T00:00:00Z"
}
```

`v up` verifies the manifest for the target commit before updating. It also
refuses a target commit older than the installed one unless the user asks for
a downgrade, which closes silent rollback.

## vlib

`vlib` ships inside the compiler tree, so the release manifest covers it. In
addition, a per-module manifest records the hash of each `vlib` module. This
lets an installed `v` detect a mixed or locally tampered installation, and
lets a third-party build state which `vlib` it used.

The resolver must keep preferring the signed standard library over a vpm
module with the same import path, and the manifest records that decision.

## Bootstrap and reproducibility

V is self-hosting. A signature over the final binary is only meaningful if the
binary can be reproduced from source. The proposal therefore publishes:

- the hash of each bootstrap stage, from `v.c` to the final compiler;
- the exact toolchain used at each stage;
- independent rebuild attestations, signed by the rebuilder.

`SOURCE_DATE_EPOCH` is already supported by the build; the manifest records
the value used. A rebuild that differs is evidence, not noise: it must be
reported with the four inputs (recipe commit, timestamp, toolchain, flags)
that a reproduction has to match.

## Advisories and SBOM

The advisory feed consumed by `v audit` is signed with the advisory key and
has an expiry. The SPDX SBOM vpm already produces is attached to the release
manifest by hash. An unsigned or expired advisory feed is an error.

## Compatibility and migration

- Old clients ignore the new files and keep working.
- New clients accept old unsigned registries only as described above.
- The lockfile format gains an optional `registry` block; lockfile version 1
  remains readable.
- No signature is required to build V from a git checkout in the first phase;
  verification is enabled by default for `v up` and for the default vpm
  registries.

# Drawbacks

- Key custody is operational work: offline media, quorum, rotation drills.
  A small project can get this wrong, and a lost root is worse than no
  signature.
- Users must be able to recover from a false alarm without being trained to
  bypass every warning.
- Reproducibility requires matching toolchains and timestamps, which is the
  expensive part.
- More manifests mean more code that can itself have bugs. The verifier must
  be small, boring, and tested against tampered inputs.
- Signing does not stop a malicious maintainer. It only makes the statement
  attributable.

# Rationale and alternatives

**Signed git tags only.** Cheap, but `git pull` does not verify tags today,
and a tag signature says nothing about release binaries or vpm artifacts.

**Sigstore keyless only.** Excellent UX in CI, and V could use GitHub's OIDC
identity. But it makes GitHub the identity provider, needs network access to
Fulcio and Rekor at verification time (or a cached bundle), and does not give
an offline root. Use keyless for CI-produced artifacts as an additional
signature, not as the root.

**Checksums in the release notes.** This is what exists. It fails exactly
when the release host is compromised.

**TUF.** The role model here is TUF's root/targets/snapshot/timestamp split,
and the proposed metadata names mirror it. Reusing TUF metadata formats
directly is an alternative worth evaluating; the argument for a V-native
format is that vpm already has a registry protocol and a lockfile, and a
small verifier is easier to audit than a full TUF client.

**Do nothing.** The current model is "trust TLS and the server". It is
simple, and it is what most language package managers still do. It is not
adequate for a toolchain that bootstraps itself and installs arbitrary code.

# Prior art

- The Update Framework (TUF) and its use by PyPI, conda, Docker Content Trust
  and others: threshold roles, expiry, rollback protection.
- Sigstore/cosign and Rekor: keyless signing and transparency logs.
- Debian/Ubuntu: signed `Release`/`InRelease` metadata, with package hashes in
  `Packages`; individual `.deb` files are not signed.
- Arch Linux: PGP-signed packages and databases.
- Guix: reproducible builds plus `guix challenge` for independent rebuilds.
- Go modules: the checksum database (`sum.golang.org`) as a transparency log
  over module hashes.
- Odyssey Linux: cross-signed XBPS RSA and cosign keys, and a four-signature
  PQSig manifest (RSA-4096/PSS, ML-DSA-87, SLH-DSA-SHA2-256s, FAEST-256s).
- SLSA/in-toto: provenance as a signed statement about a build.

# Unresolved questions

- Which custodian set holds the root, and what threshold? Who can recover a
  lost share?
- Should the default registry key be compiled into `vpm`, or read from a
  signed file in the V installation? Compiled-in is simpler to make
  non-bypassable; a file is easier to rotate.
- Do we adopt TUF metadata verbatim, or keep the V-native format sketched
  here?
- Is TOFU acceptable for non-default registries, or should they require an
  explicit `v pm key trust` action?
- Which PQ algorithm is the default pair: ML-DSA-65, ML-DSA-87, or a
  SLH-DSA variant for the root?
- How are rebuild attestations discovered and aggregated? A separate log, or
  files alongside the manifest?
- What is the support policy for old clients after a root rotation?

# Future possibilities

- A transparency log for vpm publishes, so a registry cannot show different
  versions to different users without a detectable split view.
- Registry mirrors that can be verified without trusting the mirror.
- `v pm audit --fix` using signed advisories.
- Attestations for the VS Code extension, vls binaries, Docker images and the
  `setup-v` GitHub Action.
- Threshold signing for release keys, so a single stolen laptop cannot ship a
  compiler.
- Post-quantum-only mode once old clients are out of support.
