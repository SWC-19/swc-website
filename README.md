# Stanley Wrestling Club website

Public website for the Stanley Wrestling Club (SWC), Stanley, ND.
Live at https://stanleywrestlingclub.org (domain bought on Cloudflare; DNS: four GitHub A records + www CNAME to swc-19.github.io, all "DNS only"). Old address https://swc-19.github.io/swc-website/ forwards there.

## How it works
- The whole site is one long page in one file, `index.html`. Photos are in `photos/site/`.
- Photos appear at the top (hero), in About, above the meets list, in Parents, and in the Photos gallery. Tapping any photo opens a full-screen viewer that steps through every photo in the gallery, uncropped. Full-size photos (photo-28 to photo-31) look best in the big spots.
- Look (Jan 1 2027, Coach John): blue, pink and black slanted section headers all the way down, same style as the top banner. The styles are in the second `<style>` block of index.html (right after `<body>`), classes `.sh` (headers), `.duo`, `.solid`, `.steps`, `.payrow`, `.three`, `.meets`. The page before this is at commit 7fdd3b3; to go back: `git checkout 7fdd3b3 -- index.html`, commit and push.
- Sections, top to bottom: Boys & Girls banner, hero with the three registration buttons and countdown, Practice groups, team photo with the Report results strip, Our coaches and club board, About, Join & Pay (three steps, pay buttons, prices), Schedule (address, calendar), Tournaments (how to enter, list, which tournaments to pick), Parents, Photos (10 show, a button opens the rest), Support the club, Contact.
- Say each fact once (Coach John, Jan 1). Practice times are in the practice boxes and on the calendar, dates and places in the tournament list, prices in Join & Pay, the handbook link in Parents and the footer.
- It is hosted free with GitHub Pages from the `main` branch. Changes go live about a minute after they reach `main`.
- There is no server and no database. Nothing about families is stored here.

## How we make changes
- Make each change on a branch, check it at phone and computer sizes, then merge it into `main`. No need to ask first.
- After it is live, show a preview and say in plain words what changed.
- If something you are told is unclear (a date, a name, a place), ask instead of guessing.

