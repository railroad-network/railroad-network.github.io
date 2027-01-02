# Troubleshooting

Symptom first, then the likely cause, then the fix. Grouped by where the
problem shows up. The three commands that answer most questions from the
station's console:

```sh
rrn whoami      # the station is up and this is its address
rrn status      # connectivity: role, peers, the phone listener, pending queues, the sidecar
rrn history     # the log; the last entries tell you what actually landed
```

`rrn status` reports the station's **role** (writer or replica), the address
the phone port listens on (`0.0.0.0` means every interface), how many delivery
receipts are waiting for a courier, and
the radio sidecar's state: `disabled`, `running` with its version, `degraded`
with a reason, or `restarting`. When a radio adapter is configured, it also
shows a `radio adapter` line.

## Pairing and discovery

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The phone's Join screen finds no station | Phone on a guest or other Wi-Fi. | Same real network as the station. Guest networks isolate clients. |
| | The network blocks mDNS, or `advertise = false`. | On the phone, *Add by address* with the station's IP and port 7500. |
| | The station is down. | `rrn whoami` on the station machine. Start it. |
| *Add by address* fails too | Firewall on the station machine. | Allow inbound TCP 7500 from the LAN. Port 7400 stays closed. |
| | Wrong IP. | Check the router, or `ip addr` on the station. |
| | The station is not running: it stops at start when it cannot open the phone port. | Read the start-up error. See [Station and daemon](#station-and-daemon). |
| Pairing codes do not match | Something else answered in the station's place. | **Do not pair.** Identify the machine that owns that IP before pairing anyone. |
| The app says the station "couldn't be verified" | Same as above: the endpoint cannot prove it holds the station key. | Refuse. |
| `station pair-mobile` lists nothing | The phone has not sent its request yet, or sent it to a different machine. | Have the member tap Join again while you watch. |
| | The request is more than 5 minutes old and expired, or the device has not finished the handshake yet. | Have the member pair again. Each attempt shows a new code. |
| A member's phone or laptop was stolen | Someone may hold the key. | `station unpair` at once, then [decide whether to retire the key](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves). |
| A member lost their phone and cannot get the key back | The old key is still enrolled. | [Unpair it and retire it](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves), then enroll the new one. |
| The phone says "pairing protocol v1 is retired; update the app" | The app was built before 28 December 2026. | Give the member a current app and install it over the old one. |
| `station pair-mobile` says "the code does not match the pending request" | A typo, the wrong address, or the code is from an older attempt. | Read the code off the device again and retype it. If it still does not match, treat it like codes that do not match: **do not pair.** |
| A wallet on a laptop refuses a pairing reply, or says a receipt is not from its station | The address the wallet names is not this station's. | Compare `rrn whoami` with `rrn wallet station`. The member changes it with `rrn wallet station rrn1…`, then pairs and syncs. No new wallet is needed. |

See [Pair phones and wallets](pair-phones-and-wallets.md).

## Sync and notifications

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No notifications while the app is closed | Battery optimisation, or *Sync while the app is closed* is off. | The three-step setup in [Keeping phones in sync](keeping-phones-in-sync.md). |
| Phone quiet for days, then a flood when opened | The vendor's app-killer is suppressing wakes. | The per-vendor table on that page. |
| Phone quiet overnight on a shelf, current when picked up | Wi-Fi sleeps and the phone falls back to mobile data. | A "keep Wi-Fi on during sleep" setting. |
| A previously fine phone goes quiet | An OS update or a "battery review" reset the exemption. | Re-walk the setup. |
| A phone gets nothing new after you restored the station | Its app is older than the fix for a restored log. | Install a current app. See [After you restore the station](keeping-phones-in-sync.md#after-you-restore-the-station). |
| A **Connecting…** pill on cold start | Normal: the app is re-establishing its subscription. | Wait a second. |
| **Offline** that persists on the right Wi-Fi | The station is unreachable from the phone. | Work the pairing table above. |
| The member force-stopped the app "to fix it" | Force-stop disables all background wakes until the app is opened. | Open the app. Tell them not to. |
| Nothing appears even in the foreground | Not a background problem at all. | Pairing and Wi-Fi, above. |

## Signing on the phone

Before a member confirms a payment, rules as a juror, casts a ballot on an
appeal or escalation, votes, or co-signs, the app fetches the record's signed
copy from the station and checks it on the phone. It signs nothing it could
not check.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The phone shows "This couldn’t be checked" and no button to confirm, rule, vote, or co-sign | The station is too old to send signed copies. Station code from before 15 October 2026 cannot. | [Update the station](run-a-station.md#update-the-station). The member reopens the screen afterwards. |
| | The phone lost the station while checking. | Reconnect, then reopen the screen. |
| | It persists on an updated station that the phone reaches. The station did not send a signed copy that matches the record it listed. | Report it privately under the [security policy](../project/security.md#reporting-a-vulnerability). |

## Payments and refusals

The app says what went wrong in its own words. Where it shows a **Details**
link, ask the member for the code and text under it.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The app says a payment may have gone through | The station's reply never arrived. | Press **Check again**, which cannot send it twice while the app stays open. If the app was closed since, check History first. |
| `rrn wallet` says `not signed … so this could pay them twice` | An earlier payment to that person was refused and may still go through. | Follow the message. Usually `rrn wallet submit`, then `rrn wallet sync`. There is no override. See [When a payment is refused](../members/using-a-computer.md#when-a-payment-is-refused). |
| A seller's wallet says they have not been paid | The station refused the buyer's certificate payment for good. | Ask for the voucher. Check the station's clock and what it answered for that payment. |
| A member is told they have sent as much as the station takes (`station.write_allowance_exhausted`), or a receipt says `write-limit` | They reached their daily limit. Often a phone or laptop that sends the same thing over and over. | [When a member's writes run out](run-a-station.md#when-a-members-writes-run-out). A member on a laptop later runs `rrn wallet submit` or exports again, and does not run `pay` again. |
| A carried dispute is refused `not-confirmed`, or an answer `not-disputed` | The station has no payment to dispute, or no open dispute to answer. | If the confirmation or the dispute is still on its way, carry this one again after it. Otherwise they run `rrn wallet abandon`. |
| A carried record is refused `dispute-closed`, `voting-closed` or `cosign-closed` | Its time has passed. | They run `rrn wallet abandon`. If the time should not have passed, check the station's clock. |
| A carried record is refused `already-answered`, `already-voted`, `already-cosigned` or `tx-confirmed` | The station already has their answer, vote, co-signature or confirmation. | Nothing more to send. |
| A carried vote or co-signature is refused `not-a-voter` or `not-a-cosigner` | They were not eligible when the voters were decided. | Nothing more to send. |
| A carried dispute or answer is refused `text-too-long` | It is over 2,048 bytes. | Send a shorter one. |
| `rrn wallet` says `malformed delivery receipt` since the station was updated | The `rrn` is older than the station and cannot read the newer reasons. | Rebuild `rrn`, then apply the receipt again, or run `rrn wallet submit` or `sync` again. |
| Refused `not-enrolled` | The signer is not enrolled, so they can spend only what they hold. | Pair them, or run `station enroll <address>` after the same in-person check. |
| A record is refused as too long | A field or the whole record is over its size limit. | Shorten it. The limits are in [Configuration](../reference/configuration.md#fixed-size-limits). |
| A payment is refused with a debt-floor message | It would take the payer below the floor, counting what they have already signed. | Wait for something to settle, or the payer sells something. The floor is a community setting, not a personal one. |
| A payment of 50 Commons or more is refused | Tier 3 is not served. Refused, never shrunk. | Split it into smaller payments over time. |
| A confirmed payment sits as pending for a day or two | The settlement window. Normal. | Nothing. Tier 1 settles after 24 hours, Tier 2 after 48. |
| A payment never settles | Someone contested it. | `rrn dispute list`. Every path resolves or lapses on its own, within 21 days. |
| A vouch has not made anyone established | Their own standing is not 2.0 yet, the vouch is waiting for its giver, or it was given before both had joined. | `station enroll --list` shows who is established. `rrn wallet vouch` says whether a vouch counts only as it is given. See [Vouch early](../members/vouching-and-standing.md#vouch-early). |
| A buyer cannot set up a contract for a regular service | The seller's yes is more than seven days old, or was taken back. | The buyer asks again. |
| `rrn wallet sync` says `Another copy of your key has signed` | A second copy, a restored wallet or a payment from the member's phone. If none of those was them, someone else has the key. | The member follows [Use one copy of your wallet](../members/using-a-computer.md#use-one-copy-of-your-wallet). If it was not them, [end the key](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves). |
| `rrn wallet` stops with `UNIQUE constraint failed` | An older `rrn`, with a copy that fell behind twice. | Update `rrn`, then `rrn wallet sync`. |
| A carried payment is refused `nonce-gap` | An earlier payment from that member has not arrived, or another copy of their wallet used this payment number. | Wait for the earlier one, or have the member re-send it, then re-ingest. If another copy used the number, the member runs `rrn wallet sync`, which says when the payment can no longer be admitted. They check with the seller before paying again. |
| Refused `bad-signature` | The record does not match its own signature. A scan error shows as a damaged sheet instead. | Have the member update `rrn` and export again. If it repeats, report it. |
| Refused `outbox-fork` for a member's record | The station has not been updated. | [Update the station](run-a-station.md#update-the-station). A case it already opened stays until a jury overturns it. |
| `pair-mobile` or `station enroll` says the key was retired or revoked, and asks | You, or an earlier operator, ended that key. | Say no unless you know why it ended and that nobody else holds it. |
| A member's standing dropped and no dispute went against them | You ended as a fake a key they had vouched for. | Expected. If you were wrong about the key, enroll it again. |
| `rrn wallet pair` says the station identifies as a different address | The wallet is pinned to an address that is wrong or old. | Read the right address to them in person. They run `rrn wallet station rrn1…`, then pair and sync. See [If the station address is wrong or changes](../members/using-a-computer.md#if-the-station-address-is-wrong-or-changes). |
| A wallet says `could not reach the station at …` | The station is down or unreachable, or its IP address or port changed. | Check that the station runs and the member is on its network. If the address moved, they run `rrn wallet pair --url <host:port>`, you confirm the code, and they run `rrn wallet sync`. |
| Refused `cert-overspent` | The same certificate was spent past its cap. | Recorded as equivocation. Costs the payer their whole standing and opens a jury case. |
| Refused `read-replica` | This station is a replica, not the writer. | Carry the record to the writer. A replica admits nothing. |
| Refused `tier-unsupported` | A carried record asked for a tier the station does not serve. | Same as the 50-Common case. |

Every refusal names its reason, and every admitted record earns a signed
receipt. See [The courier desk](courier-desk.md) for the full table.

## Station and daemon

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `station run` rejects the passphrase | It wants the *wallet* passphrase from `station init`, not the machine login. | Lost it? [Key recovery](backups-and-key-recovery.md), today. |
| The daemon refuses to start with peers configured | A writer never pulls, so a writer with a non-empty `[peers]` list refuses to run. | Remove the peers, or set `role = "replica"` if this really is a read-only copy. |
| `station run` stops with `bind mobile listener` or `bind peer listener` | Another program holds that port, or the LAN address in `listen` is not on the machine yet. | Free the port or change it in `config.toml`. |
| `another station process is using …; stop it first` | A station is already running on this data directory. | Stop it first. Never delete `station.lock`. |
| The station cannot open its files after a `sudo` command | The command left files owned by root. | `sudo chown -R <user> <data-dir>`. |
| `rrn` says it cannot connect | The daemon is not running, or `--socket` points elsewhere. | Start the daemon; check the data directory. |
| A replica never catches up; the writer logs "refusing a peer-port read from an address that is not a configured replica" (the replica logs "the peer refused this station as a replica") | The writer does not list the replica's IP address. | Add it to the writer's `[network] replicas` and restart the writer. Through an SSH tunnel, tunnel to `127.0.0.1:7400` on the writer so the replica arrives from loopback. |
| A replica shows the writer unreachable right after an upgrade | The writer and the replica run different versions; the copy protocol changed. | Upgrade both to the same version. |
| Balances read zero on a replica | Expected: a replica cannot re-derive station-signed records under its own key. It holds the writer's records for audit and does not compute balances. | Read balances on the writer. |
| Shutdown hangs when a peer is configured by hostname | Name resolution on a dead resolver cannot be cancelled. | Configure peers by IP. |
| Sweeps seem late (settlement, contract charges, enactments) | The background timers run on coarse intervals: thirty seconds for settlement, minutes to an hour for the rest. | Normal. See the timers in the [configuration reference](../reference/configuration.md). |
| Nothing settles, no window runs | The station is the one writer. While it is down, nothing moves. | Bring it back. Members' signed records are preserved in their outboxes. |
| A member's app crashed | Every error is recorded on the phone and survives restarts. | Ask for Settings → Advanced → **Diagnostics**, which has a copy button. The crash screen offers the same. |

## Offline carriers

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| A sheet will not reassemble | A chunk is missing, or two payloads' sheets are mixed. | `rrn paper show --in scanned.txt` names the missing indexes. Re-scan the whole set. |
| `ingest` says the station cannot open a sheet | It was sealed to another station, usually because the wallet names the wrong address, or it was altered on the way. | Find the member by the **From:** line. They run `rrn wallet status`, compare the station address, correct it with `rrn wallet station`, and export again. |
| `ingest` says a sheet is not sealed | An older wallet made it. | The member updates `rrn` and exports again. |
| `ingest` says a sheet is damaged or incomplete | A scan error or a lost page. | Scan every page again. If that does not help, the member prints or exports again. |
| A member's wallet says the receipts are for another member | They were handed someone else's. | `rrn paper export-receipts --author <addr>` for them, and write their name on it. |
| A member's wallet says a receipt is not sealed | The station is older than the wallet. | [Update the station](run-a-station.md#update-the-station), then export the receipt again. |
| The same sheet ingested twice | Nothing wrong. | The station returns the same receipts; nothing double-counts. |
| A member never got their receipt | The receipt is waiting at the station. | `rrn paper export-receipts --author <addr>`; exporting twice is safe. |
| `rrn dtn status` shows a push `abandoned` | Retried for a week with no answer back. | The peer was unreachable that whole time. Re-push, or have the member export a sheet. |
| The sidecar reads `degraded` | Usually a version mismatch (only `1.5.x` is accepted), or `rnsd_path` does not point at `rnsd`. | Run `scripts/reticulum/install.sh` as the station's user, set the paths it prints, and restart. The station keeps running without it. |
| The `radio adapter` line reads `restarting` | The adapter exited, or the station could no longer hear it. The station restarts it. | Read the reason on the line. Check `adapter_script` and `adapter_python`. |
| The station runs but no radio interface appears | `[lora.rnode]` absent, or the generated Reticulum config predates it. | Set the section; delete the generated config so it is rewritten. See [Radio and text message](radio-and-sms.md). |
| No serial port, or permission denied | The user is not in the serial group. | `sudo usermod -aG dialout $USER`, log out and in. |
| Two radios see no path to each other | Frequency, bandwidth, or spreading factor differ. | They must match exactly on every node. |
| SMS does nothing though `[sms]` is enabled | There is no modem gateway yet. | Expected. SMS cannot be switched on today. |

## The encrypted profile

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `station run` exits right after a reboot | The volume is locked. | `station status`, then `station unlock` with a quorum of holders. |
| A systemd unit crash-loops after a reboot | Same. `Restart=always` retries before anyone can run the ceremony. | Use `Restart=on-failure` and start the unit after the ceremony. Expected behaviour. |
| A holder's fingerprint does not match the console | Someone else is running a ceremony against your holders, or the holder scanned an old request. | **Stop.** Start a fresh `station unlock` and compare again. |
| A holder's phone shows a shorter code than the console's 16 characters | The holder's app is older than version 1.1, which predates the current fingerprint. | The holder must not respond until they install version 1.1 or later; see [Encrypted at rest](encrypted-at-rest.md). |
| A holder's phone says it is not holding a piece for this | They scanned a shard for a different key, or never scanned one. | `station vmk status` shows the real holder set. Re-issue with `station vmk refresh`. |
| `encrypt-in-place` refuses to run | The station is already encrypted. | A rotation is a fresh migration; see [Encrypted at rest](encrypted-at-rest.md). |
| `station status`, `station run`, or `encrypt-in-place` refuses, naming a half-built container | An earlier migration stopped before its key shares were confirmed. The plaintext station is intact. | If `encrypt-in-place` is still waiting in another terminal, answer it there or press Ctrl-D. Otherwise run the teardown that `station status` prints, then migrate again with every holder present. |
| The station starts in the encrypted profile on macOS | It will not: the profile refuses rather than serving plaintext. | Linux only. |
| A restored station lost its listen address and timers | The archive does not include the boot directory's `config.toml`. | Keep a copy with your backups. |

## When you are stuck

1. `rrn status --format json` and `rrn history` give the station's own account.
2. The member's Diagnostics screen gives the phone's.
3. The `station` repo's runbook, *Setting up a Railroad Network community*,
   has the long form of every procedure on this site.
4. If it looks like a bug, open an issue in the `station` or `mobile` repo
   with both accounts attached. A security problem goes to the
   [security policy](../project/security.md) instead, never a public issue.
