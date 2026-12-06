# Legacy Lane: Master Update Plan

Approved by the owner on Dec 5, 2026. Build it in rounds, one round per new chat. **Before changing anything in a round, tell the owner what you plan to do and wait for a yes.**

## How the project works (for a new chat)
- The whole game is the single file `index.html`. Edit it in place; it's the source of truth.
- Pushing to `main` deploys to https://wterry205.github.io/legacy-lane/ in about a minute (GitHub Pages).
- `sw.js`, `manifest.webmanifest` and the icons are the PWA files. Leave them as they are unless needed.
- Game state is `S`, saved to localStorage key `mogulStreetSave_v1` (LZ-compressed). **Every change must upgrade old saves in `migrate()`.** Never force a restart.
- Actions are `data-a`, `data-x` and `data-y` attributes, which call `A[action](x, y)`. Views are `V[tab]`. Collapsibles use `sec(key, title, summary, body)`; inline dropdowns use `fold(key, label, body)`.
- The daily tick is `nextDay()`. Popups use `modal()` and notifications use `toast()`. Choice events go through `MOMENTS`.
- The test hook `window.mogul` exists only when the file is opened via `file:`. Test with Playwright at a 390px phone width. Check for page errors, NaN or undefined text, and anything off-screen.
- Standing rules:
  - Keep the UI clean, with collapsibles on mobile.
  - Popups must never block "Next day" or the menu.
  - Christmas is the only holiday.
  - Love life stays non-explicit.
  - Marriage is opposite-sex.
  - Don't touch the owner's other GitHub repos.

## ✅ Already done (Dec 6, before Round 1)
- Slower promotions: minimum age (18, 18, 19, 22, 25, 29, 33 by promotion) plus time in role (about 6 months to 3 years). Existing saves keep their job.
- School and trade-school shifts count toward the career
- Buy and Turnkey buttons on the "Do this next" card; it suggests the cheapest business you can still open, lowest district first
- "Buy all affordable turnkey" buys cheapest first, lowest district first
- Influence perks summary at the top of the Influence tab
- Fast-track for short courses (3× price, minimum $5K); degrees still take time
- Christmas popup removed; birthday "year in review" recap (net worth, growth, money earned, businesses, properties, kids, best new business)
- Pregnancy heads-up and a baby-naming popup (popups queue instead of overwriting each other)
- Payback time on property listings and down-payment options
- Real estate agent renamed to Property Portfolio Manager (buy/sell rules still to come in Round 3)
- Family time reminders (date night every 14 days, each kid every 21 days; the assistant books dates if that duty is on)
- Stay-at-home spouse: kids happier, less likely to be spoiled, more studious and business-minded
- "Owned X mo / yrs" on business cards (for businesses opened after Dec 6), ready for the loyalty bonus
- Pregnancy countdown on the spouse card
- First-job choice at 16 (bottom of your business / own job / school); jobs can cure a spoiled kid
- Milestone birthday recap every 10 years with lifetime stats
- Slower speeds: 1× = 5s/day (about 4.3 min per year), 2× = 2.8s (about 2.4 min), 4× = 1.2s, 8× = 0.45s, 16× = 0.15s
- Anniversary popup every year (getaway / jewelry / dinner / forget) and kids' birthday popups (day together / gift / huge party / too busy); big parties can spoil kids 12+
- Housing milestones: start in a shared apartment; rent your own studio ($1,500 deposit + $15/day) before proposing; need a Starter home to try for kids or adopt. Existing families keep what they have.

## Proposed: shorter game days (decide later)
- [ ] Each game day = 2–3 real days instead of a week (year = 120–180 days). Needs a rebalance of profits, wages, rent, ages, course lengths, pregnancy, loans and office terms.

---

## Round 1: Career and quick wins
- ⭐ **Bug:** shifts worked while in college or trade school (work-study and early jobs) don't count as days worked. Fix it.
- **Career rework**, so the career matters late game:
  - Each field gives a permanent bonus to related businesses: Culinary → restaurants, Finance → investments, Law → fewer lawsuits, Medicine → lower health costs, and so on. Higher rank means a bigger bonus.
  - New executive and celebrity careers for rich players:
    - CEO of a public company
    - board seats, paid in stock
    - TV personality: more customers everywhere
    - professor: better education for the kids
  - Career builds reputation and connections, which feed Influence.
  - Retiring is a choice: a one-time payout, or keep working for the bonuses.
- **401(k):** a set contribution per job level, the same for every career path.
- **"Do this next" card:** when it suggests a business, allow buying it right there, normal or turnkey.
- **Influence tab:** add a perks summary at the top.
  - tax cuts down to 3% as President
  - +15% customers statewide as Governor, +20% nationwide as President
  - property taxes halved as Governor
  - a daily salary for each office

