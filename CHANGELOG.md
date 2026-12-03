<!--
Guiding Principles:

Changelogs are for humans, not machines.
There should be an entry for every single version.
The same types of changes should be grouped.
Versions and sections should be linkable.
The latest version comes first.
The release date of each version is displayed.
Mention whether you follow Semantic Versioning.

Usage:

Change log entries are to be added to the Unreleased section under the
appropriate stanza (see below). Each entry should have following format:

* [#PullRequestNumber](PullRequestLink) message

Types of changes (Stanzas):

"Features" for new features.
"Improvements" for changes in existing functionality.
"Deprecated" for soon-to-be removed features.
"Bug Fixes" for any bug fixes.
"Client Breaking" for breaking CLI commands and REST routes used by end-users.
"API Breaking" for breaking exported APIs used by developers building on SDK.
"State Machine Breaking" for any changes that result in a different AppState
given same genesisState and txList.
Ref: https://keepachangelog.com/en/1.0.0/
-->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)

## Unreleased

### Bug Fixes

* [#791](https://github.com/babylonlabs-io/finality-provider/pull/791) fix: patch CVEs in the finality-provider image and binaries: build with Go 1.26.11 (CVE-2026-97054), runtime image on Alpine 3.24 with `apk upgrade`, and bump babylon v4.2.0 (GO-2025-4157, GO-2025-4159, GO-2025-4211, GO-2025-4214), cometbft, grpc, x/net, x/text, x/crypto, otel, klauspost/compress, gorilla/websocket, go-jose, go-getter, msgpack, edwards25519, lnd/kvdb (drops pgx v4, GO-2026-5004, GO-2026-4518), etcd, runc, mapstructure, moby/sys/user and aws-sdk-go-v2 s3 (GO-2026-5764); remove the `.trivyignore` entries that match no module (GO-2026-5932 on the deprecated x/crypto/openpgp has no fix)
* [#788](https://github.com/babylonlabs-io/finality-provider/pull/788) fix: build with the Go 1.26.10 toolchain for the crypto/x509 CA-distrust fix (CVE-2026-111943, GO-2026-6809); bump sonic to v1.15.0 for Go 1.26 toolchain compatibility
* [#779](https://github.com/babylonlabs-io/finality-provider/pull/779) fix: use `syscall.Stdin` to avoid gosec G115 uintptr->int overflow warning in `term.ReadPassword`
* [#777](https://github.com/babylonlabs-io/finality-provider/pull/777) fix: align pubrand and proof indexing with actual block heights

## v2.0.2

### Bug fixes

* [#GHSA-4jmp-x7mh-rgmr](https://github.com/babylonlabs-io/finality-provider/security/advisories/GHSA-4jmp-x7mh-rgmr) fix: eots pk sk verification

## v2.0.1

### Improvements

* [#751](https://github.com/babylonlabs-io/finality-provider/pull/751) feat: remove failing msg from batch
* [#754](https://github.com/babylonlabs-io/finality-provider/pull/754) feat: adds logic for advanced reset

## v2.0.0

### Improvements

* [#724](https://github.com/babylonlabs-io/finality-provider/pull/724) chore: check and return err gen rnd
* [#725](https://github.com/babylonlabs-io/finality-provider/pull/725) chore: adds check for pk from bytes
* [#726](https://github.com/babylonlabs-io/finality-provider/pull/726) chore: add lock in localmngr
* [#730](https://github.com/babylonlabs-io/finality-provider/pull/730) chore: bump babylon to `v4.0.0-rc.3`
* [#732](https://github.com/babylonlabs-io/finality-provider/pull/732) feat: add version metric
* [#734](https://github.com/babylonlabs-io/finality-provider/pull/734) chore: rm unused cfg val
* [#735](https://github.com/babylonlabs-io/finality-provider/pull/735) chore: use counter prometeus
* [#736](https://github.com/babylonlabs-io/finality-provider/pull/736) chore: disable flag on unsafe/test RPCs
* [#737](https://github.com/babylonlabs-io/finality-provider/pull/737) chore: add fp identifier to logs
* [#739](https://github.com/babylonlabs-io/finality-provider/pull/739) chore: bump babylon to `v4.0.0`
* [#738](https://github.com/babylonlabs-io/finality-provider/pull/738) chore: prevent EOTS private key extraction via duplicate height validation

## v2.0.0-rc.5

### Improvements

* [#709](https://github.com/babylonlabs-io/finality-provider/pull/709) chore: query indexed block
* [#711](https://github.com/babylonlabs-io/finality-provider/pull/711) chore: improve proof batch building
* [#715](https://github.com/babylonlabs-io/finality-provider/pull/715) feat: batch eots sign
* [#717](https://github.com/babylonlabs-io/finality-provider/pull/717) chore: remove bsns and phase 3

## v2.0.0-rc.4

### Improvements

* [#646](https://github.com/babylonlabs-io/finality-provider/pull/646) chore: adds more e2e for cosmos
* [#647](https://github.com/babylonlabs-io/finality-provider/pull/647) chore: unify methods in eotsmanager
* [#657](https://github.com/babylonlabs-io/finality-provider/pull/657) chore: cleanup cc interface
* [#663](https://github.com/babylonlabs-io/finality-provider/pull/663) bump cosmos contracts and bbn sdk
* [#662](https://github.com/babylonlabs-io/finality-provider/pull/662) chore: grpc server configurable msg size
* [#666](https://github.com/babylonlabs-io/finality-provider/pull/666) chore: go bump 1.25
* [#669](https://github.com/babylonlabs-io/finality-provider/pull/669) feat: adds hot backup for fpd
* [#673](https://github.com/babylonlabs-io/finality-provider/pull/673) chore: change default cosmwasm cfg values
* [#685](https://github.com/babylonlabs-io/finality-provider/pull/685) chore: add missing highest voted height
* [#687](https://github.com/babylonlabs-io/finality-provider/pull/687) chore: remove failed msgs from batch when fail
* [#689](https://github.com/babylonlabs-io/finality-provider/pull/689) chore: fix cmt block fetching
* [#699](https://github.com/babylonlabs-io/finality-provider/pull/699) fix: we should only remove expected errs
* [#701](https://github.com/babylonlabs-io/finality-provider/pull/701) chore: faster bcd e2e
* [#703](https://github.com/babylonlabs-io/finality-provider/pull/703) chore: better err msg for file keyring missing unlock
* [#705](https://github.com/babylonlabs-io/finality-provider/pull/705) chore: voted at cosmos query

### Bug fixes

* [#668](https://github.com/babylonlabs-io/finality-provider/pull/668) fix: index in cmtcrypto.Proof
* [#681](https://github.com/babylonlabs-io/finality-provider/pull/681) fix: latest finalized query

## v2.0.0-rc.3

### Improvements

* [#634](https://github.com/babylonlabs-io/finality-provider/pull/634) chore: unify proof building

### Bug fixes

* [#637](https://github.com/babylonlabs-io/finality-provider/pull/637) chore: prevent flappy e2e
* [#638](https://github.com/babylonlabs-io/finality-provider/pull/638) fix: bsn always use ctx sign

## v2.0.0-rc.2

### Bug fixes

* [#622](https://github.com/babylonlabs-io/finality-provider/pull/622) fix: bbn tip height unused
* [#621](https://github.com/babylonlabs-io/finality-provider/pull/621) fix: benchmark commit pub rnd


### Improvements

* [#606](https://github.com/babylonlabs-io/finality-provider/pull/606) chore: make cosmos e2e run in parallel
* [#607](https://github.com/babylonlabs-io/finality-provider/pull/607) chore: impl missing methods in cc for cosmos
* [#608](https://github.com/babylonlabs-io/finality-provider/pull/608) chore: fix data race in bcd e2e
* [#610](https://github.com/babylonlabs-io/finality-provider/pull/610) chore: default poll size rollup
* [#625](https://github.com/babylonlabs-io/finality-provider/pull/625) chore: cfg validation

## v2.0.0-rc.1

### Improvements

* [#598](https://github.com/babylonlabs-io/finality-provider/pull/598) chore: recover-rand-proof cosmos
* [#600](https://github.com/babylonlabs-io/finality-provider/pull/600) chore: recover rand proof rollups

### Bug fixes

* [#602](https://github.com/babylonlabs-io/finality-provider/pull/602) fix: use latest height when for ctxsigning

## v2.0.0-rc.0

### Bug Fixes

* [#508](https://github.com/babylonlabs-io/finality-provider/pull/508) fix: fixes registration with sign ctx
* [#568](https://github.com/babylonlabs-io/finality-provider/pull/568) fix: correct logic for ctx signing start

### Improvements

* [#493](https://github.com/babylonlabs-io/finality-provider/pull/493) chore: key migration for test keyring
* [#501](https://github.com/babylonlabs-io/finality-provider/pull/501) chore: signing context
* [#500](https://github.com/babylonlabs-io/finality-provider/pull/500) feat: fpd abstract poller implementation
* [502](https://github.com/babylonlabs-io/finality-provider/pull/502) chore: bump babylon to v3
* [512](https://github.com/babylonlabs-io/finality-provider/pull/512) chore: consumer interface refactor
* [515](https://github.com/babylonlabs-io/finality-provider/pull/515) chore: abstract randomness committer
* [#522](https://github.com/babylonlabs-io/finality-provider/pull/522) cli: refactor CLIs and generalise for rollup FPs
* [516](https://github.com/babylonlabs-io/finality-provider/pull/516) chore: abstract bootstrap
* [#517](https://github.com/babylonlabs-io/finality-provider/pull/518) feat: rollup BSN finality provider setup
* [#526](https://github.com/babylonlabs-io/finality-provider/pull/526) rollup: remove dependency to finality gadget
* [537](https://github.com/babylonlabs-io/finality-provider/pull/537) chore: mv helper methods from fpi
* [#538](https://github.com/babylonlabs-io/finality-provider/pull/538) chore: fix e2e tags and wrap check
* [520](https://github.com/babylonlabs-io/finality-provider/pull/520) chore: migration guide keyring test to file
* [#539](https://github.com/babylonlabs-io/finality-provider/pull/539) api: replace QueryLatestBlockHeight with QueryLatestBlock
* [#547](https://github.com/babylonlabs-io/finality-provider/pull/547) api: consolidate QueryActivatedHeight and QueryFinalityActivatationHeight APIs
* [#542](https://github.com/babylonlabs-io/finality-provider/pull/542) chore: abstract finality submitter
* [#550](https://github.com/babylonlabs-io/finality-provider/pull/550) chore: use context for lifecycle
* [#554](https://github.com/babylonlabs-io/finality-provider/pull/554) chore: rollup e2e parallel
* [#555](https://github.com/babylonlabs-io/finality-provider/pull/555) chore: babylon controller use ctx
* [#558](https://github.com/babylonlabs-io/finality-provider/pull/558) chore: creates cosmos-fpd bsn
* [#551](https://github.com/babylonlabs-io/finality-provider/pull/551)
  chore(rollup): add more tests for rollup bsn
* [#561](https://github.com/babylonlabs-io/finality-provider/pull/561) chore: run e2e in parallel
* [#563](https://github.com/babylonlabs-io/finality-provider/pull/563)
  chore(rollup): add missing fns in controller
* [#569](https://github.com/babylonlabs-io/finality-provider/pull/569)
  chore(rollup): add highest voted height query
* [#567](https://github.com/babylonlabs-io/finality-provider/pull/567) chore:
  e2e cosmos bsn
* [#570](https://github.com/babylonlabs-io/finality-provider/pull/570)
  chore(rollup): don't allow FP program to start if not in allowlist
* [#580](https://github.com/babylonlabs-io/finality-provider/pull/580) chore: bump bbn for v2 compatibility
* [#572](https://github.com/babylonlabs-io/finality-provider/pull/572)
  chore(rollup): ensure pub randomness is timestamped
* [#583](https://github.com/babylonlabs-io/finality-provider/pull/583)
  feat(rollup): sparse pub rand generation
* [#584](https://github.com/babylonlabs-io/finality-provider/pull/584) chore:
  bump go 1.24
* [#586](https://github.com/babylonlabs-io/finality-provider/pull/586) chore:
  init fp metrics
* [#592](https://github.com/babylonlabs-io/finality-provider/pull/592)
  chore(rollup): add unit tests for sparse pub randomness
* [#593](https://github.com/babylonlabs-io/finality-provider/pull/593)
  rollup: sparse pub rand commit leftovers
* [#594](https://github.com/babylonlabs-io/finality-provider/pull/594)
  chore(rollup): remove allowlist requirement for starting rollup FP
* [#595](https://github.com/babylonlabs-io/finality-provider/pull/595)
  chore: bump bbn v3, contracts, bbn sdk

## v1.1.0-rc.1

### Improvements

* [#494](https://github.com/babylonlabs-io/finality-provider/pull/494) Add spec for Consumers.
* [#469](https://github.com/babylonlabs-io/finality-provider/pull/469) chore: e2e unsafe pub rand commit
* [#466](https://github.com/babylonlabs-io/finality-provider/pull/466) feat: hot backup eotsd
* [#487](https://github.com/babylonlabs-io/finality-provider/pull/487) chore: unlock cmd hmac and password from input
* [#489](https://github.com/babylonlabs-io/finality-provider/pull/489) chore: validate keyring-backend in cfg

### Bug Fixes

* [#480](https://github.com/babylonlabs-io/finality-provider/pull/480) chore: add mutex to SignSchnorrSigFromKeyname

## v1.1.0-rc.0

### Bug Fixes

* [#427](https://github.com/babylonlabs-io/finality-provider/pull/427) fix: handle uninitialized commissionInfo when editing fp

### Improvements

* [#436](https://github.com/babylonlabs-io/finality-provider/pull/436) chore: ignore double sign error
* [#435](https://github.com/babylonlabs-io/finality-provider/pull/435) chore: remove unused bitcoinnetwork config
* [#447](https://github.com/babylonlabs-io/finality-provider/pull/447) chore: remove the address
* [#449](https://github.com/babylonlabs-io/finality-provider/pull/449) chore: remove bbn address from eots keys - show and list
* [#450](https://github.com/babylonlabs-io/finality-provider/pull/450) chore: metrics for votes
* [#464](https://github.com/babylonlabs-io/finality-provider/pull/464) chore: fix flaky tests
* [#469](https://github.com/babylonlabs-io/finality-provider/pull/469) feat: unlock eotsd keyring
* [#475](https://github.com/babylonlabs-io/finality-provider/pull/475) chore: bump bbn v2.0.0-rc.0

## v1.0.0

## v1.0.0-rc.6

* [#424](https://github.com/babylonlabs-io/finality-provider/pull/424) Bump Babylon v1.0.0

## v1.0.0-rc.5

### Improvements

* [#374](https://github.com/babylonlabs-io/finality-provider/pull/374) HMAC proto match and remove env requirement.
* [#372](https://github.com/babylonlabs-io/finality-provider/pull/372) Add expected errors to finality vote sending.
* [#364](https://github.com/babylonlabs-io/finality-provider/pull/364) HMAC authentication service between fpd and eotsd.
* [#335](https://github.com/babylonlabs-io/finality-provider/pull/335) chore: fix CosmWasm controller
* [#331](https://github.com/babylonlabs-io/finality-provider/pull/331) Bump Cosmos integration dependencies
* [#335](https://github.com/babylonlabs-io/finality-provider/pull/335) chore: fix CosmWasm controller
* [#358](https://github.com/babylonlabs-io/finality-provider/pull/358) Bump Babylon dependency and add changes related to `x/btcstaking` module
* [#391](https://github.com/babylonlabs-io/finality-provider/pull/391) Improve config and operation doc
* [#382](https://github.com/babylonlabs-io/finality-provider/pull/382) chore: enforcing keyring-backend test in `fpd start` and `eotsd start`
* [#397](https://github.com/babylonlabs-io/finality-provider/pull/397) chore: overwrite randomness proof
* [#399](https://github.com/babylonlabs-io/finality-provider/pull/399) chore: submit immediately
* [#410](https://github.com/babylonlabs-io/finality-provider/pull/410) chore: rollback sign records from eots store
* [#413](https://github.com/babylonlabs-io/finality-provider/pull/413) chore: rm default value for app hash flag
* [#427](https://github.com/babylonlabs-io/finality-provider/pull/427) fix: handle uninitialized commissionInfo when editing fp

## v1.0.0-rc.2

### Improvements

* [#337](https://github.com/babylonlabs-io/finality-provider/pull/337) Cleanup EOTS manager interfaces
* [#351](https://github.com/babylonlabs-io/finality-provider/pull/351) Add recover proof cmd
* [#356](https://github.com/babylonlabs-io/finality-provider/pull/356) Add finality provider `reward-gauges` query cmd

### Bug Fixes

* [#333](https://github.com/babylonlabs-io/finality-provider/pull/333) poller: skip if no new block is polled
* [#328](https://github.com/babylonlabs-io/finality-provider/pull/328) Fix small bias in EOTS private key generation
* [#327](https://github.com/babylonlabs-io/finality-provider/pull/327) fix: no add failed cycles count when chain poller no found new blocks
* [#231](https://github.com/babylonlabs-io/finality-provider/pull/231) fix: withdrawal cli for rewards fp

## v1.0.0-rc.1

## v0.15.1

### Improvements

* [#62](https://github.com/babylonlabs-io/finality-provider/pull/62) **Consumer chain support.**
This PR contains a series of PRs on BTC staking integration, with support for OP stack chains and
Cosmos chains.
* [#314](https://github.com/babylonlabs-io/finality-provider/pull/314) nit: Dockerfile AS casing
* [#320](https://github.com/babylonlabs-io/finality-provider/pull/320) chore: show `pubkey_hex` at `eotsd keys show` and `eotsd keys list`

### Bug Fixes

* [#316](https://github.com/babylonlabs-io/finality-provider/pull/316) fix: typo in config validation

## v0.15.0

### Bug Fixes

* [#296](https://github.com/babylonlabs-io/finality-provider/pull/296) fix: edit finality provider commission-rate
* [#307](https://github.com/babylonlabs-io/finality-provider/pull/307) fix: increment fp_total_failed_votes

### Improvements

* [#251](https://github.com/babylonlabs-io/finality-provider/pull/251) Add nlreturn lint
* [#252](https://github.com/babylonlabs-io/finality-provider/pull/252) Remove interceptors and use context
* [#266](https://github.com/babylonlabs-io/finality-provider/pull/266) Change default config
* [#262](https://github.com/babylonlabs-io/finality-provider/pull/262) Add new command to export pop
* [#284](https://github.com/babylonlabs-io/finality-provider/pull/284) Add new command to delete pop
* [#277](https://github.com/babylonlabs-io/finality-provider/pull/277) Poll many blocks in poller
* [#291](https://github.com/babylonlabs-io/finality-provider/pull/291) chore: remove skip height
* [#294](https://github.com/babylonlabs-io/finality-provider/pull/294) chore: Improve fpd start
* [#297](https://github.com/babylonlabs-io/finality-provider/pull/297) Add new command to validate pop
* [#302](https://github.com/babylonlabs-io/finality-provider/pull/302) Update pop commands to write to a file
* [#301](https://github.com/babylonlabs-io/finality-provider/pull/301) chore: check tx index enabled
* [#308](https://github.com/babylonlabs-io/finality-provider/issues/308) chore: bump babylon to v1.0.0-rc.4

## v0.14.3

### Improvements

* [#253](https://github.com/babylonlabs-io/finality-provider/issues/253) Refactor to start from the last finalized height
* [#260](https://github.com/babylonlabs-io/finality-provider/pull/260) Allow running of jailed fp

## v0.14.2

### Bug Fixes

* [#244](https://github.com/babylonlabs-io/finality-provider/pull/244) fix: save key name mapping
verifies if there is a eots client running
* [#246](https://github.com/babylonlabs-io/finality-provider/pull/246) fix: start fp after register

## v0.14.1

### Bug Fixes

* [#240](https://github.com/babylonlabs-io/finality-provider/pull/240) fix removed printf in cmd command

## v0.14.0

### Improvements

* [#207](https://github.com/babylonlabs-io/finality-provider/pull/207) create finality provider from JSON file
* [#208](https://github.com/babylonlabs-io/finality-provider/pull/208) Remove sync fp status loop
* [#211](https://github.com/babylonlabs-io/finality-provider/pull/211) Clean up unused cmd
* [#214](https://github.com/babylonlabs-io/finality-provider/pull/214) Gradual benchmark
* [#216](https://github.com/babylonlabs-io/finality-provider/pull/216) Add multiple fpd connecting to one eotsd in e2e tests
* [#218](https://github.com/babylonlabs-io/finality-provider/pull/218) Prune used merkle proof
* [#221](https://github.com/babylonlabs-io/finality-provider/pull/221) Cleanup TODOs
* [#228](https://github.com/babylonlabs-io/finality-provider/pull/228) Save key name mapping in eotsd import commands
* [#227](https://github.com/babylonlabs-io/finality-provider/pull/227) Fix FP submission loop
* [#226](https://github.com/babylonlabs-io/finality-provider/pull/226) Update local fp before register
* [#233](https://github.com/babylonlabs-io/finality-provider/pull/233) Refactor CommitPubRand
* [#234](https://github.com/babylonlabs-io/finality-provider/pull/234) eotsd ls command
* [#238](https://github.com/babylonlabs-io/finality-provider/pull/238) bump babylon v1.0.0-rc.1

## v0.13.1

### Bug Fixes

* [#199](https://github.com/babylonlabs-io/finality-provider/pull/199) EOTS signing for multiple finality providers
* [#203](https://github.com/babylonlabs-io/finality-provider/pull/203) fpd cli: Withdraw rewards and set withdraw addr

## v0.13.0

### Improvements

* [#175](https://github.com/babylonlabs-io/finality-provider/pull/175) adds: `eotsd version` command
* [#179](https://github.com/babylonlabs-io/finality-provider/pull/179) Change `btc_pk` text to `eots_pk` in CLI
* [#182](https://github.com/babylonlabs-io/finality-provider/pull/182) Remove fp manager
* [#184](https://github.com/babylonlabs-io/finality-provider/pull/184) eots manager sign record store
* [#189](https://github.com/babylonlabs-io/finality-provider/pull/189) Remove `fpd register-finality-provider` cmd
* [#190](https://github.com/babylonlabs-io/finality-provider/pull/190) Benchmark pub rand
* [#193](https://github.com/babylonlabs-io/finality-provider/pull/193) adds unsafeSignEOTS for e2e tests
* [#195](https://github.com/babylonlabs-io/finality-provider/pull/195) Not block unjailing
* [#197](https://github.com/babylonlabs-io/finality-provider/pull/197) Bump Babylon to v0.18.0

### Bug Fixes

* [#166](https://github.com/babylonlabs-io/finality-provider/pull/166) fix: `eotsd keys add` `--output` flag

### Improvements

* [#149](https://github.com/babylonlabs-io/finality-provider/pull/149) Remove update of config after `fpd keys add`
* [#148](https://github.com/babylonlabs-io/finality-provider/pull/148) Allow command `eotsd keys add` to use
empty HD path to derive new key and use master private key.
* [#153](https://github.com/babylonlabs-io/finality-provider/pull/153) Add `unsafe-commit-pubrand` command
* [#154](https://github.com/babylonlabs-io/finality-provider/pull/154) Use sign schnorr instead of getting private key from EOTS manager
* [#167](https://github.com/babylonlabs-io/finality-provider/pull/167) Remove last processed height
* [#168](https://github.com/babylonlabs-io/finality-provider/pull/168) Remove key creation in `create-finality-provider`
* [#176](https://github.com/babylonlabs-io/finality-provider/pull/176) Refactor
determining start height based on [ADR-35](https://github.com/babylonlabs-io/pm/blob/main/adr/adr-035-slashing-protection.md)

### v0.12.1

### Bug Fixes

* [#158](https://github.com/babylonlabs-io/finality-provider/pull/158) Remove start height validation

## v0.12.0

### Bug Fixes

* [#139](https://github.com/babylonlabs-io/finality-provider/pull/139) Ignore voting power not updated error

### Improvements

* [#127](https://github.com/babylonlabs-io/finality-provider/pull/127) Bump docker workflow version and fix some dockerfile issue
* [#132](https://github.com/babylonlabs-io/finality-provider/pull/132) Replace fast sync with batch processing
* [#146](https://github.com/babylonlabs-io/finality-provider/pull/146) Upgrade Babylon to v0.17.1

### Documentation

[#120](https://github.com/babylonlabs-io/finality-provider/pull/120) Spec of
finality vote submission

## v0.11.0

### Improvements

* [#126](https://github.com/babylonlabs-io/finality-provider/pull/126) Adds linting config
* [#128](https://github.com/babylonlabs-io/finality-provider/pull/128) Upgrade Babylon to v0.16.0

### Documentation

* [#117](https://github.com/babylonlabs-io/finality-provider/pull/117) Spec of
commit public randomness
* [#130](https://github.com/babylonlabs-io/finality-provider/pull/130) Finality
Provider operation documentation

### Bug Fixes

* [#124](https://github.com/babylonlabs-io/finality-provider/pull/124) Ignore
duplicated finality vote error

## v0.10.0

### Improvements

* [#114](https://github.com/babylonlabs-io/finality-provider/pull/114) Bump Babylon version to v0.15.0
* [#102](https://github.com/babylonlabs-io/finality-provider/pull/102) Improve `eotsd keys add` command
* [#104](https://github.com/babylonlabs-io/finality-provider/pull/104) Print fpd binary version
* [#87](https://github.com/babylonlabs-io/finality-provider/pull/87) Rename ChainName to ChainType

## v0.9.1

### Bug Fixes

* [#107](https://github.com/babylonlabs-io/finality-provider/pull/107) Fix commit
start height when the finality activation height is higher than the current
block tip

## v0.9.0

### Improvements

* [#101](https://github.com/babylonlabs-io/finality-provider/pull/101) Add finality activation
height check in finality voting and commit pub rand start height and bump Babylon version to
v0.14.0

## v0.8.0

### Improvements

* [#97](https://github.com/babylonlabs-io/finality-provider/pull/97) Bump Babylon version to v0.13.0
* [#90](https://github.com/babylonlabs-io/finality-provider/pull/90) CLI edit finality provider
* [#91](https://github.com/babylonlabs-io/finality-provider/pull/91) Go releaser setup
  and move changelog reminder out
* [#86](https://github.com/babylonlabs-io/finality-provider/pull/86) Remove running multiple fp instances support
