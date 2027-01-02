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
sign the Charter for a member, and only the app can co-sign a proposal: the
[command-line wallet](../members/using-a-computer.md) does neither.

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
author cannot be one of them. Someone also has to be able to start it. If you
[name the station as a founder](#name-the-station-or-not) for that, it is one
more name in this table: five people and the station still work with two keys
lost.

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

- **A community id.** A short, stable name like `maple-street-commons`.
- **Principles.** What the community is for. "Mutual aid before profit."
  "Decisions in the open."
- **Rights.** What no vote can take away from a member. "Any member may
  contest a transaction."

Keep it short. A Charter is hard to change on purpose: amendments chain to the
version they replace, need a higher bar than ordinary rules, and are frozen
entirely during an emergency. And today [no tool can propose
one](how-decisions-get-made.md#who-can-start-a-proposal-today), so found with a
Charter you can live with. Put durable values here and leave details to
statutes.

## Run the signing ceremony

There are two ways to found. Use the second.

**Solo bootstrap.** One command at the station makes the station's own wallet
the sole founder. Quick, and fine for a technical trial. It is also the only
setup in which an [emergency](emergencies.md#what-works-today) can take force.
But the station's wallet can never anchor anyone, so the community never leaves
[bootstrap grace](how-decisions-get-made.md#bootstrap-grace): nobody in it
becomes established, and the operator stays the only voter and juror. Do not
use it for a real community.

**The founding ceremony.** Founders keep their keys on their own phones and
sign there. The operator opens the ceremony from the station, declaring the
community id, principles, rights, and each founder's `rrn1…` address. Each
founder then opens the app, Community → Governance, sees "Sign the founding
charter", reads it, and taps **Sign the founding charter**. The Charter
publishes by itself once **three quarters of the declared founders** (rounded
up) have signed.

The app signs the charter exactly as the founder's screen shows it. Founders
appear by their full `rrn1…` addresses, so each founder can check every
address before signing. If the station starts collecting signatures on a
different charter while a founder is reading, the app says "The charter
changed while you were reading it" and keeps the sign button off until the
founder taps **Read the new version**.

### A founding cannot be started twice

Once `charter-begin` has run, the station refuses a second one, even if nobody
has signed. A typo or a wrong founder address stays, and if too few founders
sign, this founding cannot finish. So:

1. Agree the id, the principles and the rights beforehand, and check every
   founder's address with its owner, character by character.
2. Pair the founders' phones.
3. **Just before `charter-begin`, take a backup** at the station:

   ```sh
   station backup --out before-charter.rrnbak
   ```

4. Begin the ceremony. Read the Charter aloud before anyone signs. It must say
   exactly what was agreed. **If anyone finds a mistake, everyone stops
   signing.** One founder refusing is not enough: the Charter publishes once
   three quarters have signed.
5. If something is wrong, have the operator stop the station, put the backup
   back, start the station and begin again. On Linux, stop it with `sudo
   systemctl stop rrn-station`, and after the restore start it with `sudo
   systemctl start rrn-station` instead of `station run`:

   ```sh
   station restore before-charter.rrnbak --force
   station run
   ```

   Everything recorded after the backup is gone, so do this before the
   community starts trading.

### Name the station or not

Today only the station can [start a
proposal](how-decisions-get-made.md#who-can-start-a-proposal-today), and only if
the Charter names it as a founder. To allow that, add the station's own address
(`rrn whoami`) as one more `--founder` when you begin the ceremony.

Know what you give away. While the community is in bootstrap grace the station,
which is to say whoever runs it, holds a founder's seat: it writes the
proposals, it counts toward the quorum, it votes, and it can be called to judge
a dispute. Once three members are established it has none of this, and then
nobody can start a proposal.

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
  established, which is what ends bootstrap grace. The end of grace also ends
  the station's ability to [start a
  proposal](how-decisions-get-made.md#who-can-start-a-proposal-today).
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