## Round 2: Family
- **Stay-at-home parent:** a big boost to the kids' success, plus home bonuses.
- **Grown kids ask to manage one of your businesses:**
  - That business earns +50% revenue.
  - The kid keeps 1/3 of its profit.
  - Saying no hurts the kid's happiness.
- **Bank accounts for the spouse and each kid:**
  - Monthly allowance or one-time gifts.
  - Too much makes them spoiled; too little makes them resentful.
- **A trust fund for each kid**, paid out at 25.
- **Reminders** to spend time with the spouse and kids. The personal assistant can handle them.
- **More depth for the spouse and dating:** their own career or business, hobbies, friends, anniversaries, arguments to resolve, and date ideas that scale with wealth.
- **Kids cost real money:** daycare, braces, a car at 16, college, weddings.
- **In-laws:** visits, money requests, wanting jobs.
- **Friends and partners bring real business decisions:** expand or sell, buyout offers, strategy disagreements, a partner wanting out. Choices affect profits and the friendship.

## Round 3: Businesses, real estate, homes, clubs
- **Keep all 72 current businesses** (removing any would break saves). **Add 28 new ones, for 100 total:**

  | Size | New businesses |
  |---|---|
  | Small | Dog Walking & Pet Sitting, House Cleaning, Mobile Car Detailing, Tutoring Center, Moving Company, Nail Salon, Thrift & Resale Shop, Taco Shop |
  | Neighborhood | Liquor Store, Gas Station & Convenience Store, Med Spa, Trampoline Park, Urgent Care Clinic |
  | Regional | Steakhouse, Furniture Store, Recording Studio & Label, Concert & Event Promoter, Senior Living Community, Marina |
  | Big | Home Builder, Fast Food Franchise Chain, Department Store Chain, Esports Organization, Theme Park, TV & Streaming Network |
  | Massive | Social Media Platform, AI Lab, Global Oil & Gas |

- **Special twists** for some of the bigger businesses:
  - Regional Airline boosts the international cities.
  - Construction Company cuts real estate and megaproject costs.
  - Trucking & Logistics lowers supply costs for all stores.
  - Movie Studio and TV & Streaming Network raise fame.
- **The acquisitions team buys in bulk:** dozens at a time, with a player-set spending cap.
- **Franchising:** royalties from others opening your brand.
- **The player can name their own brand.**
- **Sell a business** for about 3–5× its yearly profit.
- **Real estate portfolio deals:** 10–15 homes in one purchase, at a bulk discount.
- **The real estate agent buys 10+ homes at a time** when there's money.
- **Homes by city:** cheap Birmingham, mid-priced Austin, expensive New York and LA. Prices and rents differ.
- **Monthly bills:** rent (low at first), home insurance, property tax.
- **Home requirements** for some jobs and luxury businesses.
- **Country clubs, 4 levels.** Each pays off through deal flow, faster partnerships, connections, a happier spouse and the kids' networking.

## Round 4: Realism systems and balance
- **Inflation** of about 2–4% a year: prices, wages and rent rise, so idle cash loses value.
- **Interest rates move** with the economy, affecting loans, mortgages and savings.
- **Real income tax brackets:** investments taxed differently from salary, charity deductions, and audit risk from offshore tricks.
- **Industries react differently to recessions.**
- **Seasons by business type:** ice cream in summer, retail at Christmas, tax prep in spring.
- **Wear and tear:** equipment breaks and businesses need renovating every few years. **Managers and the acquisitions team handle repairs automatically**, paid from that business's profits.
- **Staff problems:** quitting, raises, strikes, and minimum wage by city.
- **Competitors open nearby;** respond with prices, ads or upgrades.
- **Star ratings and reviews** that drive customers.
- **Tenant drama:** vacancies, late rent, evictions, damage. A property manager handles it.
- **Disasters by city:** Florida hurricanes, LA earthquakes, with insurance costs to match.
- **Housing booms and crashes.**
- **Home repairs:** roof, AC, plumbing.
- **Upkeep on luxury:** yachts cost about 10% of their price a year, jets need crews, mansions need staff.
- **Security once rich:** bodyguards, or risk break-ins.
- **Public image:** scandals and social media blowups, with PR to fix them.
- **Time as a resource:** limited hours each week for work, businesses, family and fun.
- **Stress and burnout:** linked to health and marriage; vacations and hobbies recover it.
- **More realistic business earnings:** small shops make realistic small profits, and big money comes from scale. Adjust existing saves gently in `migrate()`.
- **Finish with a full bug and visual sweep.**

