# Bequest — what I would do next, in priority order

Written after the final audit. Items marked **measured** come from test or audit
output, not impression. Items marked *opinion* are my judgement and you may
disagree — they are the ones worth arguing about.

Current state: 533 events, 376 tests, 26 modules, 794 KB, no known integrity
problems, a life simulates in about 60 ms on a laptop runner.

**P0 is clear**, and three P1 items with it. All are covered by tests.

---

## P0 — Before anyone else plays it ✅

Things that actively mislead or block a player.

| # | Item | Why | Effort |
|---|---|---|---|
| 1 | ~~**Onboarding beyond one card**~~ — **done** | A new player lands on six tabs, hubs, actions, bills and paths with a single how-to card at age 0. The systems are now deep enough that the first five minutes decide whether anyone continues. *opinion, but strongly held* | M |
| 2 | ~~**14 events never fire**~~ — **done, and held by a ratchet** | Gated on owning a phone, a car, a child or a business. Reachable in principle, invisible to most players. A scripted player who buys those things over 80 seeded lives fires 521 of 533 events, and the suite now fails if fewer than 505 ever fire. The residual 12 are rare by design and listed in the test. | S |
| 3 | ~~**37 of 73 jobs rarely reached**~~ — **done** | The trades and hospitality ladders in particular. The experience ladder gates them too tightly, so two thirds of the career content is dead for most lives. | M |
| 4 | ~~**Life tab is crowded again**~~ — **done** | School card, path card, bills warning, move-out nudge, family strip, news, story. Exactly the clutter you flagged, creeping back. Needs a rule about how many cards may show at once. *opinion* | S |
| 5 | ~~**Hard and Brutal put 100% of lives into arrears**~~ — **done** | Correct in spirit, but when *every* run ends the same way it stops being a difficulty and becomes a scripted outcome. | M |

### What items 1 and 5 turned into

**Onboarding (1).** A six-pane opening that explains the loop before the
first year, then one tip at the moment each system first matters — actions at
5, stats at 9, school at 11, people at 13, work at 16, bills at 18, paths when
you join one. One tip on screen at a time, in its own slot so it does not
compete with the three optional cards. Tips are stored per install, not per
life, so a second life is not taught again, and a tip whose moment has passed
retires unread rather than surfacing late. The whole thing replays from
More › Stats › How to play.

**Reachability (2).** The events that never fired were gated on things a robot
never buys. The fix was not to lower the gates but to make the robot live a
real life: a phone at fourteen, driving lessons at sixteen, a first car, a
first home, a partner, children, a business. Over 80 seeded lives that player
fires 521 of the 533 events, up from 519 in 220 unseeded ones, and the twelve
that stay dark are the genuinely rare ones: a car crash between sixteen and
nineteen, a century of life, a last word at eighty five, crypto movements the
player has to own crypto to see. `pwa/tests/suite.js` now asserts the floor
across those 80 lives, so a season of content cannot die silently. The ratchet
costs about fifty seconds, which is the price of the claim being true.

**Arrears (5).** The measured claim was right but the diagnosis was
incomplete. A player who paid every bill they could afford *still* ended in
arrears 74% of the time on Hard, so this was never only about the robot not
clicking the button. Three things were wrong and all three are fixed:

- *No grace.* An unpaid bill became a debt at the next year-turn. It now
  becomes a **final notice** — a late fee, a small credit hit and a loud
  warning — and only becomes arrears if it is still unpaid a year later.
- *No way out.* Arrears compounded at 8% a year forever. Interest now runs
  only on a debt you paid **nothing** towards; you can agree a **repayment
  plan** that freezes it; and a debt nobody can collect is written off at
  enforcement — rock bottom and ruined credit, but not a life sentence.
- *No lever.* "You pay your own bills" was a difficulty setting that hid the
  only control. A **direct debit** can now be arranged on any difficulty. On
  Hard and Brutal it is off by default, must be set up deliberately, and
  *bounces* if the account is short on the day. The skill being tested is
  keeping a balance, not remembering to tap a button every year. It is
  offered once, in-game, the first time a bill falls due.

Measured over 200 lives per cell, before → after:

| Player | Difficulty | Ended in arrears | Average peak debt |
|---|---|---|---|
| Never opens the Money tab | Hard | 99% → **50%** | $777,710 → **$17,850** |
| Never opens the Money tab | Brutal | 96% → **59%** | $551,449 → **$16,550** |
| Pays what they can afford | Hard | 74% → **10%** | $129,457 → **$4,411** |
| Pays what they can afford | Brutal | 77% → **22%** | $130,436 → **$6,072** |

Recovery went from essentially impossible to ordinary: 45% of Hard lives that
fall into arrears now climb back out of them. Arrears on Hard still hurt, and
a player who ignores money entirely still usually drowns — which is the point
of the difficulty. It is no longer the *only* ending.

## P1 — The core experience

The things that would most improve a session.

