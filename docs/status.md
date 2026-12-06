# Status
**Where the build is and what's left.** The single status board.

Last session: **2026-12-06** — *the email domain session.* **Critical path #1 finally moved, and most of it moved in one sitting.** theemberhold.com's DNS is on Cloudflare (registration stays at Porkbun) and the site never went down. hello@ and scott@theemberhold.com deliver to Scott's hub, tested over the real internet route. Resend is verified for the domain. **Lovable Emails is set up for auth email from noreply@notify.theemberhold.com and is verifying.** The plan changed mid-session: on Lovable Cloud, auth email can't go through Resend, so Resend took over the signup-ping job instead. **What's left of #1 needs Lovable agent runs:** branded auth templates, the signup ping, and the six-provider test. **This was also the first session where jAIne drove the vendor dashboards herself** (Porkbun, Cloudflare, Google Admin, Resend, Lovable) in the built-in browser, with Scott on sign-ins, secrets and approvals. DRAFT in decisions.

**Status was stale at open, and this close reconciles it.** The board last closed 10-17. decisions.md has 11-04 entries the board never folded in: **the timezone heal is LOCKED** (São Paulo, by Scott's recollection), and **the wall tablet is NOTED as not installed as a PWA from Chrome proper.** Also found in the app: a **"Dungeons link test (temporary)"** section added 11-28 at the bottom of the You tab. It's still live and should come out.

Prior session: **2026-10-17** — *the catch-up close.* **Two sessions never reached canon, and this one folds them in.** The 10-12 status close-out was written and never committed (the decisions and the copy inventory were). The 10-13/14 screen-validation pass never closed at all. **Nothing was lost; the board was simply wrong in Scott's favor: more is verified than it claimed.**

**What the 10-13/14 pass closed on the glass:** the weekly recap (watched on the wall, **May approved**), chips on every profile's Board (Keepers included), the fire thresholds, hero clips on the wall tablet (Mia's edges pass), the wall tile's resting replay, and Lists "Add [search text]". **Both unreported 10-08 prompts ran.** **What it opened:** test data counting in live totals, a duplicate Quick Add on Mia's bar, and a Lists redesign (one input, not two).

**The critical path moved 12-06 for the first time since 10-08.** #1 is mostly done; what remains waits on a domain verifying and one bundled Lovable prompt.

Prior session: **2026-10-14** — *the screen-validation pass* (opened 10-13). See above.
Prior session: **2026-10-12** — *the open-only session.* Charter move to `session-protocol.md` (decision LOCKED same day). Status verified against the repo. The "adult" grep report turned out to have come back as a full copy inventory, now in `docs/archive/copy-inventory.md`.

Prior session: **2026-10-08** — *the hearth session.* **Scott came back from Brazil itchy to build, and the app got its first payoff moment.** Embers used to land in silence: a kid finishes dishes at 4, a Keeper approves at 9, and nobody ever sees the reward arrive. **Now they land in a castle fireplace that burns hotter as the embers climb**, on the phone and on the wall, for Keepers and Kin alike.

**On the glass today:** the "While you were away" reel, built as a beat framework with a fireplace stage where the fire is the ember heat dial and the sconces are the channel for non-ember achievements. A campaign completion beat. A finale that credits the Keeper who kept the hearth lit. **One stop-clause fire caught a credit ambiguity in the data model before it shipped, and the fix made earnings a single shared definition.**

**Built that day, verified 10-13:** weekly Ranks and a weekly recap reel. The `/welcome` beta form is tightened and safe to share with friends-of-friends.

**THE EVENING TAIL: the heroes came alive.** After the first close-out committed, the session kept going and shipped the thing the app was dreamed around. **Each family member's avatar now steps out of the fireplace as a generated video clip when they earn.** Four clips, about $2, made by hand on fal.ai with Kling v3 standard, stored in a shared clip library, and playing inside the firebox. **Glass-verified on the phone, and on the wall tablet 10-14.** Along the way: bounty categories drawn from 90 days of real data, three signature moves per category, and a five-step path from hand-made clips to clips generated automatically on approval.

**Also logged here: the tail of the 09-30 chat**, which ran past its own close-out again. The hearth panel fix ran and worked, backups exist, and the beta form audit found a real exposure.

Last session (prior): **2026-09-25** — the catch-up session. Android install verified on a real Pixel; service worker LOCKED.
Last session (prior): **2026-09-11** — the momentum session. Forge declined, Gate E ahead of Gate C, `series_id`, paste-to-split.

Key: ✅ DONE (verified) · 🟡 PENDING VERIFY · ⬜ OUTSTANDING · 🅿️ PARKED · 🔵 VALIDATED (no build needed)

---

## 🧭 THE FRAME — GATE E BEFORE GATE C

**A free closed beta needs a short true privacy policy, an auth email that reaches the inbox, and PostHog so day 8 is visible.** Stripe, refunds, tax and the entitlement write come after the beta reports.

**10-08 was off the critical path on purpose; 10-12 through 10-17 moved nothing on it; 12-06 moved #1 most of the way.** **The next Emberhold session finishes #1 with one bundled Lovable prompt (auth templates + signup ping) once notify.theemberhold.com shows verified, then the six-provider test. After that, #2 privacy policy.**

*From 10-08:* Scott was itchy to build after five weeks away, and the reel was chosen because it aims directly at Gate E's question: *does a family open the app on day 8?* It gives a kid a reason to open the app that is not "a chore is waiting." **It is a retention feature built before strangers arrive, which the fence would normally forbid. The justification is that it is the only fence-adjacent idea that serves the beta instead of competing with it.** The critical path did not move today, and it is next.

