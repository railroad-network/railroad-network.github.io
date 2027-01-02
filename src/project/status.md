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
- A receiver can say no to a payment, and a member can take back their own
  request for money, from the command-line wallet.
- Vouching, computed standing, established members, bootstrap grace.
- A marketplace: listings, needs, inquiries, recurring contracts.
- Charter founding ceremony, which can be begun again until the Charter is
  adopted. Members who can vote [start a
  rule](../organizers/how-decisions-get-made.md#who-can-start-a-proposal) in the
  app, co-sign, and vote.
- Members who can vote ask for, sign and end an
  [emergency](../organizers/emergencies.md) in the app, and propose a [measure
  under it](../organizers/emergencies.md#measures-under-an-emergency).
- Jury disputes by sortition, escalation, appeal, equivocation cases. A
  dispute is shown only to the people in it. Members rule, appeal and vote from
  the app or the command-line wallet.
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
- On Linux, a [nightly
  backup](../operators/backups-and-key-recovery.md#the-nightly-backup-on-linux)
  with a second place you name, and `rrn status` says how old it is. A restored
  station holds members out until the operator has checked who can act. Until
  then nothing settles, and then every waiting payment has its whole time again.
- `rrn status` warns the operator of a pending restore review, a clock behind
  the newest record, a nearly full disk, a failed write, an overdue backup, short
  or crossed settlement windows, and on a replica of a writer that is a newer
  build.
- Encrypted station backups, station key recovery held by members, member key
  recovery from a recovery circle on a new phone or laptop, and an optional
  encrypted at-rest profile unlocked by a member quorum.
- A self-custody command-line wallet for members without a phone.
- Two ways for an operator to end an enrollment: retire a lost or departed
  member's key, which costs nobody else their vote, or revoke a fake, which
  costs standing to whoever vouched for it. Either takes that member's listings
  off the market and lets the other side of their recurring contracts leave at
  once with no fee. The key can still be paid. The operator can pair a retired
  key [for its money only](../operators/pair-phones-and-wallets.md#commons-left-on-a-retired-key),
  so its owner can pay out what it holds.
- A daily limit on what one member can make the station store, with records
  that have a deadline still taken.
- A 72-hour outage simulation that runs in seconds and checks conservation,
  the debt floor, forks, and reproducibility.

## What does not work yet

- **No version of the app is published.** Until one is, there is no app to
  install, and only the command-line wallet works. What these guides say about
  the app describes it as it is built from its source code.
- **Not every screen of the app has been tried on a real phone.**
- **No tool changes a Charter.** [No tool writes an
  amendment](../organizers/how-decisions-get-made.md#changing-the-charter). The
  command-line wallet cannot start a proposal of any kind.
- **Nothing checks that a measure under an emergency is about the emergency.**
  Voters have to read each one. See
  [Measures under an
  emergency](../organizers/emergencies.md#measures-under-an-emergency).
- **A payment cannot be taken back** by the member who made it. The receiver
  can say no to it [with the command-line wallet
  only](../members/pay-and-get-paid.md#saying-no). The app cannot say no yet:
  **Reject** sends nothing, and the payment stays pending.
- **The phone app cannot sign while the station is out of reach.** Sending,
  confirming, voting, and contesting from the app need the station reachable;
  the app says so and you retry later. The offline outbox, headroom
  certificates, and paper export described on
  [When the network is down](../members/when-the-network-is-down.md) exist in
  the app's Rust core and ship today in the
  [command-line wallet](../members/using-a-computer.md); the phone screens are
  not written. The app also cannot make a payment voucher or confirm from one,
  and cannot read a payment note.
- **The app leaves some things out.** It sends no notification of a new
  proposal to vote on or an emergency: a member sees them on opening the app. It
  cannot post a marketplace need, offer a
  regular service, set a listing's expiry, or attach a fingerprint of evidence
  to a dispute.
- **The app does not check everything it signs.** Asking for a new jury on a
  case whose proof you are not shown, and marketplace steps, sign what the
  station describes. Confirming, disputing, answering, appealing, ruling,
  ballots, votes, and co-signs are checked. See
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

Before a pilot, somebody should go through the app on real phones. The [first
test on real
phones](https://github.com/railroad-network/mobile/blob/main/docs/first-phone-test.md)
lists the steps. **Nobody has done it yet.**