| # | Item | Why | Effort |
|---|---|---|---|
| 6 | ~~**Sound and haptics**~~ — **done** | Every tap is silent. A year turning, a promotion, a death — none of them land. This is the single biggest "feels like a real app" gap. *opinion* | M |
| 7 | ~~**Close the agency gap: 41% vs ReLife's 55%**~~ — **done, now 53-55%** | More branching forks that change a life's direction rather than its statistics. This is the one metric where we still lose. | L |
| 8 | ~~**A proper death and legacy screen**~~ — **done** | The current one is a stat dump. It should read like an obituary — the shape of the life, the people left behind, what was inherited. It is the emotional payoff of the whole game. *opinion* | M |
| 9 | ~~**Year-summary pacing**~~ — **done, 3.87 sheets a year** | Popups still arrive in a queue: birthday, notices, two events, an achievement. Consider one scrollable "this year" sheet instead of four dismissals. *opinion* | M |
| 10 | **Notifications** | "Your character is waiting" brings people back. Needs the native layer, so it belongs after the APK. | S |

### What item 15 turned into

`health.js`. Treating something was one button: pay, it becomes managed,
done. The country you lived in changed the price and nothing else, which
made a strong public health service pure upside. That is not what living
under one is like, and the data already knew: `country().med` is 0.25 in the
United Kingdom and 1.6 in the United States.

The missing half of that number is time. A low multiplier means the state is
paying, which means you wait; a high one means you are paying, which means
you are seen on Thursday. So the 32 countries now sort into three systems —
25 public, 6 mixed, 1 private — and each one is a different bargain:

| | cost | wait |
|---|---|---|
| the health service | free | one to four years, less if it is serious |
| a mixed system | partly covered | up to two years |
| a private system | all of it | none |

With, on top: a **specialist**, who roughly doubles the chance of beating a
condition rather than managing it; **rehabilitation**, which is dull, takes
two years and is the difference between recovering and coping; and the
option to **pay your way off the waiting list**, which is the decision the
whole thing exists to offer.

Median lifespan comes out at 70 in a public country against 68 in the
private one — free care against fast care, and neither obviously better,
which is the right answer.

### What item 13 turned into

`invest.js`. There was one investment in the game: crypto, whose price moved
by up to forty per cent a year on a coin flip. Savings paid 2.5%. Investing
was a single lever and the only decision was how hard to pull it.

Six asset classes, and the reason for six is that they do not move together.
Each year the market has a mood; every asset responds to it by its own beta
and then adds noise of its own. Gold's beta is negative, so it is the only
thing that rises in a bad year, and bonds barely notice one.

Measured over 30 years and 2,000 runs, £60,000 invested:

| | median | bad case (10th) | ended down |
|---|---|---|---|
| all in shares | 6.0%/yr | 0.8%/yr | 7% |
| all in an index fund | 5.6%/yr | 2.0%/yr | 2% |
| **spread across all six** | **5.3%/yr** | **2.3%/yr** | **0%** |
| all in bonds | 3.0%/yr | 2.6%/yr | 0% |
| all in gold | 2.2%/yr | 0.7%/yr | 3% |

Nothing in the code says "diversification is good". It falls out of the betas,
which is the only way a lesson like that is worth having in a game. Gold on
its own is a poor investment and a good hedge, and the table shows both.

The portfolio screen reports how spread out the money is as a single number,
because that is the thing a player cannot work out at a glance and the thing
that decides how the bad years feel.

### What item 16 turned into

Twenty-eight events with a room in them: Christmas, a funeral, a wedding, the
will being read out, three siblings deciding what to do about a parent, two of
your children who have stopped speaking.

**They were impossible until a bug was fixed.** An event's title, its text, its
choice labels and its outcome are four separate `tok()` calls, and each one
re-rolled every token independently. With three children, the title and the
outcome named a **different child 62% of the time** — and nothing could ever
name two people at once, because `{child}` twice in one scene was a coin flip.

There is now a cast, resolved once when the event is drawn and carried on the
queued popup, so all four reads agree. That also made new tokens possible:
`{child2}`, `{sibling2}`, `{kids}`, `{family}`, `{origin}`. An event can say
"{child} and {child2} have not spoken since the summer" and mean it.

`gathering`, `children2` and `siblings2` requirements were added so an event
that needs three people in a room can ask for three people, and `g` joined the
theme list, so some lives are full of family occasions and others are not.

The suite caught seven problems in one run, which is the best argument for it
in this document: two hardcoded registries that had fallen behind the engine
(the token list and the requirement-key list), a gate-satisfier that could not
build a family, a requirement regex that could not see the digit in
`siblings2` and so reported it as never read, a stray `rel_all` typo, an
opening pronoun, and the fork ratchet catching 25 new events diluting agency
again.

### What item 14 turned into

`court.js`. Being caught was one line of arithmetic: a roll decided whether
you were caught and a second decided how many years. Now it is

    charged -> how do you plead -> who represents you -> verdict -> appeal

and the decisions trade against each other. Pleading guilty takes 45% off and
gives up any chance of walking. Fighting costs money and, if you lose, costs
you the discount too. Counsel runs from the duty solicitor (free) to a silk
(£26,000), and it is expensive exactly when you can least afford it.

Measured over 400 cases at a six-year starting point:

| | strong evidence | thin evidence |
|---|---|---|
| plead guilty, duty solicitor | **3.0 years** | 3.0 years |
| fight it, duty solicitor | 5.0 years, 17% walk | **2.8 years, 54% walk** |
| fight it, a silk | 2.6 years, 48% walk | 1.0 years, 80% walk |

So the plea is a real decision that flips on the evidence and on what you can
pay, which is the point.

Three things worth recording:

- **The whole flow is queued, never `confirmDo()`.** A case can open from
  inside `ageUp()`, and draining the queue from in there re-enters the year.
- **A case interrupted by closing the game is re-queued on load**, and dying
  discontinues it. An unresolved `S.legalCase` would otherwise block the next
  charge forever.
- **The headless harness plays cases out** rather than dropping them. Without
  that, nobody in a simulated life would ever go to prison, and every balance
  and agency measurement in the repo would have quietly drifted.

Four bugs found on the way, three of them in tests that had never really been
exercised: the plea screen kept its own copy of the sentencing discount and
advertised four years where the court gave three; a negative balance would
have *paid* you to hire a solicitor; `a relevant degree helps you get hired`
compared two independently drawn sets of random lives and so measured mostly
noise (held steady, it is 94% against 75%); and `rare events are rare` sampled
25 lives against a ceiling it crossed one run in nineteen by chance.

### What item 12 turned into

`school.js`. Ages eleven to eighteen resolved to one number, `S.gpa`, which
drifted up from smarts and discipline and decided exactly one thing: whether a
university would take you.

Twelve subjects now have their own grades, driven by an aptitude rolled at
birth, by discipline, and by whether you kept the subject at fourteen. `S.gpa`
survives — the rest of the game reads it — but it is now the average of what
you are actually studying rather than a number of its own.

**The find: every degree in the game was unreachable.** `S.degree` was read in
six places and assigned in none. Enrolling at university bought you three
smarts a year and an education level; the twelve degrees in `social.js`, their
skill packages, and the 12% pay premium for working in your degree's field
were all dead code. You now choose what to read when you enrol, and your
subjects decide what is on the list. There is a test whose only job is to stop
that regressing.

What makes eleven to eighteen matter now:

- **A degree needs a subject you carried past fourteen**, at 60 or better.
  Drop science and medicine, psychology and sports science close behind you,
  however clever you turn out to be later.
- **Leaving school converts grades into skills** — a 90 in Design and
  Technology is worth real handiness — so the subjects feed careers directly
  even if you never go to university.
- **Studying is aimed at a subject** rather than at a general grade.

One thing that needed rethinking. The first model added a little to each
subject every year; over seven years everybody became a straight-A student in
everything and no degree was ever closed to anyone. Grades now converge on a
ceiling set by ability and effort, so time stops being the deciding factor.
Measured over 300 lives with no deliberate study: core grades run 53 at the
tenth percentile to 82 at the ninetieth, and a quarter of them fall below the
bar.

### What item 11 turned into

**324 → 533 events.** The target was 500 and the distribution mattered more
than the number.

The theme system picks four themes a life leans towards and three it leans
away from, weighting events by the prefix of their id. Fourteen themes were
leanable and half of them were empty:

| theme | before | after |
|---|---|---|
| business | **2** | 24 |
| fame | **4** | 21 |
| school | 7 | 22 |
| money | 7 | 24 |
| work | 12 | 29 |
| people / the ordinary week | 8 / 12 | 20 / 24 |

A life that leaned towards business got a doubled weight on two events. That
is not a theme, it is a promise the engine could not keep. Filling those was
both the volume target and the fix.

**Volume cost agency, and that had to be paid back.** 182 mostly-ordinary
events pushed the share of events containing a real fork from 21.9% to 19.0%,
and measured agency fell from 53% to 49.5%. The ratchet test caught the first;
the second only showed up because it was measured. The answer was not to
hand-tune a hundred weights but to state the rule: **a year should more often
hand you a decision than a nudge.** Events are tagged at load and weighted up.

The subtlety that took three attempts: boosting *all* forks shortened every
life in the game, because illness is a fork. Weighting illness up put median
lifespan at 58 and the suite refused it. Splitting the tag in two — `fork` for
the content ratchet, `pathFork` for the frequency bonus, with illness in the
first and not the second — was better on both axes at once: **agency 54%,
median lifespan 66.**

Where it leaves the original complaint:

- a life now draws on **~100 events**, from a library it takes **eight lives**
  to see two thirds of, against six before
- events available at any given age rose across the board, and the empty
  stretch after seventy is no longer empty
- median lifespan 72 against ReLife's 76, measured by `research/compare.js`
  over 100 lives

### What item 7 turned into

The gap was diagnosed before anything was written. `measureAgency` scores nine
dimensions; broken down per dimension, the answer was obvious:

| dimension | diverged before | after |
|---|---|---|
| net worth / career field | 86% / 85% | 85% / 84% |
| reputation | 72% | 47% |
| years jailed | 44% | 66% |
| crimes | 21% | **62%** |
| education | 29% | **46%** |
| children | 9% | **38%** |
| age at death | 26% | 29% |
| happiness | 16% | 18% |

**80% of the 326 events were pure statistic adjustments.** Only three events in
the entire game ever forked on whether you had a child, and nothing forked at
all after seventy. So: 53 new events that change a life's direction — whether
there are children, whether there is any more education, whether crime catches
up with you, what the body does, and the last third of a life, where there had
been nothing.

**Agency: 43% → 53%** measured over 200 lives; `research/compare.js`, which
samples 60, reports **55%**. Take the conservative figure. Events with a real
fork went from 13.5% to 21.9% of the content.

Four things this turned up that were not the job:

- **`research/compare.js` did not run.** The tool that produced the 41% in this
  document crashed on `EGG_UNLOCKS is not defined` — its module list was
  missing seven files. Fixed.
- **Two events had `promoPenalty` nested inside `e:{}`** instead of beside it,
  so the choice that was supposed to cost you a promotion silently did nothing.
- **The theme system is the id prefix.** Putting all the new events under one
  prefix would have made every fork rise and fall together, and would have
  quietly hijacked the `f_` (fame) theme. They are spread by subject, which
  also fills themes that were nearly empty: crime had 5 events, health 6.
- **A near-miss on balance.** The first draft granted fatal illnesses outright
  and pushed median lifespan from 67 down to 53 — the suite caught it. Ignoring
  a lump should *risk* cancer, not guarantee it, so there is now a
  `conditionRisk` hook. That is better design and better prose: most of the
  time, nothing comes of it, which is exactly why people ignore lumps.

Five new tests guard the content itself: every hook an event uses must be one
the engine implements, every id it names must exist, no two events may share an
id, every stated requirement must be satisfiable, and a fifth is a ratchet on
the share of events that fork. Between them they caught four dead hooks, three
duplicate ids and two crashes waiting to happen.

### The economy had no sink

Found by chasing the wealth gap the corrected table exposed. A median life
earned $78,000 at peak, worked 42 years, and died holding **$1,768,274 in
cash**: not property, not investments, not a business, all of which were
$0 at the median. Money that had piled up rather than been decided.

The cause was that nothing scaled. Housing, food and subscriptions are
fixed tiers, so outgoings sat flat near $11,000 while income climbed past
$50,000:

| band | income | spend | surplus | bills as share of income |
|---|---|---|---|---|
| 18-29 | $11,454 | $6,783 | $4,671 | 22% |
| 45-59 | $51,931 | $11,947 | **$39,984** | **8%** |

The sink is the true one. **You earn more and you spend more, mostly
without choosing to.** A cost of living creeps towards a share of what you
earn, quickly upwards and slowly down, and you can spend a year
deliberately pulling it back. It is charged against what you actually have
rather than billed, because nobody runs up arrears on a lifestyle: they
quietly stop affording it.

After: surplus at 45-59 fell from $39,984 to about $11,000, and spending
now follows income instead of ignoring it.

**Two things this turned up on the way.**

`applyEff()` moved money without ever writing it to the ledger, so every
pound an event gave or took was invisible. The budget bar on the year sheet
was wrong, and nothing downstream could see the money at all. Once ledgered,
event money turned out to be **more than half of all income before thirty**.

The first version of the lever did nothing. Discipline changed only how
*fast* living converged on its target, and over fifty years everybody
arrives, so it was a lever on the speed of an inevitability. It now moves
the target itself, and cutting back is a lasting intent that lapses rather
than a one-year saving that creep undoes by the spring.

**What is not fixed.** Median peak wealth is still well above the field.
The structural fault is gone and is held by tests, but the absolute figure
is dominated by windfalls, which a cost of living does not touch. Tuning
further ran into noise: raising the share of income spent made the median
*rise*, which is a sampling artefact of a heavy-tailed distribution rather
than a result. That wants a decision about what Bequest wants a life to be
worth, not more tuning against a noisy number.

### The mid-game sag was not real

The comparison table reported a mid-game density of **0.77** for Bequest
against 0.99 for all three competitors: the years from thirty to
fifty-five looked measurably emptier than the rest of a life. It was the
only metric where Bequest was clearly worst, and no roadmap item covered
it, so it looked like the obvious next job.

Measured directly in the engine, the ratio is **0.98**. Events fired per
year is flat across every age band, from 1.38 to 1.50.

The difference is that `research/compare.js` plays the year, and the way it
played was to pick an action **uniformly at random** from a list that
contains fourteen crimes. That simulated player committed **18 felonies a
life** and spent **over half of every adult decade in prison**. Prison
years draw no events, by design. The competitor models do not simulate
prison at all, which is why only Bequest showed a sag.

Traced by elimination rather than guessed at: the eligible pool is
*largest* at 30-55 (167 events), cooldowns suppress only 6% there, and
nothing at all was lost between drawing an event and showing it. The loss
was entirely at draw time, and `pickEvents` returns nothing while you are
inside.

With a plausible player, who commits the occasional crime rather than one
every other year, three headline numbers change:

| | uniform random | a plausible player | competitors |
|---|---|---|---|
| Mid-game density | 0.77 | **0.99** | 0.99 |
| Empty years | 30% | **2%** | 14 to 37% |
| Events per year | 1.02 | **1.41** | 0.63 to 1.24 |
| Agency | 51% | **55%** | 34 to 55% |

`compare.js` now prints the simulated player's crime rate and refuses to
be believed above six a life, because every Bequest figure in that table
is only as good as the robot that produced it.

**Two things this leaves open, honestly.** Empty years at 2% may now be
too *few*: a life where something happens every single year has no quiet
in it, and BitLife sits at 14%. And median peak wealth of $1.87m against
ReLife's $651k is a real gap that nobody has justified. Both are
balance questions, and both are now measured rather than hidden behind a
broken harness.

### What item 9 turned into

Measured before anything was written, because "four dismissals" was a guess
and the real number was worth knowing:

| | before | after |
|---|---|---|
| sheets per year | 4.80 | **3.86** |
| years costing four or more | 95% | **42%** |
| passive taps, no decision in them | 3.37 | 2.42 |
| actual decisions per year | 1.43 | 1.45 |

Re-measured on 2026-10-04 by `research/pacing.js`, over 2,900 years played by
the scripted player: **3.87 sheets a year**, which reproduces the 3.86 above to
within sampling. The same instrument reports 2.85 decisions and 1.02 taps a
year inside the year tick, and 98% of years costing four or more sheets, so the
42% above was counted more narrowly and is not reproducible; the reproducible
pair is 3.87 sheets a year at 98% of years costing four or more. The 4.80 it
improved on was measured by a tool that was never committed, so it is a memory
rather than a measurement.

Seventy per cent of every tap was passive. Three changes:

- **The birthday and the year's news are one sheet.** The birthday was its
  own dismissal, shown before the news it belonged to, so a quiet year cost
  two taps and a busy one three. Now the stage, the headline, the budget bar
  and the bucketed news arrive together and scroll.
- **A choice and its outcome are one sheet.** `pickChoice()` used to hide
  the modal and then `resolveChoice()` opened a new one, so every event was
  a close and a reopen. The outcome now swaps into the sheet that is already
  open. Same number of taps, one continuous moment instead of a flash.
- **`drain()` closes the sheet when the queue empties.** Callers used to
  hide it themselves and drain afterwards, which is why the outcome could
  not simply replace the event: a choice that produced no lines at all would
  have stranded the event on screen forever.

Two tests were wrong rather than the code. One pinned the exact spelling of
a check in `popupCue`, which is precisely what hard rule 5 forbids, and
broke the moment the birthday moved. The other counted disability
violations *per year* rather than per life, so one rare coincidence was
reported as nineteen and read like a systemic fault; measured properly it
is 0 in 300 lives.

### What item 8 turned into

`eulogy.js`, a generator that writes the dead person's obituary from the save,
and a rebuilt death screen that leads with it.

Four or five paragraphs, assembled from what actually happened: where they were
born and what that was worth, what they did for the years they worked, who is
left and who went first, what the estate came to and who gets it, and a closing
line. Then "the years that turned it" — the six log entries that mattered — the
ribbons, and the eggs. **The thirteen stat cells are still there, behind a "The
numbers" toggle.** Nothing was deleted; it was demoted.

Three things this needed that were not obvious:

- **The obituary has to be deterministic per save.** The screen re-renders every
  time the stats toggle is pressed, so anything random would rewrite the dead
  person's life mid-read. All variation is keyed off `s.seed`.
- **Final happiness is a near-useless signal at death**, because it decays for
  everyone. A bleak closing line drawn from it fired on three lives in four. It
  now needs corroborating evidence: no one left, and a poor reputation.
- **It needed a job history, which the save did not keep.** `S.career` was added
  so the obituary can say "spent 34 years as a structural engineer" rather than
  reporting the last job title held.

Measured over 250 simulated lives: 8.6 sentences per obituary, 250 distinct
opening lines, 61 distinct closing lines with the commonest at 16%. Eleven tests
cover it, including one that renders the same life three times and requires the
three obituaries to be identical.

Re-measured on 2026-10-04 by `research/obituary.js` over 250 seeded lives:
**250 of 250 distinct opening lines**, 59 distinct closing lines with the
commonest at 10%, and zero placeholder leaks, which confirms the claim where it
matters most. The sentence count depends on what you count, 11.8 across life,
people, estate and close or 5.7 in the life block alone, so the 8.6 above sits
between the two definitions.

### The will (asked for separately, not from this list)

`will.js`. Dying used to take the first living child out of the array and hand
them 70% of net worth as cash. The house, the business and the car were
deleted. For a game called Bequest that was the wrong ending.

Now you can write one, from the Money tab, and three rules make it matter:

- **Without a will the estate is liquidated.** Everything is sold by strangers,
  **12% goes to probate**, and a formula splits the cash. With a will probate
  takes **4%** and things pass *in kind* — the heir wakes up owning the actual
  house, let out until they are old enough to live in it.
- **Leaving someone out is not free.** They may hear about it while you are
  alive, and they can contest it once you are not. A resentful child cut out of
  a large estate goes to court often enough to be frightening; the lawyers take
  up to 18% off the top and the court hands the claimant a forced share out of
  everyone else's. Telling the family while you are alive costs you the
  relationship but roughly halves the chance of a fight. Nobody sues over a
  small estate.
- **One object can outlive all of it.** An heirloom — a watch, a violin, a
  service medal — carries the name of every generation that held it. It can be
  commissioned, or a wealthy family may already have one. Leave it to nobody
  and it is sold with the furniture.

The death screen now offers every child as a separate card showing exactly what
they inherit, so "carry on as" is a real decision rather than an array index.
An heir left nothing says so, in one word.

Two things worth knowing:

- **Bequests lapse rather than fail loudly.** Assets are matched by uid, so if
  you leave Margot the house and then sell the house, the gift quietly
  disappears. That is the real doctrine and it is also the safe behaviour.
- **The settlement is computed once, at death, and cached.** Like the obituary
  it must not re-roll while it is being read. It is also cleared in `newGame`,
  because a stale estate leaking into the next life was a real bug the tests
  caught.