---

# 💡 Ideas to review (checklist)
The owner checks off what to add before any of these are built. ✅ means the owner already said they like it.

## Make mid and late game harder
- [ ] Market saturation: too many businesses in one district or of one type shrinks customers
- [ ] Management overhead: past a certain size you need enough executives, or efficiency drops
- [ ] Trends change: business types go hot and cold over the years
- [ ] Rivals scale with you: price wars, poaching managers, hostile bids
- [ ] Antitrust: fines or forced sales if you own too much of one industry
- [ ] Bad events scale with wealth (a % of net worth, not flat)
- [ ] Wealth tax and higher top tax rates for billionaires (fight back with Influence and lawyers)
- [ ] Managers can steal or slack unless you have audits, a CFO or high pay
- [ ] Activist investors after your IPO
- [ ] A spoiled or untrained heir can lose part of the empire
- [ ] Bigger, rarer crashes every 10–20 game years (debt is risky)
- [ ] Difficulty setting: Easy, Normal, Hard, Brutal (choice at start, or harder for everyone? Ask the owner)

## Purpose and endgame
- [ ] Dynasty goals: generation milestones with rewards, some with deadlines
- [ ] Hall of Fame for every family member, plus an ending screen when the dynasty reaches legend status

## Feel and fun
- [ ] Offline earnings, with a "While you were away" summary (capped)
- [ ] A newspaper that reacts to your moves, family and rivals
- [ ] Sound effects and vibration, with toggles
- [ ] Family tree screen
- [ ] Lifetime stats page with charts

## Story
- [ ] A nemesis rival who starts when you do and competes across your life
- [ ] A mentor with early tips and quests, who asks a favor later
- [ ] Story chapters at milestones, each with a scene and a big choice

## Gameplay depth
- [ ] Negotiation mini-game for big deals (offers and counteroffers)
- [ ] Pitch meetings (pitch investors or hear pitches, like Shark Tank)
- [ ] Own-company stock after IPO, buybacks, crypto bubbles
- [ ] Optional shady side: bribes, tax evasion, insider tips, with risk of investigation, trial and prison
- ✅ [ ] Character traits and skills (charisma, negotiation, business sense, etc.) that grow with what you do

## World and life
- [ ] Weather, local festivals and sports seasons affecting business
- [ ] Hobbies for you: racing, art collecting, sports, music, each with perks and rivals
- [ ] Owning media: newspapers and TV stations that shape your image and elections
- [ ] Random life events: car crash, lottery, long-lost relative, jury duty
- [ ] Rare collectibles and auctions, with bidding wars against rivals

## Social
- [ ] Shareable brag card of your empire stats
- [ ] Challenge seeds: same starting world as a friend, then compare

## Character card (owner likes all of this ✅)
- ✅ [ ] One Character card with 8 stats: ❤️ Health and 😊 Happiness (existing), plus 6 skills (0–100):
  | Skill | Grows from | Pays off with |
  |---|---|---|
  | 💼 Business sense | running businesses, courses | profits, acquisition deals |
  | 🤝 Charisma | dates, events, town halls, clubs | elections, spouse happiness, hiring |
  | 💬 Negotiation | making deals | lower prices, better partner terms |
  | 📈 Financial IQ | investing, finance courses, CFO meetings | better returns |
  | 👔 Leadership | managing staff and executives, training | better managers, less overhead |
  | 🧠 Discipline | gym, healthy habits | slower stress, protects health and happiness |
- ✅ [ ] Skills fade slowly if unused. Careers grow specific skills. Skills unlock things (e.g. Negotiation 70+ for the negotiation mini-game, Charisma 80+ to run for President).
- ✅ [ ] Personality traits: pick 2 at the start (Workaholic, Family-first, Risk-taker, Frugal, Charming, etc.), each with a perk and a drawback. Kids can inherit traits.

## New game setup (owner likes all of this ✅)
- ✅ [ ] Background:
  - Poor neighborhood: $10, +Discipline
  - Middle class: $2,000 and a used car
  - Rich kid: $50K, low Discipline, spoiled drama
  - Immigrant family: +Business sense, family network
  - Farm kid: cheap land, +Health
- ✅ [ ] Hometown city (Birmingham, Austin, New York, LA…): sets cost of living, job options and cheap businesses
- ✅ [ ] Simple avatar that ages and passes looks to the kids
- ✅ [ ] Family situation: parents, siblings (helpers, needy or rivals), inheritance chance
- ✅ [ ] School years recap: 3 teen choices that set starting skills
- ✅ [ ] A life-goal dream picked at 18 (billion-dollar empire, big family, President, retire by 40), with a bonus and its own ending
- ✅ [ ] Difficulty setting and a random start option

