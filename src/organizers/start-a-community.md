# Start a community

A community exists once its **Charter** is ratified: the founding document
that names the community, states its principles and guaranteed rights, and
lists its founders. Until then, phones can pair and look around, but
governance and disputes have nothing to stand on.

This page is the organizer's half. The operator's half, standing up the
station and pairing phones, is [Run a station](../operators/run-a-station.md).

## Choose your founders

Founders matter beyond ceremony. Standing is earned through vouches and trade,
which takes time. To avoid a dead zone where nobody can vote or sit on a jury,
a young community runs in **bootstrap grace**: while fewer than three members
are established, the electorate is the founders plus whoever is established.
Your founders *are* the functioning government of the early community.

Grace is not only for the start. It comes back whenever fewer than three members
are established, and the founders you choose now govern again then. See
[Bootstrap grace](how-decisions-get-made.md#bootstrap-grace).

Three to five trusted people is a good shape for a pilot of around twenty.
Fewer, and one absence stalls everything. More, and the ceremony drags.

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
- **Rights.** What no vote can take away from a member. "Any member may call
  a vote." "Any member may contest a transaction."

Keep it short. A Charter is hard to change on purpose: amendments chain to the
version they replace, need a higher bar than ordinary rules, and are frozen
entirely during an emergency. Put durable values here and leave details to
statutes.

## Run the signing ceremony

There are two ways to found. Use the second.

**Solo bootstrap.** One command at the station makes the station's own wallet
the sole founder. Quick, and fine for a technical trial. But it makes the
operator the whole grace-period electorate, which is not a founding story a
real community should tell.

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

Read the Charter aloud before anyone signs. It must say exactly what was
declared; a founder who finds a typo should refuse and the ceremony is
reopened.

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
  established, which is what ends bootstrap grace.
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