23 tests, including one that settles 120 estates and requires every pound to be
accounted for, and one that asserts a family never gives two siblings the same
first name — which it did, until this went in.

### What item 6 turned into

Fifteen cues, **synthesised at play time** rather than shipped as audio files.
The game is one self-contained offline document, and a sample library would
have cost more bytes than the entire rest of the game; a cue is instead a
short list of notes over a shaped envelope, which also means any of them can
be retuned by editing two numbers rather than opening an audio editor. The
whole feature adds 9 KB to the bundle.

They share a key — A minor pentatonic — so a promotion, an achievement and a
year turning sound like the same game rather than three asset packs. The year
is a low three-note swell, the heartbeat everything else is measured against.
Death is the same root note held for one and a half seconds.

Sound is attached at seven places, not sprinkled: the year turn, every popup
(by what the popup *is* — a result reads its own effect chips, so a costly
year does not sound like a profitable one), death, promotion, refusals, being
born, and one quiet tick bound once at the document level for any button that
does not already make a noise of its own.

Haptics go through Capacitor's plugin on a real device, `navigator.vibrate`
in a browser, and nothing anywhere else. `@capacitor/haptics` is now a
dependency; no native code needed.

Sound, vibration and volume are all switchable from More › Stats, on by
default. Nothing throws when there is no audio device, no Web Audio or no
window at all, which is the environment the test suite runs in — a test
proves every cue named anywhere in the code actually exists, since a typo in
a cue name is otherwise silent in the most literal way.

## P2 — Depth and content

| # | Item | Why | Effort |
|---|---|---|---|
| 11 | ~~**324 → 500 events**~~ — **done, 533** | At ~100 events a life, a committed player exhausts the library in five or six runs. Content is the genre's fuel. | L |
| 12 | ~~**School subjects**~~ — **done** | Education is one grade number. Subjects that feed degrees and careers would make ages 11–18 matter as much as adulthood. | M |
| 13 | ~~**Investments beyond crypto**~~ — **done** | Shares, funds, bonds, gold — a real portfolio with risk profiles. ReLife's players rate this highly. | M |
| 14 | ~~**Court and legal process**~~ — **done** | Arrests jump straight to a sentence. A plea, a lawyer, a trial and an appeal would make crime a system rather than a dice roll. | M |
| 15 | ~~**Health depth**~~ — **done** | Specialists, surgery, waiting lists, rehabilitation, and country-by-country healthcare differences that already exist in the data but barely surface. | M |
| 16 | ~~**Group and family events**~~ — **done** | Everything is one-to-one. Christmases, funerals, weddings, family arguments with three people in them. | M |

## P3 — Launch readiness

Required before it goes on a store, in rough order.

| # | Item | Why |
|---|---|---|
| 17 | ~~**A stable signing key**~~ — **done** | `resources/bequest-debug.keystore` is committed, CI pins its fingerprint (`54:51:2D:22:...:A5`) and refuses to publish without it, and the shipped v1.0.64 carries that certificate. Before this, every runner generated its own key: v1.0.57 and v1.0.58 are signed with two different certificates, so no build before the keystore could upgrade any other. An install signed with that old key needs one uninstall, after which the chain is stable. |
| 18 | **Google Play Billing** | Not built. Since December 2026 the three prices are listed as coming soon and are not controls: the simulated purchase gave Plus away after one confirm. The Plus gates exist and are enforced by a test. |
| 19 | **Firebase cloud saves** | Decided, not built. Since December 2026 the card on the Saves page is a notice that says so, and the app sends nothing (`CLOUD_OPEN`). Backup to a file works. |
| 20 | ~~**Privacy policy and data declaration**~~ — **drafted** | Play requires both. We collect nothing, which makes this easy and worth saying loudly. |
| 21 | ~~**Content rating**~~ — **answered and measured** | Crime, alcohol, drugs, gambling. Expect 16+. Declare honestly. |
| 22 | ~~**Store listing**~~ — **drafted** | Screenshots, description, and a name search against the registers one final time. |
| 23 | **Crash reporting** — *capture built, destination deliberately open* | Currently blind to anything that happens on a real device. |

**Everything left in P3 needs a console, a key, money or a decision.** They are
collected in `LAUNCH_CHECKLIST.md`, ordered by what blocks what, with a
recommendation on each.

### Where crash reporting got to

The capture half is built and the transport half is deliberately not.

There was no global error handler at all: a thrown error outside the
fourteen local `try/catch` blocks left the screen frozen with no message and
no way for the player to tell anyone. The `try/catch` blocks were worse in
their way — a save that failed to write, a corrupt load, an achievement
predicate that threw, all swallowed in silence, possibly for years, because
nothing ever looked.

Both are now recorded, on the device, in a twelve-report ring buffer. Ten of
the silent catches report what they swallowed.

**Nothing is sent anywhere.** `crashSink()` is the single seam a destination
plugs into — an endpoint, Crashlytics, Sentry — and until one exists the only
way a report leaves the phone is the player pressing Copy. Sending is gated
on an opt-in that defaults to off, so item 20's claim that the game collects
nothing is true as written.

**What a report may not contain:** the player's name, any NPC's name, their
employer, school or manager, any log line, or the save. A life is described
by its shape instead — age, generation, country, difficulty, what was on
screen, what they had just done, conditions, and money as a band rather than
a figure. A test puts `Zzyzx Qwertyson` in the save and fails if it appears
anywhere in a report.

