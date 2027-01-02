- Topic Name: `toolchain-and-package-signing`
- Start Date: 2026-12-22
- RFC PR: [vlang/rfcs#47](https://github.com/vlang/rfcs/pull/47)
- V Issue: [vlang/v#35631](https://github.com/vlang/v/issues/35631)

# Summary

Give what the V toolchain and vpm distribute a checkable origin:

1. vpm verifies the Ed25519 signature of the index and advisories of a registry set through
   `VPM_REGISTRY`, with a key the client already trusts. Keys can rotate, and an older index is
   refused.
2. Every tagged V release carries a signed list of its artifacts.

This does not protect installs yet. vpm cannot download registry archives, so after a verified hit
`v install` still clones from the URL that a public vpm server names. Until that changes, only
`v audit` acts on the verified data. Default servers are a later phase, and `v up` is unchanged.

# Motivation

Today the V toolchain trusts transport, not signatures:

- The registry protocol in `cmd/tools/vpm` signs its index, but the client never checks it. The
  signing key is "whatever `public_key` the server sent".
- `v audit` reads an unsigned advisory feed. An attacker who can edit it can hide a vulnerability.
- `v.mod.lock` records the commit and content hash of each module, but nothing about the registry.
- Release archives have no signature. Whoever can replace one on GitHub also changes the digest
  shown there.

Signatures make a compromised mirror, registry host, release or GitHub account detectable.

# Guide-level explanation

On first use of a registry, vpm checks the signed index and then remembers the key:

```sh
export VPM_REGISTRY=https://registry.example/v
v audit
# vpm: trusting key d75a98...511a for https://registry.example/v on first use
```

To avoid trusting the first answer, run `v registry trust https://registry.example/v <public key>`
beforehand, with the key you got from the operator.

If the registry later answers with a new key that the old one has not signed, vpm stops:

```text
vpm: the registry at https://registry.example/v is signed by a key this client does not trust.
trusted: d75a98...511a, served: 3d4017...660c
If the operator confirms the new key, run `v registry trust https://registry.example/v <key>`.
```

`v install` verifies the metadata it reports in the same way, and records the key and index version
in `v.mod.lock`. Commit it, so that a CI machine starts from your trusted key.

An operator runs `v registry sign` after each change and before expiry, then `v registry serve`.

To check a downloaded release, put `v-release.json` and `v-release.json.sig` next to it:

```sh
v check-release v_linux.zip
# v_linux.zip: OK, V 0.5.4, commit 1a2b3c...
```

These `v registry` subcommands, except `serve`, and `v check-release` are new.

# Reference-level explanation

Out of scope: a malicious maintainer, a stolen signing key before users learn about it, a
compromised developer machine, denial of service, and the content of a module's git repository.

## Common signature rules

- The algorithm is Ed25519. Keys and signatures are lowercase hex unless stated otherwise.
- The signed input is the exact bytes received, after HTTP decoding. JSON is never re-encoded.
- Every signed document names its type in `schema`. The client checks it after the signature, so a
  signature for one document type is useless for another. Unknown other fields are ignored.
- **The client's trusted key set decides which signature is required**, never a served file. A
  missing signature, or one that the trusted key does not verify, is an error.
  Another algorithm later needs a new key entry in the client, a new `schema` and a new path.

## Registry verification

The signed protocol is used only when `VPM_REGISTRY` is set, and only for metadata: vpm reports a
module that the registry holds, then asks `GET /api/packages/<name>` on a vpm server and clones the
repository named in the answer. That server may have another module of the same name, and until the
registry can install archives this confusion remains, also after a verified hit. Once it can, a
signed hit ends the lookup.

### The signed index

`SignedIndex` in `registry.v` has only `modules` today. It gains four fields:

```json
{
  "schema": "vpm-index/v1",
  "sequence": 42,
  "expires_at": 1801526400,
  "advisories_sha256": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945",
  "modules": {}
}
```

`sequence` is a positive integer that each signing increases. `expires_at` is a Unix time in
seconds, from which the index is refused. `advisories_sha256` is the hash of the exact body of
`/advisories.json`.

| Route | Body |
| --- | --- |
| `GET /index.json` (new) | the signed bytes |
| `GET /signature.sig` | JSON string with the hex signature over them, as today |
| `GET /advisories.json` | the bare JSON array, as today |
| `GET /rotations.json` (new) | JSON array of [rotations](#key-rotation), or `[]` |

The advisories share the signature, sequence and expiry of the index, so an old feed cannot be
combined with a new index.

`v registry sign` reads the index, advisories and seed from their current places, increases
`sequence`, sets `expires_at` 30 days ahead (or `--days N`), and writes the served documents and
public key to `.vpm-registry/signed/`. `v registry serve` answers every module route from them and
needs no seed. Without `signed/`, the registry is unsigned and its `public_key` is empty.

If `signed/` is lost, or signing moves to another machine, `--min-sequence N` continues the
numbering: the new `sequence` is at least N. A client's rollback error prints the number it
recorded. Every registry needs its own key, because the index does not name its registry.

### What the client does

Once per run, when it first needs the registry, the client:

1. fetches `/index.json`, `/signature.sig` and `/config.json`;
2. selects the trusted key and verifies the signature;
3. checks `schema`, `expires_at` and the recorded checkpoints;
4. only then saves the pin or a new checkpoint.

Modules are resolved **from the verified index entry itself**, including `yanked`, `dependencies`
and `checksum`. The unsigned `/<module>/@v/...` metadata is not requested.

If the signature or `advisories_sha256` does not match, the client fetches all the files once more
before it fails, since the registry may have been re-signed in between. A failed check ends the
command; vpm does not go on to the public servers.

A dependency needs no registry request if its `v.mod.lock` entry still matches `v.mod` and has a
revision and content hash, which vpm checks. So an expired index or unreachable registry does not
stop a fully locked build.

### Trusted keys

Trust on first use is accepted for registries set by the user. The pin is the file
`$VMODULES/.vpm/registry-keys/<sha256 of the normalized URL>.json`, with the fields `url`,
`public_key`, `sequence` and `index_sha256`. Normalization lowercases the scheme and host, and
removes the default port and trailing slashes, so two paths on one host have separate pins. The
trusted key is:

1. the pinned key, if there is one;
2. otherwise the key recorded for this URL in the project's `v.mod.lock`;
3. otherwise the `public_key` in `/config.json`, with the first-use message.

`v registry trust URL KEY` replaces the pin, with `sequence` 0 and an empty `index_sha256`, which
also recovers from a stolen or lost key.

A registry that answers 404 for `/index.json`, or has an empty `public_key`, is unsigned. It works
as today, with a warning, unless a pin or lockfile record exists; then it is an error. Any other
failed request is also an error, never "unsigned".

### Rollback and the lockfile

`v.mod.lock` gains an optional top-level object with a checkpoint for each registry a run used:

```json
"registries": {
  "https://registry.example/v": {
    "public_key": "d75a98...511a",
    "sequence": 42,
    "index_sha256": "9f86d0...0a08"
  }
}
```

The verified index is compared with both the pin and the lockfile record, where they exist:

| Served index | Result |
| --- | --- |
| not the recorded key, and no rotation leads to it | error |
| `sequence` lower than recorded | error: rollback |
| same `sequence`, other SHA-256 | error: two indexes with one number |
| same `sequence` and SHA-256, or higher `sequence` | accepted, and the pin moves forward |

A run that does not contact the registry compares nothing. One that does, and writes the lockfile,
moves the record of that registry forward; `--locked` and `--frozen` only compare. Every rewrite of
the lockfile preserves the other records, also in a run without `VPM_REGISTRY`. After
`v registry trust`, the user also removes the old lockfile record; the error names it.

The lockfile version stays 1. An older vpm ignores `registries` and drops it in a rewrite.

### Key rotation

An entry of `/rotations.json` has `old_key`, `new_key` and `signature`. The old key signs this
text, where each of the three lines ends with one `\n`:

```text
vpm-key-rotation/v1
<old_key in hex>
<new_key in hex>
```

If the served key is not the trusted one, the client follows valid entries from the trusted key,
visiting each key once. If that reaches the served key, and it verifies the index, the pin moves.
`sequence` continues. `v registry sign --new-key FILE` adds the entry and signs with the new seed.
Old entries are kept.

### Advisories

With `VPM_REGISTRY` set and no `--advisories`, `v audit` verifies the index as above and requires
the feed to match `advisories_sha256`. In a project it also uses the record in `v.mod.lock`, but
never writes it. A mismatch or expired index is an error.

A local file or URL passed with `--advisories` stays allowed unsigned. Without `VPM_REGISTRY`,
`v audit` still asks a vpm server for `/advisories.json`, a route that vlang/vpm does not have.

## Release manifests

Each tagged release, including `weekly.*` tags, has two more assets. `v-release.json`:

```json
{
  "schema": "v-release/v1",
  "tag": "0.5.4",
  "commit": "<full SHA>",
  "artifacts": [
    { "name": "v_linux.zip", "size": 12345678, "sha256": "<hex>" }
  ]
}
```

`v-release.json.sig` is the raw 64-byte signature over that file, so that a user who has no V yet
can check it with OpenSSL:

```sh
openssl pkeyutl -verify -pubin -inkey v-release.pub -rawin \
  -in v-release.json -sigfile v-release.json.sig
```

- The manifest lists every uploaded archive, but not GitHub's generated source archives. It has no
  expiry, because what a tag contains does not become false.
- The `release-publish` job of `release_ci.yml` writes the manifest. A maintainer signs it
  afterwards. The release key is **not** stored in GitHub, or it would fall with the account.
- The signing script requires `commit` to be the target of the release tag, and the tag to be
  signed by a maintainer. `show_manual_release_cmd.vsh` already prints `git tag -s`, but not every
  tag is signed today: `0.5.3` and `weekly.2026.50` are not.
- The script also checks the archives against the manifest. Both come from the same CI job, so this
  finds only later changes. If CI or the account was compromised before signing, the signature
  covers a bad archive, which only reproducible builds can detect.
- If the job replaces the assets of a tag, the manifest has to be signed again.

`v check-release FILE...` works offline. It verifies the signature, finds each file by base name,
and compares size and SHA-256. Anything missing is an error. The printed tag shows if an old
release was served as the latest one.

The accepted keys are compiled into the command, a new one at least one release before its first
use. The key is also published as `v-release.pub` in the V repository and on vlang.io.

### `v up` is unchanged

`v up` follows the tip of `master`, and manifests exist only for tagged releases, so it keeps
trusting git and TLS. It gets no downgrade check: a guard that compared the target with `HEAD`
([vlang/v#35658](https://github.com/vlang/v/pull/35658)) refused up-to-date checkouts.

## Later phase: the default servers

vlang/vpm has no `/index.json`, `/signature.sig`, `/config.json` or `@v` routes. Before a V release
may require signatures from `vpm.vlang.io` and `vpm.url4e.com`, both must serve:

- `/index.json` with `"schema": "vpm-packages/v1"`, the other fields above, and instead of
  `modules` the object `"packages": {"ui": {"url": "https://github.com/vlang/ui", "vcs": "git"}}`
  for every package;
- `/signature.sig`, `/advisories.json` and `/rotations.json` as above.

vpm then takes `url` and `vcs` from the signed entry. The keys are compiled into vpm next to
`default_vpm_server_urls`, without trust on first use. From that release on, an unsigned default
server is an error. Servers given with `--server-url` or `--mirror` follow the rules for user-set
registries: a pin per URL, trust on first use, and a warning if unsigned. A mirror that serves a
copy of the default index can be pinned to the default key with `v registry trust`.

This authenticates the mapping from a name to a repository, not the content. The key has to be
online, so it protects against a mirror or proxy, not a compromise of the signing server.

## Compatibility and migration

- Released versions of vpm request neither `/index.json` nor `/signature.sig` and keep working. The
  advisory feed stays a bare array because `v audit` accepts nothing else.
- `v registry serve` no longer signs with `VPM_REGISTRY_KEY` or `signing.key`. An operator who
  relies on that has to run `v registry sign`, which reads the same key.
- The draft [vlang/v#36365](https://github.com/vlang/v/pull/36365) has to be adapted to this text.

# Drawbacks

- An operator has to re-sign before expiry, or clients stop. A wrong client clock does the same.
- Signing by hand delays each release.
- Trust on first use does not protect the first contact, but refusing it breaks existing setups.
- The client downloads the whole index, not the metadata of one module.

# Rationale and alternatives

**An envelope with several signatures.** The list is itself unsigned, so entries can be stripped.
The client still needs its own rule about what is required.

**Signed git tags or Sigstore keyless only.** Tags do not cover binaries or registry metadata.
Keyless makes GitHub the identity provider, whose compromise is in scope.

**Checksums next to the assets.** GitHub shows digests today, and internal CI artifacts of
`bootstrapping_ci.yml` have `.sha256` files. Both fail when the host is compromised.

**Full TUF.** One registry key does not need its roles, thresholds and delegation yet.

**Do nothing.** The model stays "trust TLS and the server".

# Prior art

- The Update Framework (TUF): versioned, expiring metadata and rollback protection.
- Debian: a signed `Release` file covers the package lists, which hold the package hashes.
- Zig signs release archives with minisign. npm signs packages in its registry.
- `v attest` ([vlang/v#36369](https://github.com/vlang/v/pull/36369)) signs the content hash of an
  installed module with a user's own key. Such keys are never trusted here.

# Unresolved questions

- Who holds the release key, and who can replace it if it is lost?
- Is 30 days the right default lifetime for an index?
- Who operates the signing key of the default servers?

# Future possibilities

- Installing registry archives, checked against the signed `checksum`.
- `v list --verify`, which checks installed modules against `v.mod.lock`.
- An offline threshold root with delegated, cross-signed keys.
- Post-quantum signatures. `x.crypto.mldsa` is experimental, and `x.crypto.slhdsa` requires
  OpenSSL 3.5 or newer.
- Reproducible builds with independent attestations.
- A compiler SBOM and per-`vlib` manifests.
- Signed statements for `master`, and verification in `v up` and `setup-v`.
- A transparency log for vpm publishes.
