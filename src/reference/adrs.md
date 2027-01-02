# Architecture decision records

Every locked design decision in Railroad Network is written down as an
Architecture Decision Record (ADR) in the `station` repo. ADRs are
append-only: a changed decision gets a new ADR that supersedes the old one.
When a page on this site and an ADR disagree, **the ADR wins**.

> **Phase numbering.** ADRs written before 2026-08-25 use the old phase
> numbering, where "Phase 2" meant federation. ADR-0017 resequenced the
> plan: Phase 2 is now single-community resilience and Phase 3 is federation.
> ADRs 0001 to 0016 keep the old numbering as written.

The **Status** column is the ADR's own status line. *Proposed* on a decision
that has shipped means the maintainer has not yet formally ratified it; the
code follows it regardless.

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](https://github.com/railroad-network/station/blob/main/docs/adr/0001-rust-workspace-and-dual-license.md) | Rust workspace and dual license | Accepted |
| [0002](https://github.com/railroad-network/station/blob/main/docs/adr/0002-canonical-serialization-dcbor.md) | Canonical serialization via deterministic CBOR (`dcbor`) | Accepted |
| [0003](https://github.com/railroad-network/station/blob/main/docs/adr/0003-bech32-address-format.md) | Human-readable address format: bech32m with HRP `rrn` | Accepted |
| [0004](https://github.com/railroad-network/station/blob/main/docs/adr/0004-own-shamir-implementation.md) | Own Shamir's Secret Sharing implementation over GF(256) | Accepted |
| [0005](https://github.com/railroad-network/station/blob/main/docs/adr/0005-station-signed-settlement.md) | The station signs settlement and cancellation records | Accepted |
| [0006](https://github.com/railroad-network/station/blob/main/docs/adr/0006-m1-client-architecture.md) | The mobile client holds the keys; the station is a local backend | Accepted |
| [0007](https://github.com/railroad-network/station/blob/main/docs/adr/0007-rust-mobile-ffi-uniffi.md) | uniffi-rs generates the mobile bindings to our Rust crypto | Accepted |
| [0008](https://github.com/railroad-network/station/blob/main/docs/adr/0008-mobile-station-transport.md) | The mobile↔station envelope is the security boundary; the transport is a dumb carrier | Accepted |
| [0009](https://github.com/railroad-network/station/blob/main/docs/adr/0009-universal-reputation-algorithm.md) | One reputation formula runs on every station and no community can tune it | Accepted |
| [0010](https://github.com/railroad-network/station/blob/main/docs/adr/0010-marketplace-data-model.md) | A listing is a signed record on the log; the search index is a view that can be thrown away | Accepted |
| [0011](https://github.com/railroad-network/station/blob/main/docs/adr/0011-oracle-tier-model-phase-1.md) | The Phase-1 oracle ladder: two serviceable tiers, a blocked ceiling, and a derived reputation stake | Accepted |
| [0012](https://github.com/railroad-network/station/blob/main/docs/adr/0012-charter-format-and-amendments.md) | The Charter: a self-bootstrapping constitutional document, and how a community changes it | Accepted |
| [0013](https://github.com/railroad-network/station/blob/main/docs/adr/0013-federation-transport-reticulum.md) | Federation and collapse-mode transport is pluggable; Reticulum is the adopted backend, run as an external sidecar | Accepted |
| [0014](https://github.com/railroad-network/station/blob/main/docs/adr/0014-phase-1-dispute-resolution.md) | Phase-1 dispute resolution: a sortition jury with a governance backstop, and the Tier-2 stake that finally bites | Accepted |
| [0015](https://github.com/railroad-network/station/blob/main/docs/adr/0015-electorate-bootstrap-grace.md) | Bootstrapping the electorate: a governance and dispute grace so a young community can actually govern | Accepted |
| [0016](https://github.com/railroad-network/station/blob/main/docs/adr/0016-station-backup-and-key-recovery.md) | Station backup and key recovery: an encrypted archive whose key survives a lost passphrase | Accepted |
| [0017](https://github.com/railroad-network/station/blob/main/docs/adr/0017-resilience-before-federation.md) | Single-community resilience comes before federation | Accepted |
| [0018](https://github.com/railroad-network/station/blob/main/docs/adr/0018-debt-floor.md) | A debt floor bounds how far a member can sign themselves into debt | Accepted |
| [0019](https://github.com/railroad-network/station/blob/main/docs/adr/0019-confirmation-freshness-bound.md) | A freshness bound on `confirmed_at` protects the dispute window | Accepted (superseded for delay-tolerant sync by ADR-0022) |
| [0020](https://github.com/railroad-network/station/blob/main/docs/adr/0020-single-writer-log-dtn-submission.md) | The community log keeps one writer; resilience is delay-tolerant submission, not multi-writer merge | Accepted |
| [0021](https://github.com/railroad-network/station/blob/main/docs/adr/0021-escrowed-offline-spending-certificates.md) | Escrowed offline spending certificates bound the debt floor under partition | Accepted |
| [0022](https://github.com/railroad-network/station/blob/main/docs/adr/0022-admission-clock-time-trust.md) | The admission clock: the station's clock at admission is the only window-bearing clock | Accepted |
| [0023](https://github.com/railroad-network/station/blob/main/docs/adr/0023-emergency-governance-modes.md) | Emergency governance: deciding faster in a crisis without building a coup lever | Accepted |
| [0024](https://github.com/railroad-network/station/blob/main/docs/adr/0024-station-at-rest-encryption-key-ceremony.md) | Station at-rest encryption: a member-keyed encrypted volume unlocked by a boot ceremony | Accepted |
| [0025](https://github.com/railroad-network/station/blob/main/docs/adr/0025-equivocation-dispute-cases.md) | Equivocation cases are a distinct jury case kind with a Lapsed default and identity-anchored sortition | Accepted |
| [0026](https://github.com/railroad-network/station/blob/main/docs/adr/0026-reticulum-sidecar-ratified.md) | The Reticulum sidecar is ratified: pinned `rnsd` 1.5, driven from the station, native Rust deferred | Accepted |
| [0027](https://github.com/railroad-network/station/blob/main/docs/adr/0027-emergency-declaration-activation-and-ttl.md) | Emergency declaration activation is a single first-crossing event, and a part-signed declaration expires | Accepted |
| [0028](https://github.com/railroad-network/station/blob/main/docs/adr/0028-non-mobile-member-wallet.md) | A self-custody CLI member wallet: the non-mobile member device, a sealed-channel client with an offline outbox | Accepted |
| [0029](https://github.com/railroad-network/station/blob/main/docs/adr/0029-federation-identity-profiles-and-carriage.md) | Federation identity, community profiles, and the federation carriage protocol | Accepted |
| [0030](https://github.com/railroad-network/station/blob/main/docs/adr/0030-treaties-ratification-depth-lifecycle.md) | Treaties: ratification, depth, lifecycle, and suspension | Accepted |
| [0031](https://github.com/railroad-network/station/blob/main/docs/adr/0031-cross-community-credit-treaty-accounts.md) | Cross-community credit: treaty accounts and the prepare/commit protocol | Accepted |
| [0032](https://github.com/railroad-network/station/blob/main/docs/adr/0032-recognition-portable-standing-cross-community-marketplace.md) | Recognition: portable standing across communities and the cross-community marketplace | Accepted |
| [0033](https://github.com/railroad-network/station/blob/main/docs/adr/0033-oracle-tiers-3-and-4.md) | Oracle Tiers 3 and 4: artifact evidence, witnesses, and cross-community validation | Accepted |
| [0034](https://github.com/railroad-network/station/blob/main/docs/adr/0034-community-tribunal-and-federation-arbitration.md) | The community tribunal and federation arbitration | Accepted |
| [0035](https://github.com/railroad-network/station/blob/main/docs/adr/0035-writer-succession-and-lineage-pinning.md) | Writer succession and lineage-aware signer pinning | Accepted |
| [0036](https://github.com/railroad-network/station/blob/main/docs/adr/0036-predictive-matching-v0.md) | Predictive matching, version 0 | Accepted |
| [0037](https://github.com/railroad-network/station/blob/main/docs/adr/0037-localization-codes-on-the-wire-readers-translate.md) | Localization: the wire carries codes, readers translate | Accepted |
| [0038](https://github.com/railroad-network/station/blob/main/docs/adr/0038-enrollment-and-standing-accrual.md) | Enrollment: who may go into debt and whose activity earns standing | Accepted |
| [0039](https://github.com/railroad-network/station/blob/main/docs/adr/0039-cosign-threshold-clamps-at-every-electorate-size.md) | The co-sign threshold clamps to the electorate at every size | Accepted |
| [0040](https://github.com/railroad-network/station/blob/main/docs/adr/0040-certificate-backed-spends-cannot-be-voided-by-their-signer.md) | A certificate-backed spend cannot be voided by its signer | Accepted |
| [0041](https://github.com/railroad-network/station/blob/main/docs/adr/0041-a-certificate-backed-spend-takes-no-number.md) | A certificate-backed spend takes no number in its sender's sequence | Accepted |
| [0042](https://github.com/railroad-network/station/blob/main/docs/adr/0042-a-receiver-delivers-the-certificate-backed-spend-it-confirms.md) | A receiver delivers the certificate-backed spend it confirms | Accepted |
| [0043](https://github.com/railroad-network/station/blob/main/docs/adr/0043-a-jury-nobody-chooses-and-that-can-finish.md) | A jury nobody can choose, and that can finish | Accepted |
| [0044](https://github.com/railroad-network/station/blob/main/docs/adr/0044-a-case-is-seen-by-the-people-in-it.md) | A case is seen by the people in it | Accepted |
| [0045](https://github.com/railroad-network/station/blob/main/docs/adr/0045-an-appeal-needs-votes-against-the-jury.md) | An appeal needs real votes against the jury, and gets its full time | Accepted |
| [0046](https://github.com/railroad-network/station/blob/main/docs/adr/0046-only-a-false-confirmation-costs-standing.md) | Only a false confirmation costs standing | Accepted |
| [0047](https://github.com/railroad-network/station/blob/main/docs/adr/0047-a-delivery-and-its-answer-open-only-to-their-reader.md) | A delivery and its answer open only to their reader | Accepted |
| [0048](https://github.com/railroad-network/station/blob/main/docs/adr/0048-a-member-can-ask-which-cases-need-them.md) | A member can ask which cases need them | Accepted |
| [0049](https://github.com/railroad-network/station/blob/main/docs/adr/0049-a-lost-key-is-retired-not-revoked.md) | A lost key is retired, not revoked | Accepted |
| [0050](https://github.com/railroad-network/station/blob/main/docs/adr/0050-a-vouch-given-early-counts-once-its-giver-is-established.md) | A vouch given early starts to count once its giver is established | Accepted |
| [0051](https://github.com/railroad-network/station/blob/main/docs/adr/0051-vouching-for-a-fake-costs-standing.md) | Vouching for a fake costs standing | Accepted |
| [0052](https://github.com/railroad-network/station/blob/main/docs/adr/0052-an-outbox-position-is-not-a-promise.md) | An outbox position is not a promise | Accepted |
| [0053](https://github.com/railroad-network/station/blob/main/docs/adr/0053-a-receipt-is-read-as-the-station-signed-it.md) | A receipt is read as the station signed it, and a refusal says why | Accepted |
| [0054](https://github.com/railroad-network/station/blob/main/docs/adr/0054-a-members-daily-write-allowance.md) | A member's daily write allowance | Accepted |
| [0055](https://github.com/railroad-network/station/blob/main/docs/adr/0055-a-restored-station-waits-before-it-settles.md) | A restored station waits before it settles | Accepted |
| [0056](https://github.com/railroad-network/station/blob/main/docs/adr/0056-a-member-starts-a-proposal-or-an-emergency-from-their-own-device.md) | A member starts a proposal or an emergency from their own device | Accepted |
| [0057](https://github.com/railroad-network/station/blob/main/docs/adr/0057-a-receiver-can-say-no-to-a-payment.md) | A receiver can say no to a payment, and a payer cannot take one back | Accepted |

> **Generated page.** Built from `docs/adr/` in the `station` repo by
> `scripts/gen-reference.sh`.