A real report reads:

    Bequest 1.0.0  error
    where: game.js:1200
    Cannot read properties of null (reading 'boom')
    age 34  gen 1  us  normal
    screen money/invest  popup C
    did: gym
    money 10k-100k  worth 10k-100k  npcs 8  conds anxiety

which is enough to reproduce most things and is not about anybody.

### The accessibility pass, and why it left P4

The house quality bar calls accessibility "a compliance requirement" and
"a legal liability", and notes that AI tools do not produce accessible
output unless asked. This repo was the proof: the whole built bundle
carried **one aria attribute and no roles at all**. A five-item tab bar
that announced nothing, toggles that read as plain buttons, and modal
sheets a screen reader could walk straight past.

Four things, each a named line in that bar:

- **Tabs.** A real tablist. Arrows move, Home and End jump, Tab leaves the
  strip, and a roving tabindex makes the bar one stop instead of five.
  `aria-selected` follows the paint, because a bar that says the wrong
  thing is worse than one that says nothing.
- **Switches.** Every on/off row is `role="switch"` with `aria-checked`, so
  the state is spoken rather than inferred from a tick glyph.
- **Dialogs.** `role="dialog"`, `aria-modal`, focus moves into the sheet and
  returns to whatever opened it, Escape closes anything dismissible, and
  focus cannot tab out behind an open sheet.
- **Speech.** A polite live region, so the year's news is heard instead of
  silently appearing. The AGE UP button carries how many actions are still
  unspent, because the badge that says so is a visual.

The focus ring is deliberately not the selected state. The bar calls that
out specifically and it is the mistake that makes keyboard use feel broken
even when it works.

Verified by driving it: arrowing through the bar, toggling a switch and
reading `aria-checked`, opening a sheet and pressing Escape to watch focus
come back to the AGE UP button.

One thing this caught that was not accessibility at all: the helpers
assumed a real DOM, and the headless harness document is a stub. That took
out **184 of 480 simulated lives** until every entry point was guarded.
Accessibility must never be the reason a life cannot run, and there is a
test that says so.

### What item 26 turned into

The roadmap said the renderer supported it, and it did: `avatar.js` already
handled age bands, pallor from failing health, hair greying and thinning, a
mouth that follows happiness, and a collar coloured by career field. The
three things it named were the three it did not do.

- **Clothing by wealth.** Four tiers off net worth, not off cash in hand, so
  somebody with a paid-off house and an empty current account reads
  correctly. A plain darkened garment at the bottom, lapels in the middle,
  lapels and a tie at the top.
- **Ageing below the neck.** Shoulders narrow and drop, and the neck thins,
  from the mid fifties onwards and faster when there is something untreated.
  The face was doing all the work before.
- **Conditions, without costume.** An untreated condition of severity two or
  more hollows the cheeks; treating it clears them again, which is the whole
  point of treating it. Heavy drinking flushes the nose and cheeks. A long
  junk food habit fills out the jaw. Nothing announces a diagnosis, because
  a portrait should not.

All of it is self-contained: `avatarMini()` renders NPCs from a fabricated
state with no money, habits, conditions or property on it, so every new
input copes with being absent. There is a test that renders a bare NPC, a
dead one, a baby and a ninety-nine-year-old.

Five tests, all mutation-tested: flattening the wealth tier, letting a
managed condition still show, and freezing the shoulders were each killed
by the right one.

### What item 24 turned into

Planned late: the item said "before the library reaches 500 events" and it
reached 533 first. So the deliverable is the number.

**3,197 strings, 19,443 words, and 91% of the words are the event library.** About
$1,900 a language at trade rates, $9,700 for five. `LOCALISATION.md` has
the breakdown and `tools/extract-strings.js` re-runs it.

The pipeline is built and no language has been bought. The catalogue is
keyed by a hash of the English rather than by invented ids, so the content
files were not touched at all: no 3,197 new ids, no calls threaded through
prose, and no id left pointing at a translation of a sentence that has
since been rewritten. A translator gets one JSON file of English to
English and sends it back changed.

Two lines do the work. `tok()` translates before it substitutes, which
covers every title, phrasing and choice label at once, and `localiseData()`
rewrites the data tables when a locale is set.

Proved without a translator: `pseudoLocale()` accents and pads every string
while leaving `{tokens}` alone, so an unaccented word on screen is one that
bypassed the catalogue, and the padding finds any button that only fits
because English is short. The game has been run in it.

## P4 — Later

| # | Item | Why |
|---|---|---|
| 24 | ~~**Localisation**~~ — **pipeline built and measured; no language bought** | Your market is global and the game is 100% English text. Also the single biggest translation bill in the project — worth planning before the library reaches 500 events. |
| 25 | **Leaderboards** | ReLife has them; they extend a game's life considerably. Needs accounts. |
| 26 | ~~**An avatar that shows more**~~ — **done** | Clothing by wealth, visible ageing beyond the face, conditions. The renderer supports it. |
| 27 | ~~**Accessibility pass**~~ — **done, and moved out of P4** | Screen-reader labels, contrast checks, larger tap targets. Text sizing is done. |
| 28 | **iOS** | The build is a WebView; the same bundle would run. Only worth it once Android is proven. |