---

## Where the platform is

**Structurally complete, published, installable on iOS and Android, with a working activation path, a working spend path for every role, the full 48-avatar roster live, and a payoff moment the household has now watched together.** *"For now we have a working and honestly cool product."* (Scott, 10-13.) Engine, economy, Vault, Campaigns, Calendar, Briefing/Hub, activity-feed spine, Lists, invite/join, notifications, PIN recovery, admit-on-approval, wall/display mode, avatars, a household-local date model, verified tenant isolation, clean grant surfaces, the Slate, the Ledger, a proven rollover engine, a registered service worker, a server-validated approver, `series_id` lineage, **a single shared definition of who earned a bounty, a database-defined household week, and the reel.**

**Emberhold is a one-module product with zero modules.** Registers remain aesthetic only.

> **RESIDUAL:** master-spec has not absorbed the 10-08 design truth: the reel, the fire and sconce grammar, the credit rule, the week definition, weekly Ranks and the recap. **Add 10-14: the 48-hour reel and the weekly recap coexist in the wall rolodex, and the Lists one-input design (DRAFT).** **A dedicated spec fold session is needed.** Part II (Forge) remains documentation of a declined module.

---

## 🔴 THE CRITICAL PATH — PHASE 1, THEN THE BETA

| # | Item | Blocks |
|---|---|---|
| **1** | **🟡 THE EMAIL DOMAIN — MOSTLY DONE 12-06.** ✅ DNS on Cloudflare · ✅ receiving (hello@ / scott@theemberhold.com → hub) · ✅ Resend domain verified · 🟡 **Lovable Emails for auth, sender noreply@notify.theemberhold.com, domain verifying** · ⬜ **branded auth templates + the `beta_signups` ping via Resend: one bundled Lovable prompt** · ⬜ **the six-provider test, especially the one that spams today.** A new domain has no reputation; expect warm-up. | Gate B. Every stranger signup. Cold recruitment. |
| **2** | **⬜ A SHORT PRIVACY POLICY THAT IS TRUE.** Must name `flock.js`. Beta-grade. The `/welcome` safety section already makes true claims; the policy should match it. | The beta. |
| **3** | **⬜ POSTHOG.** Day 8 is unmeasurable without it. **The reel is now the first habit feature whose effect we would want to see in the numbers.** | Gate E's exit criterion. |
| **4** | **🟡 THE LANDING PAGE.** Plumbing safe as of today, copy live. **Shareable with friends-of-friends now. Not with cold strangers until auth email from theemberhold.com passes the six-provider test.** | Recruitment. |

**Off the critical path since 09-25:** ✅ backups (two exports exist) · ✅ the hearth panel five-member bug (fixed 09-30) · ✅ Android install.

---

## ✅ SHIPPED — 2026-12-06 — THE EMAIL DOMAIN SESSION

**DNS moved to Cloudflare with zero downtime.** Porkbun keeps the registration; nameservers are `chris` and `melinda.ns.cloudflare.com`. Before switching, jAIne inventoried all ten Porkbun records and rebuilt the zone by hand.
- **Kept:** A `@` and `www` → 185.158.133.1 (Lovable), **set to DNS only.** Cloudflare's import had them proxied, which would have broken Lovable's certificate issuance. Also kept: both `_lovable` verification TXTs and both `_acme-challenge` TXTs.
- **Dropped:** the Porkbun parking wildcard (`*` → uixie.porkbun.com), the forwarding MX and SPF (no forwarding rules existed), and an old root URL forward to a Link-in-Bio page that the A record had already overridden.
- **Verified:** Lovable showed the domain Active, www included, after the switch. The registry had 0 DNSSEC records, so the switch carried no outage risk.

**Receiving works.** theemberhold.com is a **Google Workspace user alias domain** on the draperhold.com Workspace: free, no extra seat. The `hello` alternate email already existed on Scott's user, so **hello@ and scott@theemberhold.com both land in scott@draperhold.com.** The records are MX `smtp.google.com` (priority 1), apex SPF `include:_spf.google.com`, and a Google verification TXT. **Tested from scottdraper83@gmail.com over the real route.** A self-send from the hub proves nothing, because Gmail doesn't file a second copy.

**Resend domain verified.** It sends through `send` and `rsend` CNAMEs plus DKIM at `resend._domainkey`, in us-east-1, with tracking off and receiving deliberately not enabled (that would take the apex MX away from Google). **Its job is now app-sent mail, starting with the `beta_signups` ping.** One sending-only API key was made. It never passed through jAIne; it goes into Lovable Secrets when the ping is built.

**DMARC:** `v=DMARC1; p=none; rua=mailto:hello@theemberhold.com`. Monitor only. Tighten after warm-up, once real sends are clean.

**Lovable Emails is set up for auth.** It sends from `noreply@notify.theemberhold.com`, and `notify.` is delegated to `ns3`/`ns4.lovable.cloud` with an `_lovable-email` TXT. **Lovable's email setup auto-sent an agent message** ("Set up email infrastructure…") when "I've added these records" was clicked. It reported nothing to install and no code changes. The usage chart shows no Build credits for Dec 6. **The domain was verifying at close.**

**The plan changed during the session.** The planning chat had Resend carrying auth email. Lovable's docs say Cloud auth email goes through Lovable Auth only, so the Resend connector can't carry it. Resend moved to app-sent mail. See decisions.