## Where things live
- **Registration:** Tally form https://tally.so/r/7Xq0xA ("Registration & Payment 2026-27") (one form per family, up to 4 wrestlers; the waiver is signed on the form; registration, uniforms and dues are paid by card at the end of the form). Every Register button on the site points here. Submissions are viewed in the Tally account, not on this site. Simplified Nov 28: one short start page ("have these ready" list), then one registration page. 7th-12th graders are behind a "Do you have a 7th-12th grader?" checkbox (then a 1-3 drop-down); age 5-6th count is a 0-4 drop-down. Experience level has a one-line note (beginners start Feb 9; coaches move kids up). January shows for everyone; if no wrestler is marked Advanced, January = $50 x wrestlers. Allergies is a "yes" checkbox that opens the text box (titles no longer say "type None"; the Master List and Medical tab read both old and new column names). Date signed was removed (Submitted at is the record). Cassie's sheets read up to column FZ of the response tab (Money sheet Reg import widened to A:FZ) because the new checkbox questions add columns. A Jan 1 task removes the Preseason choice. Sibling box (Nov 29): "Already registered a wrestler this season?" at the top of page 2. Checked = pick one registered kid from a drop-down (first choice "MY WRESTLER ISN'T ON THE LIST YET" brings the parent questions back for same-day siblings); parent name, phone and emergency contact are hidden and copied by the sheets; February/March are $75 per new kid; the volunteer/$300 question is skipped. A "Double-check before you pay" note above Fees & Payment names the picked kid's family. The 8 PM task adds new kids to the sibling drop-down.
- **Tournament payments:** Tally form https://tally.so/r/YjP8xB ("Tournament Entries 2026-27"). Each tournament has its own price (board decision, Nov 2026). Families tick tournaments for up to 4 wrestlers and pay once. Families pay first, then sign up for each tournament on Heja. The thank-you screen tells them to take a screenshot as their record. The site has one "Pay tournament entries" button above the meets list that points here; tournaments open for payment show a red PAY button, the rest "Fee TBA". When a tournament is added, add it to the form too. Finished tournaments come off the form and the website list (see below).
- **Pay Dues:** Tally form https://tally.so/r/yXMWKp ("Pay Dues 2026-27"). For paying dues after registration day. Parents pick each wrestler and the months they are paying for (January $50 for advanced wrestlers; February and March, beginners and advanced, $100 for the first wrestler and $75 for each additional). The form adds up the total and takes card payment. The "Pay dues" button in the Pay section and the cost answer in Common questions point here. Per-kid prices (Nov 29): each kid has a fixed February/March price, read from the "Dues" column of Cassie's February tab: the family's first wrestler $100, every other wrestler always $75, even when paid separately or for different months. Calculated fields price1-price4 start at 75; four rules (one per slot) set them to 100 for the $100 kids (slot 1's "isn't on the list" choice counts as $100). The February/March totals add up each slot's price. The 8 PM task keeps the four $100 lists current. The month checkbox labels are unchanged on purpose (Cassie's sheet matches on them). Parents pick each wrestler from a drop-down. "How many wrestlers" is a 1-4 drop-down. The beginner/advanced question was removed (Nov 28) because families were picking Beginner to skip January; the January checkbox now shows for every wrestler and its label says "(advanced wrestlers only)". Cassie's January tab still uses the experience level from registration.
- **Payment sheets (Google Sheets, club Google account):** Tally adds every payment to a sheet automatically.
  - Tournaments: https://docs.google.com/spreadsheets/d/1R6ds7kFWBCWtEkpluY1bugLDG_U0koYtZ6sclMEZ79U/edit (one tab per tournament)
  - Tournament results (parents report place, pins, record at /results; "Did not wrestle" is a Place choice): https://docs.google.com/spreadsheets/d/1etDr1TxNR_DK6vK7BKMNZfiuW7lMh1z5USMuhfRttn8/edit. Visible tabs: "Pin Race & Totals" (girls and boys sorted by pins, plus a Team box) and "By Tournament" (pick one in the yellow box). Hidden: All Results (one row per kid per tournament, newest report wins; Paid? = Paid / Not paid / No pay list / Excused), Settings (A events, B checkboxes for which count for the pin award, D Submission IDs to ignore, F pay tab in the Tournaments sheet, G dual team tab in SWC Dual Teams), Roster (boy/girl; add new registrations here and to the form's 4 name lists), Paid (imports paid lists + Refunds tab), Pay emails sent (log for the Monday emails), Sheet1 (raw Tally rows). Pins only count once results are reported AND the tournament is paid (no pay list = always counts).
  - Adriana's sheet (https://docs.google.com/spreadsheets/d/1lpRjRic9VsnxM7Z7eQDMDspdu_XWFSR8-6bFVyELpjk/edit): Cleaning, Uniforms, "Pin Race & Totals" (mirror) and "By Tournament" (results plus a "Not reported yet" list split girls/boys, built from the paid list, the pasted Heja list and the dual team sheet; refunds and guests left off). Formula tabs are locked.
  - Refunds: Tournaments sheet "Refunds" tab. Cassie types cash/check refunds; the Sunday 8:45 AM task adds Stripe refunds (read-only Stripe connector). A refunded kid gets no emails for that tournament.
  - Sunday emails (scheduled tasks, Central time): 8:45 AM Stripe refund check (no emails); 9:00 AM results + payment reminders: one email per family per week, max 3 per kid+event+type, unpaid after 3 goes to the club email for Cassie. Guests and unregistered kids are never emailed. Dues reminders: Dec 26, Jan 21, Feb 18 at 6:17 PM (rebuilt Nov 29: they read who owes and how much from Cassie's January/February/March tabs, skip fee-assistance families, email from the club Gmail, and send a summary to the club email and the coach).
  - Dues: https://docs.google.com/spreadsheets/d/15ZdCh1_cZIWhHslqbluRfN-WqeypcLbM_hNiITNAk4w/edit (January, February, March tabs)
  - Each tab lists the kids who paid, A-Z by last name, with parent, date paid and receipt number. The tabs read from "Sheet1" (grey tab), where Tally puts the raw rows. Don't edit or rename Sheet1. Hidden cell H1 on each tab is the tournament or month number on the form.
  - Tournament tabs also show each kid's USA Wrestling #, looked up by name from the registration sheet (https://docs.google.com/spreadsheets/d/1SrZF5iHKCkA1_b4dLDNJKtOyVwTmrrroLOCKp1i6xBk/edit, "Wrestlers" tab) through a hidden "Roster" tab. "Not found - check name" means the name on the payment form doesn't match registration.
  - Tournament tabs: a paid kid's row turns orange when a Heja list is pasted and they're not on it (paid but not marked going).
  - Tournament tabs also show birthday, grade, boy/girl and weight (from registration), and a "Heja check" box (columns N-T): paste the Heja sign-up names in the yellow column and it lists who signed up but hasn't paid (with parent and phone) and who paid but isn't on Heja. Hidden cell M1 on each tab is the tournament number. Hidden "Weights" tab imports the registration master sheet.
  - Tournament sheet "Totals" tab: wrestlers paid and $ per tournament.
  - Dues sheet "Still owes" tab: every wrestler age 5 through 6th grade from registration with a month not paid (NOT PAID, balance owed from registration, or fee assistance), with parent and phone. Coach families show no dues; beginners skip January. Hidden "Reg" tab imports the registration master sheet. Dues "Totals" tab: wrestlers and $ per month from the Pay Dues form.
  - Tournament sheet "To do" tab (first, blue): dues owed (read from the Dues sheet's Still owes tab through the hidden "DuesLink" tab), kids signed up on Heja but not paid for upcoming tournaments, and names that don't match registration. Tournament end dates are written into its formulas (March TBD ones (Tioga, Stanley, Grenora) use Mar 31); if a date changes, update the To do formulas.
  - Registration sheet (https://docs.google.com/spreadsheets/d/1SrZF5iHKCkA1_b4dLDNJKtOyVwTmrrroLOCKp1i6xBk/edit) orange tabs: "Uniforms" (sizes per kid + order counts), "Volunteers" (families per job, and who pays the $300 fee), "Medical" (allergies/medical notes highlighted, parent and emergency contacts; print for tournaments).
  - Dual teams have their own sheet, "SWC Dual Teams" (https://docs.google.com/spreadsheets/d/19NTvBrCUPDFQLQKkS08Dlw7b1YxPGI7CBSpUvnjm4Ak/edit). First tab "Singlets for Cassie": singlet counts by size for every team and a who-gets-what list. Then Rattlers Duals, Brodie Gorder Duals, State Duals (Boys + Girls) and NWC Duals (mixed): 20 weight-class rows + Alternate 1-3; columns Dual weight, Wrestler (dropdown from hidden "Lists", built from hidden "Roster" = registration Wrestlers tab via IMPORTRANGE), Kid's weight (typed), Singlet size (from the editable "Singlet sizes" tab). The coach does all entry. Sizes follow Takedown Sportswear's charts (takedownshop.com): boys use the men's singlet chart, girls the women's chart (labels "Boys YXS"... / "Girls YS"..., the same names parents pick on the registration form, where each wrestler's singlet list only shows the sizes for the boy/girl answer), NWC picks per kid by boy/girl from the roster; Cassie's tab lists only sizes actually needed. Weight classes still to fill in.
  - If a tournament is added to the form, Tally adds new columns to Sheet1 and the tournament tabs need updating.
- **Coach check-in form:** https://tally.so/r/QoK1qk
- **Team messages:** the Heja app (team code GR986946) and the Facebook page facebook.com/stanleywrestlingclub
- **Coaches:** John Batteiger (head coach), Jake Carpenter, Matt Ruland, Dusty Fladeland, Chandler Meiers, Rocky Fladeland, Jay Sorenson, Trevor Parsons, Beau Vachal. Headshots in `photos/coaches/` were cut from the team photo (`photos/site/photo-28.jpg`); swap in sharper photos with the same file names any time.
- **Club email:** stanleywrestlingclub@gmail.com
- **Practice location:** 104 S Main St, Stanley, ND 58784. Practice is drop-off only.

## Season dates
- **Preseason:** starts Mon Nov 9, 2026. Mon/Tue/Thu 4:00-5:15 PM through Nov 26, 4:00-5:30 PM from Mon Nov 30. 2nd-6th grade with 2+ years of experience. Runs Nov 9 - Dec 31. No fee. USA Wrestling membership required.
- **Advanced boys and girls:** Mon Jan 11 - Mar 31, 2027. 2nd-6th grade with 2+ years of experience.
- **Beginners:** Tue Feb 9 - Mar 31, 2027. Age 5 to 6th grade. First- and second-year wrestlers. Tue/Thu.

## Fees (from the registration form)
- Uniform set: $50 per wrestler, one time (not needed for 6th graders who wrestled with the high school)
- January dues: $50 per advanced wrestler
- February and March dues: $100 a month for the first wrestler, $75 for each additional
- 7th-12th graders: no fees
- Family fee if not volunteering: $300
- Tournaments: each tournament has its own price (see the tournament form notes)

If a price changes in the form, change it in the Pay section and the "What does it cost after preseason?" answer too.

## Practice times
| Month | Group | Days and times |
|---|---|---|
| Nov-Dec 2026 | Preseason | Mon, Tue, Thu 4:00-5:15 PM through Nov 26, 4:00-5:30 PM from Mon Nov 30 (dates listed by hand; no practice Nov 26, Dec 3 and Dec 10 (dual nights), Dec 24, 29, 31). Mon Dec 28 is 9:00-10:00 AM, Rumble KIDS ONLY (weight check); shown as the time, then "Rumble KIDS ONLY" |
| Jan 11 - Feb 4, 2027 | Advanced girls | Mon, Tue, Thu 4:00-5:30 PM |
| Jan 11 - Feb 4, 2027 | Advanced boys | Mon, Tue, Thu 5:30-7:00 PM |
| Feb-Mar 2027 | Beginners | Tue, Thu 4:00-4:45 PM (from Feb 9) |
| Feb 8 - Mar 2027 | Advanced girls | Mon 4:00-5:30 PM; Tue, Thu 4:45-6:00 PM |
| Feb 8 - Mar 2027 | Advanced boys | Mon 5:30-7:00 PM; Tue, Thu 6:00-7:15 PM |

Every Mon/Tue/Thu in January (from Jan 11), February and March is marked as a practice day. No practice the week of Jan 4 (coach decision Jan 1). No practice on varsity dual nights.

## Meets and tournaments
- Dec 3: Varsity dual, away at DLB (Des Lacs-Burlington; moved from home on Nov 24). Still no club practice that night.
- Dec 10: Varsity dual at Stanley High School (high school events; listed so kids come support the team)
- Thu Jan 7, 5 PM: Buddy Night and Senior Night, varsity duals vs Velva and Rugby at Stanley High School (keep the meets list name starting with "Varsity dual", the club TV skips those as tournaments)
- Dec 30-31: Rumble on Red, Fargo. Only the Individual (Thu Dec 31) is on the payment form: $40, pay online by Thu Dec 3. Weigh-ins Wed Dec 30, 2-6 PM. On Dec 4 the admins register everyone who paid so far (Tournament sheet, "Rumble on Red" tab) at the tournament's $40 early price. Online payment stays open after Dec 3 (coach decision Nov 24); the admins register late payers by hand. Rumble's own price goes up after Dec 8 ($50, then $65 Dec 28-30), which the $40 on our form does not cover. Duals (Dec 30) are paid by the club, not parents.
- Sat Feb 6: Williston Tournament, Williston, ND
- Fri Feb 26: NDUSA Team North Dakota Qualifier, Bismarck (top 2 qualify for Heartland National Duals)
- Fri Feb 26: Center, ND
- Sat Feb 27: Bismarck Gorilla Wrestling "The Gorilla", Bismarck
- Fri Mar 5: Dakota Rattlers Dual Tournament, Minot (no entry fee, not on the payment form)
- Fri Mar 5: Velva Individual Tournament, Velva, ND
- Sat Mar 6: Dakota Rattlers Individual Tournament, Minot
- Fri Mar 12: DLB Tournament, Berthold, ND
- Sat Mar 13: Kenmare Tournament, Kenmare, ND
- Mar 13-14: Brodie Gorder Memorial Iron Eagle Tournament, Sidney, MT (Sat team duals no fee; Sun individual $25)
- Tioga Tournament, Tioga, ND: March, date TBD. Not on the calendar until it has a date.
- Grenora Tournament, Grenora, ND: March, date TBD (on the site list and the payment form upcoming list; data-end set to Mar 31 until a date is known).
- Stanley Wrestling Tournament, Stanley, ND: March, date TBD. Price set when the flyer comes in. Not on the calendar until it has a date.
- Mar 26-27: NDUSA Youth Folkstyle State Duals and Individual Championships, Bismarck
- Apr 2-4: Heartland USA National Duals, Council Bluffs, IA (only for wrestlers who place top 2 at the NDUSA Team ND Qualifier). Weigh-ins Fri Apr 2; duals Sat-Sun Apr 3-4. Mid-America Center: Elementary, Middle School, Girls 1st-8th. Iowa West Field House: High School boys and girls.
- Apr 9-11: Black Hills Nationals, James Kjerstad Event Center, 915 E. Centre Street, Rapid City, SD. Fri Apr 9 weigh-ins 12U and under; Sat Apr 10 free clinic and competition 12U and under; Sun Apr 11 weigh-ins and competition 14U and up (times TBA). AAU card required; families register and pay on their own.

## Changing dates (calendar, countdown, Teams boxes)
Practice days and times live in `schedule.js` (one place, read by the homepage calendar, the Teams boxes and the club TV):
- `PRACTICE`: which days are practice days (blue on the calendar). Nov and Dec are listed by hand; Jan-Mar are every Mon/Tue/Thu. Remove a day off with `.filter`.
- `SCHED`: the practice times in words for each month (the homepage no longer lists these under the calendar; keep them right anyway).
- `times(y,m,d)`: the groups and times for one practice day. The calendar chips, the Teams boxes and the TV all use it.

The Teams section (Girls Advanced, Boys Advanced, Boys and Girls Beginners) also reads its times and "Next practice" from `schedule.js`. Its date labels ("Jan 11 – Feb 4", "From Feb 8", "Feb 9 – Mar 31") are plain HTML. Logos are in `photos/teams/`. The girls logo also sits in the top bar, on the other side of the club name from the club logo (`girls-logo-small.png`). The dual team names and posters are left off the Teams section on purpose (add them only if Coach John asks). The two dual team posters are first in the Photos section (`photos/site/dual-girls-2026.jpg`, `dual-boys-2026.jpg`, coach request Jan 1).

Still in the script near the bottom of `index.html`:
- `EVENTS`: season starts, duals, tournaments and deadlines. The season calendar shows `s` (or the shorter `ss` on phones) on the day, with `t` on hover, and the countdown at the top of the page counts down to the next one. Colors: `s` season starts (green), `d` varsity dual (red), `r` tournament (black), `k` deadline (purple). Months are numbered from 0 (Jan = 0, Dec = 11). Use `e` for the last day of a multi-day event.
- `CAL_MONTHS`: which months have a button above the calendar (now Nov-Mar).

The meets list in the Schedule section is plain HTML. When a tournament changes, update it there and in `EVENTS`. The club TV reads this list too (name, `data-end`, first line of details, and the red PAY button).

## Top banner (boys and girls)
- Added Jan 1, 2027 at Coach John's ask: `<section class="bgb">`, blue half and pink half, each half links to its practice times. Birds: `photos/teams/boys-bird.webp`, `girls-bird.webp` (from the two club logos). "Registration is open" sits right under it.
- To bring the old top back: `git revert` the commit "Top banner: Boys & Girls Wrestling Club".

## Club TV (/tv)
- Homepage hero has a "This week at SWC" card on the right (added Nov 24 at the coach's request): what the page is for, a QR code to stanleywrestlingclub.org/tv on computers, an "Open this week" button on phones, and Add to Home Screen steps for iPhone and Android. /tv has an apple-touch-icon and tv/manifest.json so the saved icon is the club logo named "SWC Week".
- `tv/index.html`: one screen for the TV at the club (1920x1080, Fire TV Stick with the Silk browser). Not linked from the site.
- Left: this week's practice days and group times (from `schedule.js`; weeks run Sunday-Saturday, so it flips to the new week just after midnight Saturday night, i.e. Sunday morning; coach decision Nov 24). A Mon/Tue/Thu in the season with no practice shows "No practice" with the reason from `OFF` in `schedule.js`. Footer: address, drop-off rule, Heja team code. Right: the next tournament(s) from the homepage meets list, skipping varsity duals. A tournament with a PAY button gets a QR code to stanleywrestlingclub.org/tournaments (the payment form) and a countdown to its pay-by date; once that date passes, the QR hides even if the PAY button is still on the site. The team weigh-in line ("weighs in" in the details) shows once.
- Top bar: club logo, club name, girls logo (`photos/teams/girls-logo.png`), same as the homepage (coach request Jan 1). Group names read Girls Advanced / Boys Advanced / Beginners (`NAMES` in `tv/index.html`).
- No practice: when there is no practice left this week and this whole week or all of next week has none, the left side shows a big "No practice" with the day practice starts and that week's times, worked out from `schedule.js`. It goes back to the practice cards by itself when the week with practice begins (Sunday).
- Buddy Night (right side, coach request Jan 1): text in `#bud`, background `tv/buddy-bg.jpg`, last day in `BUDDY`. It goes away by itself after Jan 7, 2027.
- Preview any day: add `?day=2027-02-09` to the address.
- Red notice bar: cell A2 of the "SWC TV notice" Google Sheet, published to the web as CSV; its CSV link is in `NOTICE_CSV` (sheet owned by the coach, shared with the club account). Checked every 2 minutes; an empty cell hides the bar.
- Refreshes data every 15 minutes and re-renders every minute; if the Wi-Fi or site is down it keeps the last good screen. Reloads itself around 3 AM only if the site answers.
- After a power cut the Fire Stick doesn't reopen Silk on its own: someone opens Silk (it remembers the page).

## Still to do
- Practice schedule after March, and any days off (holidays, tournament weekends).
- Not built yet: volunteer sign-up page and admin roster page. These need fee amounts and a club payment account first.

## Launched (Nov 10, 2026)
The full site is live at https://stanleywrestlingclub.org (index.html). Make all site edits in index.html; photos use `photos/...`, flyers `/flyers/...`, forms `/forms/...`, the handbook `/handbook/...`.
The old preview address (/preview-d4597c3d/) now just forwards to the live site. The old "Coming soon" page is not kept in the repo anymore (it is in git history before the launch commit).
The Tally forms (Registration, Pay Dues, Tournament) are open.

## Tournament payment form: per-tournament prices

**Wrestler drop-downs (Nov 28):** the pay form picks each wrestler from a drop-down of registered kids (questions "Wrestler 1-4"). The FIRST choice in each drop-down is "MY WRESTLER ISN'T ON THE LIST" (in capitals so parents see it without scrolling; Tally can't bold a drop-down choice). Picking it asks "Did you register?" Yes = type the name (just-registered kids), No = register link and the form can't be submitted. Calculated fields name1-name4 hold the picked or typed name; the pay tabs read name1-4 by header from Sheet1 and fall back to the old typed-name columns. A daily 8 PM task adds new registrations to the drop-downs on the pay, dues and results forms, always after the "isn't on the list" choice. The Pay Dues form works the same way (Nov 28).

**Shorter form (Nov 28):** the month question was tried and removed. The old "Upcoming tournaments" list on the form is now one line pointing to stanleywrestlingclub.org for the full season; only tournaments with a flyer and price show as checkboxes. **When opening a tournament for payment:** unhide its Wrestler 1 checkbox and take its Wrestler 2-4 checkboxes out of the HIDE rule 8638f89b. Flyer pictures are no longer on the checkboxes (links stay in the flyer box at the top). Pre-filled links: ?n=1&kid=<name>&event=<exact checkbox text>.

**Pay-by rule (coach, Nov 28):** the deadline to pay and click Going on Heja is the **Monday before** each tournament. When a flyer and fee come in, the website line reads "Pay and click Going on Heja by Monday, [date]". Rumble on the Red keeps its own Dec 3 date. Pay buttons stay up after the deadline (late payers are registered by hand).
- Each tournament is one checkbox per wrestler (4 wrestlers) and adds its own price through a CALCULATE rule on the total.
- Each checkbox shows a picture. Full flyers are too small to read on a phone, so the form uses a simple card per tournament (logo + name + date + place, no price because prices can change): `flyers/<tournament>-card.jpg` (Rumble: `rumble-on-the-red-card2.jpg`; use a new file name when a card changes so phones don't show the old cached one), built at 1200x800. The full flyer (`flyers/<tournament>.jpg`, rendered sharp from the PDF) is linked from the website schedule as "See the flyer".
- Finished tournaments drop off (user decision Nov 10): on the website each tournament row has `data-end="YYYY-MM-DD"` (its last day; March TBD ones (Tioga, Stanley, Grenora) use Mar 31) and a small script hides it the day after. On the payment form, each tournament closes at its pay-by date.
- Monday check (scheduled task, Mondays 6:13 AM Central, until Apr 12, 2027; replaced the Sunday 8:47 PM cleanup on Nov 23): removes closed/finished tournaments from the form's checkboxes and the "Upcoming tournaments" list; removes a tournament's line from the "Tournament flyers" list (text block under the intro, one tap-to-open link per tournament) only after the tournament's last day (coach decision Nov 23: the flyer stays until the tournament is over); swaps a past-deadline PAY button on the website for "Closed"; and pings the coach only when a tournament in the next 14 days has no flyer/price, a no-practice day has no reason in `schedule.js` OFF, the practice schedule runs out, or the form and website disagree. The Tournament sheet tabs stay (girls scroll).
- Pay options are never taken away automatically (coach decision Nov 24): a tournament's checkbox and PAY button stay after its pay-by date so parents can still pay. Only the coach closes one.
- Website schedule: a tournament open for payment gets a red PAY button (`<a class="pill paylink" href="https://tally.so/r/YjP8xB">PAY</a>`); the rest show "Fee TBA". When a tournament closes, swap its button for a "Closed" pill.
- The form shows an "Upcoming tournaments" text list (Tally block cfbcec3d-5fef-439d-bf4c-c3391a70bf0e) of the tournaments that aren't open for payment yet. When one opens, take it off that list.
- Tournaments without a price yet are hidden: Wrestler 1's options are hidden directly, Wrestlers 2-4 by one HIDE rule ("How many wrestlers IS NOT EMPTY"). To add a tournament: set its label and price, unhide its Wrestler 1 option, remove its three options from that HIDE rule, change its four "+ 25" rules to the real price, update its review/receipt text lines, and set its Amount formula on the Tournament sheet Totals tab.
- Rumble on the Red: $40, pay by Thu Dec 3. EXCEPTION (coach, Nov 29): Rumble Individual closes for online payment after Dec 3. A one-time task just after midnight Dec 4 hides it on the form, and the website's Rumble line switches itself to "MUST SELF-REGISTER" with a button to fargorumble.com. Every other tournament stays payable after its pay-by date. Totals tab counts Rumble at $40.

## Double-pay protection and family info (Nov 29, 2026)
- **Already paid = not shown:** on the tournament pay form and the dues form, once a kid is paid for a tournament, a dues month or the uniform, that choice is hidden for that kid with a note ("✓ [kid] is already paid for ..."). One HIDE/SHOW rule per slot per item; the 8 PM task rebuilds the lists from the pay tabs and Cassie's month tabs. Refunded kids can pay again.
- **Same kid picked twice:** both pay forms show a warning and block submitting if the same wrestler is picked in two slots.
- **Overpayments (Credits tab):** hidden "Credits" tab in the Tournaments sheet. A row (wrestler, amount, receipt #, tournament, date, why, "Used for") takes that payment off the tournament's paid list and totals so it can go toward a later tournament. Only the coach adds rows. Rhett Parsons' Rumble double payment is the first one; the coach is handling it.
- **Family fill tab:** hidden tab in the registration sheet. An exact copy of the master response tab, except sibling registrations get their parent, phone, email (if blank), emergency contact and coach name copied from the picked kid's registration (matched on first + last name). Every one of Cassie's tabs, the Money sheet Reg import, the Sunday emails and the dues reminders read Family fill, not the master tab. Date columns on Family fill are formatted by hand; if Tally adds a new date question, format its column there.
- **Double registration:** the 8 PM task tells the coach if a kid on a new registration was already registered (refund or credit is his call).

## Donations and sponsors
- The club's donation/sponsor letter is at `forms/swc-donation-form.pdf` (https://stanleywrestlingclub.org/forms/swc-donation-form.pdf). Donate and sponsor are one website card (matching the letter, which leads with sponsor levels and treats any amount as a tax-deductible gift). The "Become a sponsor" card lists the levels from it (Gold $1,000, Silver $500, Bronze $250, Athlete $100), links the PDF, and says checks go to Stanley Wrestling Club, PO Box 268, Stanley, ND 58784 (mail only, not handed to a coach).
- The "Be our first sponsor" banner was removed (the club already has sponsors). When the user sends the sponsor names/logos, add a "Thank you to our sponsors" list there.
- No online giving on the site for now (user, Nov 2026: card fees would take part of each gift). Donations are by check with the form only.

## Schedule section
- Clicking Schedule lands on the address, the "No practice the week of Jan 4" note (hides itself from Jan 11) and the "subject to change" line, then the month calendar (each date shows what is on it: practice groups with start times (Preseason "Practice 4:00" blue; Jan-Mar "Girls" magenta, "Boys" blue, "Beginners" half blue half pink, from pchips() in the script; end times show on computers only), varsity duals in red, tournaments in black, start dates in green; short names come from each EVENTS entry's `s` field; today has a yellow outline), then the tournament list. The "Next practice" card and the Preseason, January and February & March cards were taken off Jan 1 (Coach John) because they repeated the Teams boxes. If practice times change, update `schedule.js` and the date labels in the Teams boxes.

## Club board
- Lionie Fladeland (President), Jake Carpenter (Vice President), Danielle Fladeland (Secretary). Shown on the website under the coaches ("Club board" box) and on page 2 of the parent handbook.

## Parent handbook
- Source: `handbook/handbook.html` (8 letter pages, club colors). Build the PDF with Playwright: open the file and `page.pdf({format:'Letter',printBackground:true,preferCSSPageSize:true})`. Facts come from the website (schedule, fees, contacts, tournament process). Draft sent to the user Nov 10 for review (PDF at handbook/SWC-Parent-Handbook.pdf); linked from the website (Parents section banner and Forms & links, the Register step, the footer) and from the registration thank-you screen (step 5). Youth headgear is optional; most tournaments use practice weigh-ins (exceptions: Rumble, ND Qualifier, State, Black Hills); brackets on FloWrestling.

## Link preview picture (texts, Facebook)
- When the site link is texted or shared, the card shows `photos/site/share-stanley-wrestling-club.jpg` (1200 x 630, same look as the top banner; it must say Stanley Wrestling Club, Coach John Jan 1), set by the `og:` and `twitter:` tags at the very start of `index.html`. Before Jan 1, 2027 there were no tags, so phones picked the team photo by themselves. Android Messages crops to the middle square, so keep all words and both faces within the middle 630 pixels. If the picture changes, save it under a NEW file name and update the tags, because apps keep the old one.

## Short links (use these on flyers and QR codes)
Each folder holds a tiny page that forwards straight to the Tally form, so printed links never go stale. If a form is ever replaced, change the address in that one file and every flyer keeps working.

| Short link | Opens |
|---|---|
| stanleywrestlingclub.org/register | Registration & Payment (tally.so/r/7Xq0xA) |
| stanleywrestlingclub.org/dues | Pay Dues (tally.so/r/yXMWKp) |
| stanleywrestlingclub.org/tournaments | Tournament entries (tally.so/r/YjP8xB) |
| stanleywrestlingclub.org/results | Tournament results: parents report place, pins and record (tally.so/r/YjaVbv, "Tournament Results 2026-27"). Wrestler drop-downs list registered kids only (no guests); add new registrations to all 4 name lists. |
| stanleywrestlingclub.org/guide | Parent Quick Guide PDF (flyers/SWC-Parent-Quick-Guide.pdf): practice times, dues, tournament steps, results QR, key dates. Same file to email or print. |
| stanleywrestlingclub.org/coaches | Coach Check-In (tally.so/r/VpG7Jv) |

Anything after a `?` is passed along to the form (for pre-filled links).

## Tally emails (paid plan, set Nov 13, 2026)
- Head coach gets an email for every registration, tournament payment, preseason + January sign-up and coach check-in (batteigerlawnservice@gmail.com). Subjects name the family and the amount.
- Families get a confirmation email with a PDF copy of their form after registering, paying for a tournament, or using the preseason + January form. Replies go to the club Gmail.
