# Start a community

A community exists once its **Charter** is ratified: the founding document
that names the community, states its principles and guaranteed rights, and
lists its founders. Until then, phones can pair and look around, but
governance and disputes have nothing to stand on.

This page is the organizer's half. The operator's half, standing up the
station and pairing phones, is [Run a station](../operators/run-a-station.md).

> **No version of the app is published yet.** Until one is, only the
> [command-line wallet](../members/using-a-computer.md) works, and it cannot
> sign a Charter. So the founding ceremony below cannot be held yet.

## Choose your founders

Founders matter beyond ceremony. Standing is earned through vouches and trade,
which takes time. To avoid a dead zone where nobody can vote or sit on a jury,
a young community runs in **bootstrap grace**: while fewer than three members
are established, the electorate is the founders plus whoever is established.
Your founders *are* the functioning government of the early community.

Grace is not only for the start. It comes back whenever fewer than three members
are established, and the founders you choose now govern again then. See
[Bootstrap grace](how-decisions-get-made.md#bootstrap-grace).

**Choose five.** Give each one their own phone with the app. Only the app can
sign the Charter for a member, and only the app can start or co-sign a proposal:
the [command-line wallet](../members/using-a-computer.md) does none of these.

**A founder's key that nobody can rebuild keeps its seat.** A phone can be lost
and the key still [recovered](../members/keep-your-keys-safe.md). If it cannot,
the seat is never filled again, and it still counts when the software works out
how many co-signers a proposal needs and who can judge a dispute, whether or not
you retire the key. With one founder's key gone:

| Founders named in the Charter | Can a proposal reach a vote? | Judges left when one founder is a party to a disputed payment | When two founders are the parties |
| --- | --- | --- | --- |
| Three | No | One, so the payment stands | None, so the payment stands |
| Four | No | Two, who must agree | One, so the payment stands |
| Five | Yes. A second lost key stops it. | Three | Two, who must agree |

A dispute needs two judges who rule the same way. Where only one is left, no
community vote can be asked for either. A founder judges in the app like any
member: a case waits for them on the Home screen. Nobody outside the case hears
of it, so ask founders to open the app every few days.

The table is for a young community, where only the founders can vote yet. A
proposal needs three co-signers, or two where only three can vote, and its
author cannot be one of them. A station you [name as a
founder](#name-the-station-or-not) is one more name in this table: five people
and the station still work with two keys lost, if the operator co-signs at the
station.

**Choose founders who will be paid most weeks, not only pay.** A founder's
vouch counts only once their own standing reaches 2.0. Until a founder gets
there, no other member can become established. Being paid is what lets a member
confirm payments, which is the usual way to earn that standing. A founder who
only pays may not reach it for a long while, if ever.

Founders do not need a vouch themselves; the Charter is what trusts them. Do
not count on the station's own wallet: its vouches never count.

## Tell members what others can see

Say this to each person before they join.

- A member cannot read another member's balance or payment history.
- A disputed payment is seen only by the people in it: the two parties, the
  jurors, and the voters while a community vote is open.
- A case against a member for spending past a certificate's limit is listed for
  every member: who is accused, on what
  ground and where it stands. Only the people in it can read the proof.
- What a courier carries to the station, and the receipt back, is sealed. A
  payment voucher, a payment note, a certificate card and a recovery piece are
  not: whoever holds one can read it.
- A goods listing's stock count shows when it sells.
- Standing is visible to others: the band, and the score rounded down to a half
  point.
- **Whoever runs the station can read everything,** including how each juror
  voted. So can anyone who hosts a
  read-replica of it, and anyone who can open a backup or copy its database.
  Choose those people with care, and name them to your members.

The member page [What others can see](../members/index.md#what-others-can-see)
says more.

## Write the Charter

The Charter has three kinds of content:

- **A name** (`--community-id`), such as `Maple Street Commons`. Members see
  it, and **it can never be changed once the Charter is adopted**, not even by
  an amendment. It may be at most 64 bytes, and may not be empty or hold a line
  break or other control character, or be `rrn-phase0`, which stands for a
  community with no name. `rrn` refuses a name that breaks one of these rules,
  before anyone signs. A mistake can be corrected only [while the Charter is still
  pending](#begin-again-before-it-is-adopted).
- **Principles.** What the community is for. "Mutual aid before profit."
  "Decisions in the open."
- **Rights.** What no vote can take away from a member. "Any member may
  contest a transaction."

Keep it short. A Charter is hard to change on purpose: amendments chain to the
version they replace, need a higher bar than ordinary rules, and are frozen
entirely during an emergency. And today [no tool writes an
amendment](how-decisions-get-made.md#changing-the-charter), so found with a
Charter you can live with. Put durable values here and leave details to
statutes.

## Run the signing ceremony

There are two ways to found. Use the second.

**Solo bootstrap.** One command at the station makes the station's own wallet
the sole founder. Quick, and fine for a technical trial. But the station's wallet can never anchor anyone, so the community never leaves
[bootstrap grace](how-decisions-get-made.md#bootstrap-grace): nobody in it
becomes established, and the operator stays the only voter and juror. Do not
use it for a real community.

**The founding ceremony.** Founders keep their keys on their own phones and
sign there. The operator opens the ceremony from the station, declaring the
community's name, principles, rights, and each founder's `rrn1…` address. Each
founder then opens the app, where the Home screen lists **Sign the founding
charter** under **Needs you** (it is also under **Community → Charter &
proposals**), reads it, and taps **Sign the founding charter**. The Charter
publishes by itself once **three quarters of the declared founders** (rounded
up) have signed.

The app signs the charter exactly as the founder's screen shows it. Founders
appear by their full `rrn1…` addresses, so each founder can check every
address before signing. At the top the screen shows when the charter was
written and its hash, a fingerprint of the exact text. It is the same value as
the `hash:` line of `rrn governance charter-status`, so the operator can read it
aloud. If the station starts collecting signatures on a
different charter while a founder is reading, the app says "The charter
changed while you were reading it" and keeps the sign button off until the
founder taps **Read the new version**.

### Begin again before it is adopted

The Charter is adopted when it publishes. Until then you can drop it and begin
again, for a typo, a wrong founder address, or a founder who declines.

1. Agree the name, the principles and the rights beforehand, and check every
   founder's address with its owner, character by character.
2. Begin the ceremony. Read the Charter aloud before anyone signs. **If anyone
   finds a mistake, everyone stops signing:** it publishes once three quarters
   have signed, and then it cannot be replaced.
3. To begin again, the operator runs the whole `charter-begin` command with the
   corrected values and `--replace`:

   ```sh
   rrn governance charter-begin --replace \
     --community-id "Maple Street Commons" \
     --principle "Mutual aid before profit" \
     --right "Any member may contest a transaction" \
     --founder <rrn1-address> --founder <rrn1-address>   # and the rest
   ```

   It drops the pending Charter, says who had signed it, and begins a new one.
4. No signature carries over, except that a station named as a founder signs the
   new one at once. Tell every other founder to close the app's Charter screen,
   open it again, read the text, and sign. If the app says "The charter changed
   while you were reading it", they tap **Read the new version**. A new charter
   has a new hash and a new time, even when every word is the same, so founders
   can tell it from the one they signed before.

`rrn governance charter-status` shows who has signed. Once the Charter is
adopted, `--replace` is refused: a Charter changes only by amendment, and [no
tool writes one](how-decisions-get-made.md#changing-the-charter).

From then on `rrn status` shows the name as `community:`, and the app shows it
too. Before the Charter is adopted the app shows no community name, except on
the screen where founders sign it. Vouches and listings signed before then
carry a placeholder instead of the name.

### Name the station or not

Members [start proposals](how-decisions-get-made.md#who-can-start-a-proposal),
[measures under an emergency](emergencies.md#measures-under-an-emergency)
included, in the app, so the station does not need to be a founder for that. To
name it anyway, add its own address (`rrn whoami`) as one more `--founder`.

What it gives, while the community is in bootstrap grace:

- The station signs the Charter at once.
- With four people or more, it is one more key that can be lost before
  proposals stall. The station's key has backups and [key
  recovery](../operators/backups-and-key-recovery.md#key-recovery). With three
  people it saves no lost key, and a member's proposal then needs all three
  others as co-signers, the station included.
- The operator can start, co-sign, and vote on proposals at the station.

What it costs: whoever runs the station holds a founder's seat. The seat counts
toward the quorum whether or not they vote, and they can be called to judge a
dispute. Its vouches never count. Once three members are established it has none
of this, and it gets it back whenever grace comes back.

The exact commands are in the operator's runbook under
[Found the community](https://github.com/railroad-network/station/blob/main/docs/community-setup.md#part-3--found-the-community).

## The first weeks

- **Vouch early.** Ask founders and members to vouch for the people they know
  as soon as those people have paired. A vouch from someone without standing
  yet waits and starts by itself, so nobody has to vouch twice. A vouch given
  before pairing never counts. Tell them to vouch only for someone they know to
  be a real, separate person: a key the operator later [ends as a
  fake](how-decisions-get-made.md#ending-a-key-as-a-fake) costs everyone who
  vouched for it. Vouches plus trade are what lift people to
  established, which is what ends bootstrap grace. From then on the established
  members are the voters, and any of them can start a proposal.
- **Expect nobody to be established for at least seven weeks.** Then several
  can become established at once, when a member who vouched for them reaches
  2.0. The station's list of who is established shows them only from then.
- **Trade something real early.** A community with an empty ledger has no
  standing anywhere. Even play-stake trades build the history that governance
  depends on.
- **Set up social recovery**, both for members and for the station. The
  operator arms the station's recovery with a few trusted members as holders.
  Founders are natural candidates.
- **Read the phase warnings.** This is pilot software with no independent
  audit. Say so in your first meeting.
