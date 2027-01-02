# Status and roadmap

*Last updated 2027-01-01.*

Railroad Network is built in phases, each meant to be useful on its own.

| Phase | Scope | State |
| --- | --- | --- |
| 0 | Crypto core, signed log, identity, ledger, daemon and CLI | Done |
| 1 | Mobile app, vouching, standing, marketplace, oracle tiers 1 and 2, governance, disputes, pilot readiness | Done; the 90-day community pilot has not yet been run |
| 2 | Single-community resilience: offline-first, delay-tolerant sync, headroom certificates, paper, LoRa radio, SMS codec, emergency governance, encrypted at rest, the command-line wallet | Done on simulation evidence, closed 2026-09-13; two hardware sign-offs pending |
| 3 | Federation between communities | Not started |

> **Phase numbering.** Documents written before 2026-08-25 call federation
> "Phase 2". A decision record (ADR-0017) moved single-community resilience
> ahead of federation, so resilience became Phase 2 and federation Phase 3.
> Older decision records keep the old numbering as written.

## What works today

- One community: one writer station and the phones and laptops that pair with
  it, plus an optional read-only replica for audit.
- Payments with settlement windows and a debt floor. Tiers 1 and 2.
- Vouching, computed standing, established members, bootstrap grace.
- A marketplace: listings, needs, inquiries, recurring contracts.
- Charter founding ceremony, co-signing, voting, statutes. Starting a proposal
  is [limited](#what-does-not-work-yet).
- Jury disputes by sortition, escalation, appeal, equivocation cases. A
  dispute is shown only to the people in it. The
  [limit below](#what-does-not-work-yet) on who can rule applies.
- Every window and electorate anchored on the station's admission clock, so a
  device's clock cannot move a deadline.
- Offline signing into a durable outbox, headroom certificates, delivery by
  courier, paper, or LoRa radio, and signed receipts, **from the command-line
  wallet** (see the next section for the phone). What is carried is sealed: only
  the station opens a delivery and only its member a receipt. Vouchers, payment
  notes, certificate cards and recovery pieces are not sealed. A payer without a certificate
  can hand the receiver one payment as a payment note. A seller on that wallet can
  deliver a buyer's certificate payment from the voucher, and the wallet will
  not sign a second payment that could pay the same person twice after a
  refusal, within the limits on
  [Using a computer](../members/using-a-computer.md#when-a-payment-is-refused).
- Encrypted station backups, station key recovery held by members, member key
  recovery from a recovery circle on a new phone or laptop, and an optional
  encrypted at-rest profile unlocked by a member quorum.
- A self-custody command-line wallet for members without a phone.
- Two ways for an operator to end an enrollment: retire a lost or departed
  member's key, which costs nobody else their vote, or revoke a fake, which
  costs standing to whoever vouched for it. Either lets the other side of that
  member's recurring contracts leave at once with no fee.
- A daily limit on what one member can make the station store, with records
  that have a deadline still taken.
- A 72-hour outage simulation that runs in seconds and checks conservation,
  the debt floor, forks, and reproducibility.

## What does not work yet

- **Members cannot start a proposal, and no tool changes a Charter.** Only the
  station can start a proposal, and only in some communities. See [Who can start
  a proposal
  today](../organizers/how-decisions-get-made.md#who-can-start-a-proposal-today).
- **Emergency powers are out of reach for most communities.** Members cannot
  declare or co-sign one. See
  [Emergencies](../organizers/emergencies.md#what-works-today).
- **The phone app cannot sign while the station is out of reach.** Sending,
  confirming, voting, and contesting from the app need the station reachable;
  the app says so and you retry later. The offline outbox, headroom
  certificates, and paper export described on
  [When the network is down](../members/when-the-network-is-down.md) exist in
  the app's Rust core and ship today in the
  [command-line wallet](../members/using-a-computer.md); the phone screens are
  not written. The app also cannot make a payment voucher or confirm from one,
  and cannot read a payment note.
- **The phone app cannot judge a contested payment.** Nothing in it tells a
  member that they were called to a jury, and it opens a dispute only from your
  own payments. The same holds for a vote on an appeal. The command-line wallet
  can do both. Where the called jurors use the phone app, expect a dispute to end
  with the payment standing. Equivocation cases can be ruled on from either.
- **The next version of the app is not published.** No version of the app has
  been published yet. The next one shows the cases that need you, lets you
  answer, rule, appeal and vote, and can send one notification that a case needs
  you. It also shows when a seller's yes to a regular service runs out, lets the
  seller take it back, and says when you may leave a removed member's contract
  at once. It says whether a vouch you made counts, asks for no stake and says
  what vouching for a fake would cost. When you recover an identity from the
  first screen, it asks whether somebody else could open the old phone. It says when your phone is blocking
  the notifications you asked for. When your station takes no more from you for
  now, it says so and when you can try again. The rest of this site describes the app
  before these changes.
- **The phone app does not show some newer rules about vouching.** It does not
  say whether a vouch counts yet or what it could cost you, and it still asks
  for a stake that nothing reads. The next version changes all three.
- **Three dispute actions in the app trust the station's description.**
  Raising a dispute, responding to one, and opening an appeal or escalation
  sign over a payment the phone has not checked. Confirming, ruling, ballots,
  votes, and co-signs are checked. See
  [Security and audits](security.md#the-threat-model).
- **No federation.** Communities cannot see or trade with each other.
- **No Tier 3 or higher.** Payments of 50 Commons and up are refused.
- **No SMS gateway.** The codec, sender registry, and relay are built and
  tested against a mock; the physical modem side is not, so text message
  cannot be switched on.
- **LoRa field sign-off pending.** The radios are bench-verified over the
  air; the field-acceptance run at real range has not been recorded.
- **No app store, no iOS.** Android, sideloaded.
- **No limit on how often a member may ask.** The daily limit bounds what a
  member can store, not how busy they can keep the station. Accepted at pilot
  scale behind the pairing gate.
- **No independent audit.** See [Security and audits](security.md).
- **English only.** The app, this site, and the command-line tools ship in
  English. How they will be translated is decided (the station sends codes,
  each app renders them in its own language; nothing signed ever carries
  translated text — ADR-0037). The station now sends a reason code with a
  refusal and the app words it itself, but no translation has been built yet.

## The pilot

What remains of Phase 1 is running the real thing: a 90-day pilot with a
community of around twenty people, play stakes, one station. The guides on
this site were written for it. If you run one, the project wants to hear
about it: see [Contributing](contributing.md).
