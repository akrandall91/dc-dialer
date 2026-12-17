# DC Dialer changelog

Each version is one bookmark build. The panel header shows the version you're running.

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