---

## The December 2026 list

A first look at v1.0.66 on phone sizes (320 to 430 px wide) gave twelve points. The owner ruled on
them on 2026-12-15 (`DECISIONS.md`). This is what each one turned into. It went to `main` on
2026-12-16 on the owner's word, and that push starts an app build, as every push to `main` does.
The commit messages hold the detail. Every point has a check in section 4r of
`pwa/tests/suite.js` that failed first, and mutants that it catches.

| # | Found | Now |
|---|---|---|
| 1 | A price button gave Bequest Plus away after one confirm. | The three prices are listed, marked as coming soon, and are not controls. "Restore purchases" is gone. The developer switch stays. |
| 2 | The cloud card took a code and a server that could not work. | The card is a notice and nothing is sent. Backup to a file is as it was. The menu and Settings no longer promise a cloud control. |
| 3 | "Skip tour" left the tour armed: AGE UP brought it back at step 2 of 6. | Skip ends the tour. Its question covers the page until it is answered. |
| 4 | The top block took 244 of 568 px on a small phone, 325 with four chips, and 282 and 339 at the largest text size. It stood whole on menu pages too. A phone set to large text made every text larger. | A grid: the name on its own line, the chips under it to the right edge. 225 and 249 px there (252 at the largest text size). The money leaves the job and the place 70 px. On a menu page it is one line with the name and the money, 67 px. Opening a menu page closes the details sheet. The WebView's text zoom is held at 1, and a phone set to large text starts at Larger or Largest (`holdTextZoom`). |
| 5 | Text of 8 to 10 px (34 kinds under 11 px). | Nothing is set under 11 px, and the six numbers fit the screen. |
| 6 | Buttons under 44 px. | Every button is at least 44 px high, or its tap area is. |
| 7 | A menu page had no way back of its own, and its tabs were dimmed. | "Close" on every menu page, the tabs are not dimmed, and Back leaves the page first. |
| 8 | The chip read "7/4 ACTIONS" after a fall in health, and a newborn started at "2/3". | What is left is held against the year's own total. |
| 9 | The name box took any length. | A typed name stops at 24 letters. The longest name the game makes has 18. |
| 10 | A person "works as a server" and is "retired" at once. | A retired person "worked as". |
| 11 | A dead character was offered "Continue life". | "See obituary". It opens what it opened. |
| 12 | Tester's words in Settings, and "Prototype build" on the title. | A player's words. "Erase everything" now also deletes the problem reports: it removed a key the game never wrote. |

Open after this list:

- **Point 4, the phone's own text size, is built and not proven.** `@capacitor/text-zoom` is in
  `package.json`, `cap sync` registers it, and the page makes the right calls against a stand-in.
  The compiled app and a real phone have not been tried: there is no Android SDK where this was
  written. The first build proves or disproves it.
- With a sum of a million or more on a 320 px phone the job and the sum stand side by side without a
  gap, as before the list. `money()` prints every digit.
- The pretend advertisement between lives was removed. On the owner's later decision Second Chance
  costs 100 Legacy Points or is included with Plus. This is local and has not been published.
- On the outstanding issues branch the difficulty table fits at 320 px and above, without reducing
  the 11 px text. Checked in a browser, not on a phone.
- Two old checks fail by chance in whole runs: 'median lifespan is plausible on Normal (60-90)' and
  'a whole life no longer banks its salary by default' (3 of 300 runs alone, on `main` too).
- On that branch the title counts one life in the singular, and the answer after erasing stays
  visible until dismissed. Neither change is published.

Fixed after the list, on the owner's word of 2026-12-16 (`DECISIONS.md`): an open question stays
until it is answered, by the menu button and by Back. Back on a tab leaves alone what was left open
on another tab. The text size a player chose is kept for the next life.

## What I would actually do, given a free hand

~~**First:** P0 items 2, 3 and 4 in one pass~~ — done.

~~**Then:** onboarding (1)~~ — done, along with item 5, which turned out to be
the larger of the two once the arrears numbers were properly measured.

~~**Next:** sound and haptics (6)~~ — done.

~~**Next:** the death screen (8)~~ — done.

~~**Next:** the agency gap (7)~~ — done.

~~**Next:** content volume (11)~~ — done.

~~**Next:** school subjects (12)~~ — done.

~~**Next:** court and legal process (14)~~ — done.

~~**Next:** group and family events (16)~~ — done.

~~**Next:** investments beyond crypto (13)~~ — done.

~~**Then:** health depth (15)~~ — done.

**P0, P1 and P2 are now clear.** What is left is P3, which is launch
plumbing rather than design — a signing key, Play Billing, Firebase, a
privacy policy, a content rating, a store listing and crash reporting —
and P4, which is deliberately later. Of P3, **item 18 (Play
Billing)** is the next store blocker, and **item 23 (crash
reporting)** is the one that stops the first week being guesswork.

~~**Only then** content volume (11)~~ — done, and it was right to do it last:
it would have been wasted before the first five minutes worked.

The APK is no longer blocked, and it is now worth putting in front of someone:
the first five minutes teach you the game, the difficulty is a difficulty
rather than a script, and it makes a noise when something happens. What is
left on P1 is the ending and the branching, both of which are about how a life
*reads* rather than whether it works.
