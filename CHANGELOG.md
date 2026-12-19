# DC Dialer changelog

Each version is one bookmark build. The panel header shows the version you're running.

## v33 (Dec 19, 2026)
- New: 💲 Send the proposal to their tablet (inside the 🧾 Guest sheet box).
  - Reads the proposal or desking screen open in DriveCentric: price, fees, tax, trade, payoff, rebates, amount financed, out the door, rate, and the payment options (a down × term grid or single payments).
  - Shows it as plain lines you can fix before sending. Options look like: `$2,000 down · 72 mo · $412.33/mo`.
  - **Send numbers** puts it on that guest's sheet (matched by name). If they're not on the lot yet, it attaches when their visit starts.
  - **Keep their tablet updated**: while the proposal is open, any change in DriveCentric goes over within about 5 seconds as a new version (v2, v3…). A new version clears their old pick.
  - On the tablet: a *Numbers from DriveCentric* card with **Show them the numbers**. The guest sees a quiet reveal (their car, the breakdown, out the door, then the options), taps one, then **This one**. The pick shows on the desk card, pings the salesperson, and goes into Copy for DriveCentric.
  - First version of the reader: it was built without a real DriveCentric proposal screen to look at, so check the lines the first few times.

## v32 (Dec 19, 2026)
- New: 🧾 Guest sheet button in the panel header. Connects DriveCentric to the Floor Tool Kit guest sheet so nobody retypes a customer when they show up. DriveCentric stays the record.
  - Reads the open customer card: first and last name, how they came in (Internet lead, Phone up, or Be-back when the card shows a past visit, plus how they first came in), the car, stock #, trade, and one line on why they're coming (what they want + the last thing they said). Phone numbers and emails never go over.
  - **They're here**: opens the guest sheet in another tab with the New guest form already filled in. Tap Start the visit there.
  - **Expected at that time**: puts them on the guest sheet's Expected list (and the desk's "Expected today" line). When they walk in, tap their 🕒 chip, then They're here.
  - Setting an appointment in the dialer (Appt set) opens the 🧾 box by itself with a time an hour out, ready to adjust.
  - **Copy**: copies the same info as one block. On the guest sheet (or a tablet), tap 📋 Paste from DriveCentric, or paste it into the Quick fill box.
  - **Log guest sheet visit to Note**: on the guest sheet tap Copy for DriveCentric, then this puts the whole visit in the customer's Note box (it checks the name matches first). Saves by itself only if "save it automatically" is on.
  - If the guest sheet tab doesn't answer (still loading or asking for a password), the info is already copied, so Paste works as a fallback.
- Settings → 🧾 Guest sheet: the guest sheet link and your name on the floor.
- Needs the Floor Tool Kit update from the same day (expected guests + Paste from DriveCentric).

## v31 (Dec 19, 2026)
- New: 🚗 Car intelligence (Plan tab).
  - Reads the Inventory page (about 980 listed vehicles; takes 2–3 minutes, the page is slow while it loads) and saves price, miles, colors, trim, drivetrain for each stock number. Vehicles marked sold or pending are skipped.
  - Tracks each stock number over time: new arrivals (first seen after your first read) and price drops.
  - Builds a "wants" profile for every customer the dialer reads: models they mention (from texts and call summaries), trim (SS, Platinum, Elite…), colors, budget ("9k otd", "under 25"), max miles, and dislikes ("not crazy about a convertible").
  - Matches wants to what's in stock. Facts show "In stock that fits", and when their car sold or wasn't right, the draft offers the best match: "I just found a 2017 Chevrolet Camaro 2dr Cpe in garnet red, 85K miles, $14,240…"
  - Flags when a customer's car is no longer in inventory (likely sold).
  - Car intelligence board: new arrivals and price drops that fit someone waiting, with stock numbers.
- Checked live on Dec 19: no Camaro SS in stock for Veronica, no Frontier/Pathfinder near $9K for K Wood (cheapest is $32K), a Camaro coupe for Edward (convertibles excluded), Prologues near $25K for Jenni.

## v30 (Dec 19, 2026)
- Pausing a customer now uses DriveCentric's own Snooze (found on the customer card: Snooze → note + date → Snooze Deal), with a note saying why and when to check back. If Snooze doesn't take the date, it falls back to moving the task date like before.
- Snooze shows up on Engaged/Visit/Proposal deals; Leads don't have it, so those still get the task date moved.
- Pause still only happens when you tick the pause box in Review.

## v29 (Dec 18, 2026)
- New: 📘 Playbook (Plan tab). Your own library of objections and replies, kept inside the dialer.
  - 11 situations to start: payment too high, wants a lower price, comparing another dealer, needs to think, not ready yet, no co-signer, credit worries, too many miles, too far away, trade value too low, car sold / not right.
  - Each has a goal, what to avoid, 2 reply versions, and 3 "if no reply" follow-ups sent in order.
  - Drafts show the matching situation with "Use A / Use B" buttons and each version's reply rate.
  - Edit a situation and save it: from then on the dialer uses your wording automatically.
  - It logs every playbook reply you send, checks 2 days later whether they answered, rotates versions until each has 5 sends, then favors the winner.
  - If they don't answer, the next follow-up step goes out instead of a generic check-in.