## ✅ VERIFIED ON THE GLASS — 2026-10-13/14

**The pending-verify pile, mostly cleared.** Every item below was judged by Scott on the glass.

- ✅ **THE WEEKLY RECAP.** Watched on the wall. **May saw it and approved**, which is the verdict that counts. The math is clean (150 + 30 + 3 + 71 = 254; Cade's list sums to his tile). The fire spread works: 150 roared, 30 sat low, the 254 finale cleared the top household tier by four. Both Keepers got their "kept the hearth lit" line. Tap-a-member opens the list. **Scott: "there is work and improvement to be made, but all-in-all it works."** The improvements are parked as one item: *the weekly recap as its own ceremony.*
- ✅ **CHIPS ON EVERY PROFILE'S BOARD.** Keeper Board showed "56 embers landed," Mia's Kin Board showed 41. **Lovable's "Kin-only" claim was wrong**, as the 10-08 screenshot suggested. Keepers get their moment.
- ✅ **THE THRESHOLDS + CHIPS PROMPT RAN.** Both halves; the fire scales showed in the recap.
- ✅ **HERO CLIPS ON THE WALL TABLET.** The first generated clip on kitchen hardware held up. **Mia's edges pass;** no feathering fix needed.
- ✅ **THE WALL TILE** rests and replays. **The three-fix prompt from 10-08 is fully closed** (avatars, tile, Lists add).
- ✅ **LISTS "Add [search text]"** works. Three real findings came with it (see the Lists redesign below).
- ✅ **THE 48-HOUR REEL STAYS.** It lives in the wall's rolodex flip beside the weekly recap, calendar entries and campaigns. **Two replays, two jobs: "you were gone, here's what landed" and the weekly ceremony.**
- ✅ **A KIN PROFILE'S CHIP** shows for Mia. 🅿️ **The parents-only leak check cannot fail yet:** Scott believes no parents-only bounty exists. Parked until one does.

### The Lists redesign — DRAFT, parked behind the email work

**Scott's finding beat jAIne's:** search only on large lists means a gesture that works on one list and vanishes on the next. That is a re-learning moment that feels bad. **Decided: one input, not two.** The add bar becomes the search: typing filters the list live; enter or "+" adds; zero matches says so in a line; the destination section stays visible; the top search bar goes away. **DRAFT until Scott judges prominence on the glass.**

jAIne's read of the 10-14 screenshot: the bottom bar feels weak because the section picker eats about 40% of its width and truncates ("POCKET CHECK AT…"), not because the bar is small. Lean: input full-width, destination as a slim tappable line above it ("Adding to: Pocket check at the door"), placeholder "Find or add…", paste-to-split hinted in the zero-match line. **Top vs. bottom is still Scott's call** (see parking-lot OPEN DECISIONS).

---

## ✅ SHIPPED — 2026-10-08

### "While you were away" — the reel *(glass-verified on the phone)*

**One household reel with two entry points.** On the wall, an "Embers landed" tile that glows by heat and never autoplays. On the phone Board, a chip for the active profile. **Everyone sees everyone's beats**, Scott's call, for the FOMO and the whole-house feel. "New" is tracked per profile (Kin share devices) and per wall device.

- **The stage is a castle fireplace.** Painterly, ember-lit, with the avatar and the number standing *in* the fire, backlit by it. **Scott's call: the member stands in their own achievement.** A dark scrim keeps text legible at the hottest tiers.
- **THE FIRE IS THE EMBER HEAT DIAL.** It follows the bounty's tier: coals at the bottom, a roaring blaze at the top, rising and falling between beats. Coals at 10 and a blaze at 150 read instantly. **The fire means embers and nothing else.**
- **THE SCONCES ARE THE NON-EMBER CHANNEL.** A small idle flame on ember beats (Scott's default), and they ignite on a campaign completion while the fire holds steady. **A kid learns the grammar once: fire rose, someone earned; sconces lit, the hold won together.**
- **Campaign beat:** the campaign name is the hero, contributors beneath it, no ember count, plays after all ember beats and right before the finale. Sconces stay lit through the finale.
- **The finale:** total embers, each member in arrival order (never sorted by amount), and **"[Keeper] kept the hearth lit: N approvals,"** counting only approvals of *other* members' bounties. Self-approvals are excluded, verified on real data.
- **Pacing has hard minimums** after "too fast" came back twice: the fire settles over at least 1.5s, the count runs at least 1.5s, each beat holds at least 2s, and beats run roughly 6 to 8 seconds. Skip and tap-to-advance work throughout. Reduced motion is respected.
- **Caps:** 48 hours, 12 beats, so a cleared marker never dumps weeks of history.
- **Celebration only.** No denials, no misses, no rankings.

**What it took:** one framework prompt, then four art passes (dim modal → arched hall → fireplace → legibility), the sconce channel, and a campaign fix pass. **The art passes stopped when the remaining gap became an asset rather than a prompt.** Lovable said moving flames need looping video; painted fire is static. See the parking lot.

### Hero celebration clips *(migration + storage + glass-verified on the phone)*

**The family's avatars are alive.** SnowDad's golem cracks with lava, May smirks through a rush of heat, Cade's reaper raises his lantern, Mia's sprite bounces and twirls. Each is a 4-to-5-second generated clip.

- **How they're made (recipe v1):** fal.ai playground, Kling v3 **standard** (~$0.112/s, ~45 cents a clip), 4 seconds, the roster file as-is, **no end frame**, and a prompt that turns the avatar's baked-in ring into a **portal that burns away in the first second.** Hero description plus one celebration action plus style plus guardrails. ⚠️ **jAIne said the ring had to be cleaned out of the source first; Scott tested the prompt instead and it worked better.**
- **The library:** table `avatar_clips` keyed by **avatar id, kind and variant**, with a **status** (`approved` / `pending` / `rejected`), and a `hero-clips` bucket. **Clips belong to avatars, not people,** so any household that picks the golem gets the golem's clip.
- 🔒 **Writes are backend only.** The library is shared across every hold, so Lovable's first plan, "Keepers can upload," would have let a Keeper in any hold replace a clip every other hold sees. **Signed-in users read; insert, update and delete belong to `service_role` alone.** Policy report confirmed.
- **The fireplace is the screen.** The beat opens on the circle portrait; when the clip is ready it fades in over it inside the firebox opening, plays once from 0.3s and holds its last frame. Edges are feathered into the dark so no rectangle shows. Next member's clip preloads. No clip, a failed load, or reduced motion leaves the portrait exactly as before.
- **Not behind the fire, yet.** Each fire tier is one flat painted image, so nothing can sit behind its flames. **Living fire loops are what unlock that.**
- **The flare ring:** a gold pulse ring tied to the ember count-up flashed over the clips for a quarter second. The first fix relied on the browser noticing the clip was playing and failed on Scott's phone. **The second makes the portrait track the clip directly and switches its ring off for the whole beat.** Verified gone on the phone.

### The credit rule *(migration + verified)*

**The stop-clause fired: the database had no single "credited member" field.** A bounty records who claimed it and who it was assigned to. One bounty of 167 ("Weekly laundry," July 24) had both, Cade claimed and May assigned, and **ember totals counted those 10 embers for both of them.**

**Shipped: one shared definition of who earned a bounty, the claimer, with the assignee as fallback**, read by totals, Ranks, the reel and everything after. May's total went from 1,070 to 1,060; nobody's spendable balance changed. **The fallback never fires today:** every approve path records a claimer, so it exists only for a future screen or a hand edit. Scott kept it rather than adding a database guard.

- 🔵 **Keepers earn exactly as Kin do.** 137 of 167 approved bounties went to Keepers.

### `/welcome` beta form tightened *(Lovable-tested + glass-verified)*

- **Before today, any signed-in account could read, edit or delete the signup list.** All thirteen friends could have seen every stranger's email. **Now visitors and signed-in users can only insert**, tested as a visitor.
- **Duplicate emails** return the same success message as a first signup, so the form never reveals who is already on the list.
- **A honeypot** stops form-filling bots. It does not stop a bot posting straight to the backend; rate limiting is the next layer if spam appears.
- **The placeholder** is "The Ashford Hold," not the family surname.

### Two catch-up items from the 09-30 tail

- ✅ **THE HEARTH PANEL FIX RAN AND WORKED.** "Who's at the hearth" now adapts from one to eight members across one to four columns. Phone surfaces were audited: the Board scrolls, Ranks is a scrollable list, the Hub has no fixed-height assumption. ⚠️ **But see the avatar regression in PENDING.**
- ✅ **BACKUPS EXIST.** Two exports, stored on Scott's desktop. **Single location.** A cloud copy is the obvious second.

---

## ✅ WEEKLY RANKS AND THE WEEKLY RECAP *(built 10-08, verified 10-13)*

**The week runs Monday 00:00 to Sunday 23:59 in the household's timezone**, defined once in the database (`household_week_bounds`), never computed by screens. It runs with the caller's own permissions and returns only the caller's own household's week. **Ranks, the recap and the tiles all ask it.**

- **Weekly Ranks** is the default, with an "All time" toggle. On a Monday, until anyone earns, it shows last week's final standings labeled "Last week."
- **The weekly recap** is built on the reel framework: one beat per member who earned, in roster order, with their week's total, bounty count and biggest bounty; campaign beats with sconces; and a final screen where tapping a member opens their bounty list for the week.
- **Two fire scales:** member beats (under 20 coals, 20 to 59 low, 60 to 119 full, 120+ roaring) and the household finale (under 75, 75 to 149, 150 to 249, 250+). **Calibrated against real weekly totals**, after jAIne's guess that Keepers would roar every week turned out backwards.
- **Entry points:** a "Last week" tile on the wall and a "Last week's recap" chip on the phone, glowing until watched, replayable all week. Per-profile tracking via `weekly_recap_watched_at`.

**Verified Monday 10-13** on the wall with the family. See the VERIFIED section above.

---

## 🟠 NOTED — Mia shows zero embers in all four reported weeks

The recap celebrates only members who earned, so **Mia gets no beat and watches everyone else's.** That is the FOMO working as designed, and it is aimed at a young child. **Not a code problem: make sure she has bounties she can actually finish.** *10-13: Mia had +3 in the verified week, so she got a beat and the zero-earner question went untested. **Was that +3 real chores or clip testing?** Asked, not answered.*

## 🟠 NOTED — test data is counting in live totals (10-13)

**"test celebration +1" sits in Cade's real week** in the verified recap. Small now, a small permanent lie in all-time Ranks later. Joins the existing test-bounty cleanup (parking-lot Inbox) and should run **before** the beta, not in the pre-production sweep.

## 🟠 NOTED — a duplicate on Mia's Quick Add (10-13)

Mia's Quick Add shows **"Refill Pre-Workout +20"** and **"Pre-workout refill +10."** Two near-duplicates, and adult chores on a kid's quick bar. **Open question: is Quick Add household-wide by design?** If yes, the only finding is the duplicate. If it should be per-profile, it's a fix.

## 🟠 NOTED — audience is invisible on the Slate (10-14)

Scott could not tell whether any bounty was parents-only, because nothing on the Slate shows audience. **One grouped read answers it and also settles "is `kids-only` dead."** Whether Keeper boards should show a small badge is an open decision.

## 🟠 NOTED — the app went dark during Brazil

**Two consecutive weeks of zero approvals across the whole hold.** A family on vacation stops using a chore app. **Worth knowing before the beta: a week-two dip in a beta household may be a trip, not a churn.**

## 🟠 NOTED — Lists have no audience flag

Lists are hold-wide with no audience pattern. Known, deliberate for now.

## 🟠 NOTED — the rename sweep searched the wrong word

The 07-31 sweep searched "Parent" and "Kid" and missed four "adult" strings: the add-family PipSpark, the onboarding recap (×2), PipHelp's Kin topic, and the Vault's Kin empty state. **Located 10-12:** the copy inventory confirms all four and nothing else. The reachable Vault Kin empty state is in `KidCuratedVault`; the "Ask a Keeper" version in `RewardRow` is dead code behind an `isParent` guard.

## 🟠 NOTED — the copy inventory exists (10-12)

**A read-only recon of every user-facing string, about 1,050 across 34 screens and 15 shared components**, at app commit `a119f14`. **It lives in this repo at `docs/archive/copy-inventory.md`** (ARCHIVE in the manifest): evidence, not current truth; re-run the recon before trusting it against today's app. **The reel and weekly recap copy is not in it.** Findings beyond the "adult" strings:
- **Raw tier words leak past `TIER_LABEL`** on Quest detail, Quest Log and Create ("hot" where the Vault says "Hot," "legendary" where it says "Blazing").
- **Activity-line builders exist in four copies** (Briefing, NotificationBell, Hearth Log, Wall) and `relTime()` in six. Copy drift will follow.
- **Two debug routes are live:** `/hearth-log` (self-labeled temporary) and `/avatar-review` (a 20-name roster that matches nothing shipped).
- "PINs don't match" exists with and without a period; the only-a-Keeper-approves explainer is written four different ways.

---

## 🟡 PENDING VERIFY

*Cleared 10-13/14: the weekly recap, hero clips on the wall (Mia's edges included), the three-fix prompt, the thresholds + chips prompt, the Kin chip. See VERIFIED above.*

- 🟡 **A CONVERTED TEST COPY OF SNOWDAD'S CLIP.** Lovable made one to preview in its test browser. **Confirm it was not left in the production bucket.** A read, not a screen.
- 🟡 **Lovable's report on what re-broke the hearth avatars** (10-08) never came back. The avatars are fixed; the cause is unknown.
- 🟡 **REEL FIRE TRANSITIONS ON THE TABLET.** The recap replayed on the wall with no issues raised. **Not explicitly judged; one look the next time the reel plays.**
- 🅿️ **THE PARENTS-ONLY LEAK CHECK.** Parked until a parents-only bounty exists. The grouped audience read will say whether one does.
- 🟡 **Test or real: Mia's +3 in the verified week?** One-word answer from Scott.
- 🟡 **IS QUICK ADD HOUSEHOLD-WIDE BY DESIGN?** One-word answer from Scott; decides whether Mia's bar is a fix or just a duplicate.
- 🟡 **THE UNREQUESTED PACKAGE UPDATE.** Lovable applied a "routine security update" mid-session without being asked. **Which packages, which versions, and whether it went through bun and `bun.lock` were requested and never reported.** Re-run `bun audit` against the 08-02 baseline.
- ✅ **THE TIMEZONE HEAL — LOCKED 11-04** (decisions.md). The family used it in São Paulo and "today" was right, by Scott's recollection. **Reopens on any wrong "today" from a non-Pacific household.**
- 🟡 **notify.theemberhold.com VERIFIED in Lovable → More → Emails.** A dashboard look, no credits. When it shows verified, fire the bundled prompt.
- 🟡 **THE "DUNGEONS LINK TEST (TEMPORARY)" SECTION** is still at the bottom of the You tab (added 11-28). Remove it, ideally inside the bundled prompt.
- 🟡 **"2 CRITICAL FINDINGS" BANNER** in the Lovable project. **Unreviewed. Do not "Fix all."** Read the two findings first; a bulk auto-fix on a security surface breaks the auto-accept-off rule.
- 🟡 **THE PHONE BOARD'S CAMPAIGNS** · **THE `series_id` BACKFILL COUNT** · **🔴 THE THREE RENAME COMMITS (08-03)** · **THE WALL TABLET INSTALL** — *NOTED 11-04: not installed from Chrome proper; Scott suspects Android 14, jAIne suspects a vendor Chrome. Wall mode must keep working in a browser tab.*
- 🟡 **THE MONTHLY ROLL BRANCH.** September 1 and October 1 passed unobserved; last-done dates are the passive evidence.
- 🟡 **The wall's `logActivity` sits in `mutationFn`, not `onSuccess`.** One line.
- 🟡 `/create?recurring=true` direct-URL half · `Testing retired` stays retired · the ember progress trail · Phaeaz cold-account retest · min password length 6→8 · signup glass checks #2 and #3.
- 🅿️ **`/setup/intent`** — its parking trigger (Forge) can never fire. Needs a new disposition.

---

## ⬜ OPEN — the next work, in order

- 🟡 **THE EMAIL DOMAIN.** Critical path #1, mostly done 12-06. Left: verification, one bundled Lovable prompt (auth templates + Resend signup ping + remove the Dungeons test links), the six-provider test. **Dungeons needs its own email subdomain** (see parking-lot OPEN DECISIONS).
- ⬜ **THE PRIVACY POLICY.** Critical path #2.
- ⬜ **POSTHOG.** Critical path #3.
- ⬜ **THE TROPHY CARD.** LOCKED in principle. One saveable card per member per week, phone only, free. **The recap has verified, so it is unblocked.** 10-13: its natural home may be the tapped-member dashboard in the recap redesign. **Fold the two; don't build it twice.**
- ⬜ **LISTS: ONE INPUT.** The merged search-and-add bar (DRAFT). One bounded Lovable prompt, auto-accept ON. **Behind the email work.** Needs Scott's top-vs-bottom call first.
- ⬜ **THE GROUPED AUDIENCE READ.** Read-only Code work. Closes "is `kids-only` dead" and tells us whether any parents-only bounty exists.
- ⬜ **TEST DATA OUT OF LIVE TOTALS.** "test celebration +1" and the test bounties. **Before the beta.**
- ⬜ **BOUNTY CATEGORIES.** A category field on the bounty, carried on roll-forward, with AI pre-selection at creation. **The step the clip library and every future automation depend on.** See the parking lot.
- ⬜ **The profile dashboard.** Direction decided, design open. See the parking lot.
- ⬜ **The "adult" strings.** Four, located. A one-prompt Lovable fix; bundle it with the `TIER_LABEL` leak.
- ⬜ **🖊️ THE SCREEN COPY PASS.** Its input now exists: `docs/archive/copy-inventory.md`. **The reel and recap copy is not in it**, so inventory those first.
- ⬜ **Retire or fence `/hearth-log` and `/avatar-review`.** Both are reachable by URL.
- ⬜ **`logActivity` server-side.** Design settled 08-03.
- ⬜ **Vault favorites → per-profile persistence.**
- ⬜ **The grant-revoke verification probe.** Deferred twelve times now.
- ⬜ **Is `kids-only` a dead audience value?** One grouped read.
- ⬜ **Three test objects are user-visible.** `testing approve` minted 10 real embers to Mia.
- ⬜ The Briefing makes the same claim twice · `board.tsx:149`'s kicker · the wall has no audience badge.

---

## 🟢 SECURITY TRIAGE

*Verdict-level only. Mechanism lives in the Code session, never here.*

**Fixed and verified today:**
- ✅ **The shared clip library cannot be written by any hold.** `avatar_clips` and the `hero-clips` bucket are read-only to signed-in users; writes are `service_role` only. **A shared, cross-hold table with a role-only write check is a tenant-isolation hole by another name.**
- ✅ **`beta_signups` grants.** Signed-in users could read, update and delete the signup list. Now insert-only for visitors and signed-in users. Tested as a visitor.
- ✅ **The week function** runs with the caller's own permissions and takes no household argument. A draft that took a household id under definer rights, with a comment promising a check the code did not contain, was corrected before applying.
- ✅ **Both "mark watched" functions** check that the profile belongs to the caller's household, not that the profile equals the signed-in user. Kin have no accounts.

**Settled by the own-session fork (08-03):** adult PIN lock not tied to permission checks · redemption on behalf of another member (`wall_request_redemption`, permanent design).
- ⬜ **Kin read `adults_only` reward names and costs** and **`parents_only` quest details** — mark ignored, action pending.

**Marked ignored, reasoning on record:** public SECURITY DEFINER execute (lint 0028/0029) · forged shared activity-log entries (`actor_label`) · system flags readable by any authenticated user.

**Accepted with a condition:** 🔵 **`public.system_flags`** — narrow the read policy before the first non-public or non-boolean flag lands. A Gate C precondition.

**Real, open:**
- ⬜ **THE "2 CRITICAL FINDINGS" BANNER (seen 12-06).** Unreviewed. Read before acting; never "Fix all" blind.
- ⬜ **TWO NEW THIRD PARTIES FOR THE PRIVACY POLICY:** Resend and Lovable Emails now handle email. Both get named next to `flock.js` (and fal.ai once it's automated).
- 🔵 **DNS control moved to Cloudflare (12-06).** Domain verification was done by hand everywhere: Google, Resend and Lovable all offered OAuth through Entri to edit Cloudflare, and all three were declined. **No third party holds write access to the zone.**
- ⬜ **🔴 THE SERVICE WORKER IS A SECURITY SURFACE.** It caches nothing. **Future caching must never cache a response carrying an Authorization header.**
- ⬜ **fal.ai is a new third party.** Today it only receives illustrated avatar images and prompts, by hand. **When generation is automated, the API key lives server-side only, the callback is verified, and fal is named in the privacy policy beside `flock.js`.** No names, no photos of anyone, ever.
- ⬜ **`beta_signups` has no rate limit.** The honeypot stops form bots, not direct posts. Fine at this scale.
- ⬜ **`supabase_admin` default-privilege residual** — platform-scoped.
- ⬜ **`flock.js`** — must be named in the beta privacy policy.

**Earlier fixed and verified:** `quests.approved_by` validation · `mark_first_run_complete` scoping · redemption approve/deny attribution · public/anon SECURITY DEFINER execute · `anon` CRUD across all tables. **Disproved:** PIN plaintext in `localStorage` · "Forgot PIN" takeover · join-code → admin.

---

## 🧰 THE TOOLCHAIN

- **BUN IS THE PACKAGE MANAGER. NEVER npm OR yarn.** ⚠️ **Lovable changed dependencies unasked on 10-08.** "No dependency changes without asking" is now standard in every brief.
- 🔵 **`bun audit` baseline 2026-08-02:** ten findings, all dev-tree. **Re-run now; dependencies changed.**
- 🔵 **The 47 TanStack typecheck errors** are real, one class, deliberately not fixed.
- **`routeTree.gen.ts` drift is live.** **`query_quest.mjs` remains untracked.**

---

## 🔵 THE BUILD MODEL

- **A VENDOR BUTTON CAN FIRE AN AGENT RUN. (NEW — 12-06.)** "I've added these records" in Lovable's email setup sent a chat message to the agent with no warning. **Before clicking through a Lovable setup flow, assume it may spend credits.**
- **A SELF-SENT TEST PROVES NOTHING. (NEW — 12-06.)** Mail from the hub to its own alias lands in Sent only. **Test mail routing from an outside account.**
- **READ THE PLATFORM'S DOCS BEFORE THE PLATFORM'S SETTINGS PAGE. (NEW — 12-06.)** The plan assumed Resend could carry auth email; on Lovable Cloud it can't. One search changed the architecture before any wrong wiring went in.
- **A LAZY-LOADED PAGE CAN READ AS ABSENT. (NEW — 12-06.)** jAIne said the `hello` alias wasn't saved because the section hadn't loaded yet; Scott's screenshot showed it. **"Not found" on a dynamic page is a hypothesis.**

- **A CLOSE-OUT THAT IS NEVER COMMITTED IS A CLOSE-OUT THAT NEVER HAPPENED. (Third time — 10-12.)** The 10-12 status file was written and delivered and never pushed. Then 10-14 never closed at all. **Every session open already checks status against the repo; that check caught this one. Keep running it.**
- **A VERIFY ASK IS LITERAL STEPS. (NEW — 10-13.)** Scott asked twice, "what am I checking?" "Confirm the leak check" is intent; "tap the chip, watch the reel, is any bounty one Mia couldn't see?" is a check. **Write verify asks as numbered taps with a pass line.**
- **CONSISTENCY ACROSS SCREENS BEATS THE LOCAL OPTIMUM. (NEW — 10-14, Scott's call.)** jAIne argued small lists don't need search. Scott: a gesture that works on one list and disappears on the next is a re-learning moment. **Judge a control by the habit it trains, not by the one screen it sits on.**
- **RUN THE CHEAP EXPERIMENT BEFORE WINNING THE ARGUMENT. (NEW — 10-08.)** jAIne said a video model could not remove the baked-in ring and the source had to be cleaned by hand. Scott spent 45 cents testing a prompt instead, and the portal burn became the recipe. **When a test costs less than the debate, run the test.**
- **A SHARED TABLE NEEDS A HOUSEHOLD-AWARE WRITE RULE, OR NO CLIENT WRITES AT ALL. (NEW — 10-08.)** "Keepers can write" sounds scoped and is not: a role is not a hold. **For cross-hold data, writes go through the backend only.**
- **A FIX THAT DEPENDS ON THE BROWSER NOTICING IS A GUESS. (NEW — 10-08.)** The first ring fix waited on a playback signal Scott's phone never sent. The second made the component track the clip directly. **Fix the mechanism, not the instance, again.**
- **AUTO-ACCEPT RUNS ON BY DEFAULT, SO SAFETY LIVES IN THE BRIEF. (NEW — 10-08.)** Scott rarely turns it off, and canon kept writing a rule nobody follows. **Every stop-clause and "show the plan before applying" line does the work the toggle was supposed to do. Every prompt that touches the database says so in its first line.**
- **A STOP-CLAUSE IS WORTH MORE THAN A CORRECT INSTRUCTION. (Fifth fire, fifth time right, 10-08.)** "Stop if the credited member cannot be determined" found two people recorded on one bounty and turned a reel into a shared earnings definition.
- **BRIEF THE FRAMEWORK, NOT THE ANIMATION. (NEW — 10-08.)** v1 shipped a plain reel on purpose, and every art pass slotted in without touching the queue. The campaign beat proved the framework was generic.
- **"TOO FAST" NEEDS NUMBERS. (NEW — 10-08.)** Loose pacing language failed twice. Minimum durations in seconds fixed it in one pass. **Visuals stay loose; timing does not.**
- **A STATIC ASSET CANNOT BE PROMPTED INTO MOTION. (NEW — 10-08.)** Lovable said moving flames need video. **When the remaining gap is an asset, stop prompting. Assets are Scott's lane.**
- **ASK FOR THE DATA BEFORE SETTING A THRESHOLD. (NEW — 10-08.)** jAIne guessed Keepers would roar every week; the four-week report showed the opposite. A one-line report request beat the reasoning.
- **TESTED ON THE GLASS BEATS REASONED FROM A DOC. (Reinforced twice, 10-08.)** jAIne designed a "restore from done" path for Lists search; Scott's screenshot showed search already includes done items and unchecking is one tap. **jAIne moved the avatar out of the fire; Scott kept it in, and it reads better.**
- **THE CLOSE-OUT IS NOT THE END OF THE CHAT. (Reinforced 10-08.)** The 09-30 close-out was written mid-chat and the chat kept going. **Second time.** Any work after a close-out needs its own close-out. **And a close-out that is never committed is the same failure: twice in a row, the docs were written and not pushed.**
- **A LAYOUT THAT ASSUMES A HEADCOUNT IS A STRANGER BUG.** Test every whole-household surface at one member and at eight.
- **NAME THE SURFACE, NOT THE FEATURE.** · **A GESTURE IS A CLAIM ABOUT WHO IS TOUCHING THE SCREEN.** · **WHEN A FEATURE CANNOT BE BUILT, ASK WHAT IS MISSING FROM THE MODEL.** · **ROUTING AROUND A FEATURE IS A FINDING.**
- **ASK THE USER BEFORE BELIEVING THE DOC.** · **A RENAME IS AN INVENTORY PROBLEM**, synonyms included. · **A DECISION CAN DISSOLVE AN ITEM.** · **WHEN A VERIFY FLIPS, SWEEP EVERY PLACE THE OLD STATE IS ASSERTED.**
- **A CLAIM ABOUT CODE IS NOT VERIFIED BY THE AGENT'S SUMMARY OF IT.** Lovable said the reel chip was Kin-only; a screenshot from the same morning said otherwise.
- **A PLAN ITERATION COSTS A CREDIT.** Review once; approve-with-changes in a single reply.
- **NO EM DASHES IN USER-FACING COPY OR IN BRIEFS HANDED DOWNSTREAM.**
- **ANSWER THE QUESTION ACTUALLY ASKED.** · **LENGTH IS A DEFECT WHEN IT OUTRUNS THE READER.** · **A STATUS DOC THAT SHOUTS TRAINS THE READER TO SKIM.**
- **TWO CANON DOCS CAN CONTRADICT EACH OTHER.** Shipped behavior wins.
- **NEVER-WORKED AND BROKE LOOK IDENTICAL FROM THE GLASS.** · **BRIEF THE RECON TO DISPROVE.**
- **FIX THE MECHANISM, NOT THE INSTANCE.** · **DECOMPOSE BEFORE YOU PROMOTE.** The reel, the campaign beat and the weekly recap all decomposed to the same framework.
- **AN ADULT PROFILE ID IS NOT ALWAYS A USER ID.** The defining bug class. Checked again today, in two new functions.
- **RLS AND GRANTS ARE TWO GATES, NOT ONE.** Today's `beta_signups` finding was a grant, not a policy.
- **Fetch the canon before producing anything.** Docs live under `docs/`.
- **Model routing:** Haiku (mechanical) · Sonnet (build, diagnosis) · **Opus (tenant-isolation audit, and the jAIne seat).**

---

## ✅ EARLIER — SHIPPED (compressed; git owns the detail)

- **2026-12-06** — the email domain session. DNS to Cloudflare, receiving via Workspace alias domain, Resend verified, Lovable Emails set up for auth (verifying). jAIne drove the dashboards. Status reconciled with the 11-04 decisions.
- **2026-10-17** — the catch-up close. Folded the uncommitted 10-12 close and the never-closed 10-14 pass into canon.
- **2026-10-13/14** — the screen-validation pass. Weekly recap verified with the family (May approved); chips on every Board; thresholds; hero clips on the wall; wall tile replay; Lists add. Lists one-input redesign DRAFT. Recap-as-ceremony parked.
- **2026-10-12** — the open-only session. Charter move to `session-protocol.md`, LOCKED same day. Copy inventory found and archived.
- **2026-10-08** — the hearth session. The "While you were away" reel on a fireplace stage, fire as the ember heat dial and sconces as the non-ember channel; campaign beat; the hearth line. One shared earned-by definition after a stop-clause found a double-counted bounty. Weekly Ranks and the weekly recap built on a database-defined Monday week. `/welcome` form tightened, closing signed-in read access to signups. **Evening: the four family heroes became generated video clips on fal.ai (Kling v3 standard) playing inside the fireplace, from a shared clip library writable only by the backend.** Bounty categories set from 90 days of data. Logged the 09-30 tail: hearth panel fixed, backups exist.
- **2026-09-25** — the catch-up session. Android install verified on a real Pixel; service worker LOCKED. Lists collapse, section counts, left-align and two-line wrap. `/welcome` built.
- **2026-09-11** — the momentum session. Forge declined; Gate E ahead of Gate C. Wall campaign rolodex. `series_id` lineage and last-done. Lists paste-to-split.
- **2026-08-03** — the decision session. Own-session fork LOCKED. Keeper and Kin shipped.
- **2026-08-02** — the assessment session. `quests.approved_by` validated server-side; bun installed.
- **2026-08-01** — service worker shipped; first-run marker fixed; August 1 roll-forward passed.
- **2026-07-31** — Vault kid-redemption fixed via the wall RPC.
- **2026-07-30** — the Slate and the Ledger; same-row roll-forward; `retired_at`.
- **2026-07-29 → 07-26** — master-spec fold; first-run; install tutorial; `families.timezone`; table grants closed; signup rebuilt.
- **2026-07-25 → 07-19** — the constitution restructure; the date seam; **P4×L8 tenant-isolation audit RUN, BREACHED, FIXED, VERIFIED.**
- **2026-07-16 → 06-26** — roster fixes, admit-on-approval, Claude Code as a build lane, avatar roster, XP killed, Vault rails, Lists v1, Campaigns, Calendar, PIN, Quest Log.