## Kids (owner likes all of this ✅)
- ✅ [ ] Pregnancy heads-up ("expecting, due in about 40 days")
- ✅ [ ] A big baby-naming popup at birth that can't get lost in notifications: type a name or tap Suggest names, with an optional middle name
- ✅ [ ] Activity offers as kids grow (business camp, sports, music, coding camp, debate, internship, study abroad), each showing cost, skill gained and effect on spoiling; Yes or No
- ✅ [ ] A stay-at-home spouse or the personal assistant (with "Kids' activities" on) auto-decides using a style the player sets (builds character / balanced / yes to everything) and posts a short note
- ✅ [ ] A Spoiled meter for each kid
- ✅ [ ] Parenting style setting: Strict, Balanced, Lenient
- ✅ [ ] Chores and an earned allowance
- ✅ [ ] First job at the bottom of one of your businesses at 16
- ✅ [ ] Matched savings
- ✅ [ ] Volunteering and charity work
- ✅ [ ] Trusts with conditions (finish college, hold a job, stay out of trouble)
- ✅ [ ] Tough love choice popups
- ✅ [ ] Time together lowers spoiling; absent rich parents spoil kids faster
- ✅ [ ] Spoiled heirs bring laziness, scandals, money requests and a wasted trust. Well-raised heirs grow the empire.

## Real estate: payback ETA and Property Portfolio Manager (proposed for Round 3)
- [ ] Rename the real estate agent to **Property Portfolio Manager** (owner suggested "Portfolio Manager"; "Property" keeps it apart from the stock broker)
- [ ] Payback ETA on every listing: years to earn back your cash, break-even day and age, and projected total return at 1, 5 and 10 years (cash flow + loan paydown + value growth). Sort by fastest payback.
- [ ] On owned properties: a "% paid back · X years left" bar, a "Paid off ✓" badge, and a portfolio summary (invested, earned back, average payback)
- [ ] ETAs update with the market and interest rates; negative cash flow shows "Never pays back at current rent" in red
- [ ] Combined payback for portfolio bundles
- [ ] Manager buying rules: minimum ROI or maximum payback years, and a must-have-positive-cash-flow toggle
- [ ] Manager selling rules: auto-sell below a minimum ROI after a grace period (e.g. 90 days), an only-sell-at-a-profit option, and "Never sell" protected properties
- [ ] Short notes or a weekly summary of what the manager did, plus an optional "Ask me first" mode

## Pacing: the game goes too fast (move to Round 1)
A friend reached foreman at 21 with a $400M net worth. Slow progression without losing day-one profit.
- ✅ [ ] Businesses still earn normal profit from day one. That's the point of the game, so no slow start.
- ✅ [ ] Loyalty bonus: profit grows the longer you own a business: +5% at 6 months, +10% at 1 year, +20% at 5 years. Selling resets it.
- ✅ [ ] **Entrepreneur career path.** Switch to it once you own a business. No shifts.
  - Ranks come from milestones:
    | Rank | How you reach it |
    |---|---|
    | Side Hustler | 1 business |
    | Small Business Owner | 3 businesses |
    | Serial Entrepreneur | 10 businesses + $1M |
    | CEO | executives hired + $10M |
    | Mogul | $100M + 3 industries |
    | Tycoon | $1B |
    | Titan | $100B + international |
  - Daily actions replace shifts: run a business personally (profit boost), network, close a deal, train the team, rest.
  - Each rank gives empire-wide perks.
- ✅ [ ] Buy your way past licenses: rich players hire a licensed professional (a doctor for the clinic, a lawyer for the law firm) for a salary instead of getting the education themselves.
- ✅ [ ] Traditional careers stay for early game, with field bonuses. Promotions need time and age, not just shifts (e.g. foreman needs about 5 years of experience and age 25+), plus skills from the Character card.
- [ ] Expansion limit: only so many new businesses per month, based on Leadership and executives (1–2 early, many later)
- [ ] "Buy all affordable turnkey" unlocks later (e.g. needs a COO, or $10M net worth)
- [ ] Loans need credit history; young players can't borrow big right away
- [ ] More realistic earnings: a small shop pays back in 2–4 years, not weeks
- [ ] Target pace on Normal (owner to confirm):
  | Age | Typical net worth |
  |---|---|
  | 25 | $50K – $500K |
  | 35 | $1M – $20M |
  | 45 | $20M – $300M |
  | 60 | $100M – a few billion |

  Billions to trillions come over generations. Easy is faster; Hard and Brutal are slower.