- Rework a template: paste any DriveCentric template, and it strips the signature and filler, swaps in {first} and {car}, keeps it to one question, and saves it as a new version or a new situation.
- Copy backup button saves your playbook to the clipboard.

## v28 (Dec 18, 2026)
- New: reply-rate intelligence from your own history. Read 54 deals and 258 texts across Engaged → Delivered and measured which texts got a reply within 48 hours.
- The draft checker now shows how texts like this one have done ("Cold numbers/price texts got a reply 89% of the time") and flags the weak ones: generic check-ins to cold leads (11%), "when is a good time to call?" (0 of 4), "any questions?" (1 of 4).
- Settings → What works: the current reply rates by message type for cold and warm leads, plus a "Re-learn from my pipeline" button to refresh the numbers from your latest deals.

## v27 (Dec 18, 2026)
- Retired the saved one-off replies from Dec 16 (Fadia, Dennis, Veronica, Mallory, Edward, Jamyia, Jeff, Jedediah, Arianne). They were overriding the fresh read whenever the customer's last text still contained the same word, so some drafts were days out of date. One even had a blank link ("___").
- Built-in templates tightened: missed-call and voicemail texts ask one question instead of two; Appointment set reminds them to bring license and insurance; Follow-up ends with a question.

## v26 (Dec 18, 2026)
- New: the dialer reads each customer's history to see what's already been sent and what they've sent back, then picks the next thing to send for their stage.
  - Tracks: availability check, buying timeline, in-store vs virtual, walkaround video (sent vs only offered), photos, Carfax, trade info request, numbers/proposal, credit app, upload link, what to bring, appointment.
  - Tracks what they sent: trade VIN or photos, co-signer, down amount, documents.
  - Stage playbooks: Lead (timeline → video → numbers → appointment), Engaged (video → Carfax → trade → numbers → credit app → appointment), Visit (numbers → trade → credit → appointment), Proposal (numbers → credit app → what to bring → appointment).
  - Open asks: if they still owe you something (trade info, credit app), the next text makes it easier to answer instead of moving on or repeating the same ask.
  - Generic follow-ups ("just checking in") are replaced with the next real step. Answers to what they said always come first.
- Profile mode shows the trail: ✓ what's been sent → what's next. The email picks a different next item than the text, so they never get the same offer twice.

## v25 (Dec 17, 2026)
- New: Profile mode (Plan tab → "👤 Profile mode"). Goes customer by customer, hot deals first, then the longest since last touch.
- Each profile shows stage, vehicle, last touch, what's on file (mobile, email, phone), the next move and their last message.
- Two-touch plan picked automatically: Text + Email, Call + Text, Email + Call, Call + Email (STOP), or just a reply when they texted. Tap Text / Email / Call to change it; the change is remembered for that customer.
- Text and email are different: the text answers them in one short ask, the email adds something useful (breakdown, Carfax + walkaround video, photos).
- One button does the plan. With a call: it starts the call, you tap Answered / No answer / Left VM. A missed call sends the "just tried you by phone" text automatically; an answered call saves your note.
- Progress shows how many customers have 2+ touches today. Customers to take out get a Mark Dead button.
- Settings → Touch rules: pick the default combo for each situation.

## v24 (Dec 17, 2026)
- Fix: approved replies not going out. After filling the reply, the dialer now nudges DriveCentric so it registers the text, waits up to 4 seconds for Send to turn on, clicks it like a real mouse click, then confirms the box emptied.
- If it still can't send, the row says exactly why ("Send button stayed off" or "text is still in the box, press Send yourself"), so nothing fails silently.
- Send buttons labelled "Send Text" or "Send Email" on the customer card are recognized.
- Tapping Send with nothing eligible now explains why: no rows ticked, or rows set to "To manager", which never go to the customer.

## v23 (Dec 17, 2026)
- Sell-my-car leads (CarGurus Sell My Car, KBB/Edmunds instant offers, Accu-Trade) get a "bring it by to lock in your offer" text with the offer amount, not a buyer follow-up.
- Customers who bought elsewhere (goodbye/congrats already sent) come off the plan.
- Price objections naming another dealer (EchoPark, CarMax, Carvana…) ask for that dealer's out-the-door price and whether year, trim and miles match, plus a manager note. Also catches an unkept "my manager will get back to you."
- Version number shown in the panel, with a one-time "updated" notice.

## v22 (Dec 16, 2026)
- Tested live in DriveCentric (test mode). Offers with a deadline go to the manager, not a pause. New terms ("$2,000 and no co-signer") go to the manager with no promise.
- Won't repeat your last text. Service threads get no sales text.
- Rewrite fixes: More direct respects remote/paused/searching buyers; Shorter keeps whole sentences.
- Draft checker flags approval promises and offers the store may not have (for Genius drafts).
- Call-to-text task switch waits for DriveCentric's dialog. Replies step reads every conversation in full automatically.
- Text after a missed call for anyone with a mobile, using where the deal stands.

## v21 and earlier (Dec 2026)
- Review portal, needs tracking, auto-detect, deep read, rewrite bar, car Q&A from vehicle specs, objections, learning (My replies / Teach).
- Daily morning/afternoon runs, Last Attempt tracking, call-to-text, pause/switch, manager-help notes, Claude brief.
