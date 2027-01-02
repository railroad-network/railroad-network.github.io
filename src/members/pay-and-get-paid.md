# Pay and get paid

A payment in Railroad Network is a conversation between two people, witnessed
by the station, with a pause built in before it becomes final.

## The three steps

1. **Propose.** You sign a payment to someone's address for an amount. The
   software checks it would not take you below the [debt floor](what-is-a-common.md#the-debt-floor)
   and sends it to the station.
2. **Accept.** The receiver sees the proposal and accepts it, or [says
   no](#saying-no). Nothing moves yet. A yes starts the **settlement window**.
   On a laptop, the command that accepts is `confirm`.
3. **Settle.** When the window closes with no dispute, the station records the
   settlement and both balances move. The payment is now final.

Check before you send: [you cannot take a payment
back](#you-cannot-take-a-payment-back).

**Request** on the Home screen shows your address, so that the other person can
pay you. A member cannot ask for an amount. The one payment request there is
comes from a marketplace listing with a price below zero, which pays you to take
part: when you settle it, you sign a request and the provider accepts it. The
debt-floor check then runs against the provider.

## What you see before you accept

A payment that waits for your answer is on the Home screen under **Needs you**,
marked **Accept?**, or **Pay?** for a request. See [What waits for
you](index.md#what-waits-for-you).

The app does not take the station's word for what you are answering. It fetches
the proposal's signed copy from the station, checks the signature on your phone,
and shows the amount, who it is from, and what it is for from that copy. A yes
or a no signs that proposal and nothing else.

The screen offers two answers, such as **Accept 12.00** and **Say no**. It says
that the money is yours after your station's waiting time, usually a day, or two
days for a larger payment. It also says until when it waits for your answer.
After you accept, it gives the date and time from which you can count on the
money.

A payment request reads as a request: the screen says who is asking you to pay,
and the answers are **Pay** followed by the amount, and **Say no**.

If the app cannot check the proposal, it shows **This couldn’t be checked**,
with neither answer. If your station is out of reach, try again when you are
connected. If the warning says that your station did not send a signed copy,
ask your operator to update the station.

On a laptop, `rrn wallet confirm <tx-id>` says until when the payment could be
contested, before it signs. See [Using a
computer](using-a-computer.md#everyday-use).

Home and History say who each payment is with in the app's own words. If you
saved a nickname for someone, the row shows it with their short address beside
it, so a nickname never stands in for an address. A note someone wrote appears
in quotation marks on its own line. A notification about a payment carries only
the amount and the short address.

## What you see before you pay

Before you sign a payment, check who it goes to. The app shows the whole
address above the button, in groups of four. Compare it, group by group, with
the other person's address screen: they tap **Request** on their Home screen,
or **Settings → Your address**. You see the whole address when you send, when
you pay a payment request, and when you pay or set up a contract from a
marketplace inquiry. If you saved a name for them, it appears with the address,
marked **Name saved on this phone**.

While you type an amount, the app says what you can spend, and that one payment
can be at most 49.99. If you type more than you can spend, it warns you that
your station would refuse the payment. Before you send, it says that you cannot
take the payment back, and until when the other person can answer.

## What "Verified" means

Open a payment that you sent, or one that you have answered, and look under
**Signatures**. A payment that still waits for your answer has no such list:
the app shows the two answers only after it has checked the sender's
signature.

- **Verified**, on the sender's line, means that this phone checked the sender's
  signature on the payment.
- **Accepted, says your station**, on the receiver's line, is your station's
  word. The phone cannot check the receiver's answer. **Said no, says your
  station** is its word in the same way.
- **Not checked** means that the phone could not check the payment, or that the
  station lists something different from what was signed. The app then offers no
  way to dispute it from that screen.

## If the station does not answer

Sometimes the phone sends a payment, a yes, or a no, and the reply never
arrives. The app then says it may have gone through, and the button reads
**Check again**. Pressing it presents the same signed record, which the station
takes at most once. While a yes or a no is in doubt, the app does not offer you
the other one.

The app also sends the same record when you press again after an unanswered
vouch, listing, inquiry, or message with the same content. Those buttons keep
their names, and the app asks you to check before you try again.

The app remembers an unanswered try only while it stays open. If Android has
closed the app since, check before you try again, in History for a payment.

If you change the amount, the receiver, or the note while an earlier payment is
unanswered, the app first asks the station about the earlier one. If that one
arrived, the app says so and does not send the new one until you send it again.

The app explains a refusal in its own words. Where there is a **Details** link,
it shows the code to pass on to your operator. A station can also refuse a new
payment because you have sent a lot lately, whatever the payment is. See [A
daily limit on what you send](index.md#a-daily-limit-on-what-you-send).

The station also refuses what you send if your phone's clock and its own are
more than five minutes apart. The app gives both times, and says which clock is
wrong where it can tell. Check the date and time on your phone first, unless it
says that the station's clock looks wrong.

## You cannot take a payment back

Neither the app nor `rrn wallet` can cancel or withdraw a payment you have
signed and sent.

**Before the receiver accepts,** no money has moved. The receiver can [say
no](#saying-no): if you paid by mistake, ask them to. Otherwise the payment runs
out if nobody accepts it in time: **24 hours** after you signed it. Until then
it counts against your debt floor. Some payments from `rrn wallet` wait longer:
one sent with `--carrier slow` waits 14 days, `--expires-in` sets its own time,
and one backed by a [certificate](when-the-network-is-down.md) can be accepted
for up to 21 days from the day the certificate was issued, by default. A payment
that ran out shows as expired in the app, and a few minutes later as `expired`
in `rrn wallet transactions`.

**After the receiver accepts,** you can only [contest
it](contest-a-payment.md), inside the settlement window. After that, only a new
payment the other way puts it right.

## Saying no

When a payment or a request waits for you, you can say no instead of accepting
it.

**In the app,** open it and tap **Say no**. The app asks once: you will not be
paid, or for a request you pay nothing, the other person will see it, and you
cannot undo it. Tap **Say no** again, or **Go back**. A no from the phone needs
the station in reach: the app does not keep it to send later.

**On a laptop:**

```sh
rrn wallet decline <tx-id>    # shows who pays whom, and asks
rrn wallet submit             # nothing changes until your station has it
```

- Nothing is paid.
- The other person sees that you said no.
- It is final. They would have to send it again.
- If they paid against a certificate, that part of their certificate stays used.

A request for money that **you** made can be taken back before it is accepted,
with `rrn wallet take-back <tx-id>`. The app cannot take back a request. A
payment cannot be taken back by the member who made it. [Using a
computer](using-a-computer.md#say-no-to-a-payment) has the steps and the cases
to watch.

## The settlement window

| Payment size | Tier | Window |
| --- | --- | --- |
| Small | Tier 1 | 24 hours |
| Larger | Tier 2 | 48 hours |
| 50 Commons and up | Tier 3 | Not available yet: the payment is refused, not shrunk |

These are the shortest windows. Your community can [agree on longer
ones](../organizers/how-decisions-get-made.md#longer-settlement-windows); the
countdown in the app follows what your station uses.

The window is the community's chance to catch a mistake or a lie. During it,
either party can [contest the payment](contest-a-payment.md), which freezes
settlement while a jury is called. If the jury does not decide in time, the
payment stands. If nobody contests, the payment settles.

The window starts when the station receives the yes. It starts again
for a payment that was waiting when the station was [restored from a
backup](when-the-network-is-down.md#after-the-station-is-restored). If you paid
with a voucher, the seller can deliver your payment while you are offline, and your
time to contest starts then. See
[Handing over a voucher is paying](when-the-network-is-down.md#handing-over-a-voucher-is-paying).

Larger (Tier 2) payments ask more of the person accepting: they need enough
standing to stake on it. If a dispute cancels a payment, of either tier, the
person who accepted it loses some standing, unless they raised the dispute.
This is what makes accepting a trade you do not go through with a bad idea.

Payments at or above 50 Commons would need evidence the software cannot yet
weigh, so for now they are refused outright. Split a large trade into smaller
payments over time, or wait for a later phase.

## What is still waiting

A payment waits until it settles: accepted but still in its window, or signed
and not yet accepted. **The balance on your Home screen counts only settled
payments.** Under it, Home shows what is **Waiting to go out** and **Waiting to
come in**, and your balance after what is waiting to go out.

What is waiting to go out is your station's own figure. It includes what an
offline spending certificate holds, and it already counts against your debt
floor.

In the app, a payment is not queued while the station is out of reach: the app
tells you and you try again when connected. The command-line wallet keeps
a signed payment pending until it reaches the station, over Wi-Fi later or on
paper. See [When the network is down](when-the-network-is-down.md).

## Good habits

- **Being paid? Accept before you hand anything over,** and only if the person
  and the amount are right. You are paid only if you accept. With `rrn wallet`,
  run `confirm`, then `submit`, and see that it says the station took it.
- **Accept only a trade you mean to go through with.** Accepting is the moment
  you put your standing behind it.
- **Contest inside the window.** After settlement the payment is final; the
  only remedy is a new payment the other way.
- **Link marketplace payments to the listing.** Paying for an agreed inquiry
  from the marketplace records what the payment was for, which helps if it is
  ever disputed.
