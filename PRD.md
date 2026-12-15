# Little Worlds — Product Requirements Document (PRD)
**Version:** 1.0 · **Status:** MVP specification · **Working name, not trademark-cleared**
**Platform:** iOS first; Android after validation · **Audience hypothesis:** English-speaking adults 18–34 who like cozy games and creative activities.

## 1. Product decision
**One-liner:** Adopt an expressive AI creature, complete short creative adventures, and grow a miniature world worth sharing.

**User promise:** Within five minutes, a new user can choose a creature, enjoy one meaningful adventure, earn a decoration, and see it appear in their world.

**Differentiation:** The primary experience is *making and doing things with a character*, not endlessly chatting with an AI friend. The app is not a therapist, romantic partner, or replacement for real relationships.

**Business:** Freemium with a proposed **Plus $9.99/month or $79.99/year** (prices are hypotheses to test, not validated). No paywall before the first completed adventure. iOS first.

**Build constraint:** Favor a self-built prototype/MVP with roughly **$8,000 maximum initial cash spend** (not including founder labor), limited outsourced artwork, and a 12–18 week *planning target* for a capable small team; validate scope against actual capacity before committing.

## 2. MVP success criteria (go/no-go)
Evaluate with a meaningful closed-beta cohort; these are **targets**, not industry guarantees:
- **Activation:** ≥60% of onboarded users finish their first adventure and place the reward.
- **Retention:** Day 1 ≥35%, Day 7 ≥15%, Day 30 ≥8% (track cohorts accurately).
- **Sharing:** ≥10% of activated users export a creation within seven days.
- **Monetization:** Test whether ~2–3% of downloads become paid within 35 days; measure refunds and churn.
- **Reliability:** ≥99.5% crash-free sessions; no cross-user data exposure; purchases and deletion must work.
- **Economics:** Track variable cost per free/paid active user and contribution margin before scaling ads.

## 3. Core user flow
1. Welcome → optional local-only preview → sign in (Apple or email one-time code) → basic eligibility/privacy notice.
2. Select **one of three personality presets**; name creature; select **one of two island themes**.
3. Home shows creature and a clear **“Start your first adventure”** call to action.
4. Complete a 3–5 minute introductory quest with a few choices; earn the first garden object.
5. Place object in world; character reacts through authored animations.
6. Preview and export a polished **1080×1920 image postcard** through the native share sheet (no chat transcripts).
7. Users return for new quests, customize the world, and optionally chat. Show premium after value is demonstrated.

**Core loop:** Choose adventure → complete meaningful activity → earn item → transform island → optionally share → return for new content.

## 4. Required screens (15)
| ID | Screen / entry | MVP requirement |
|---|---|---|
| S01 | Welcome | Clear value proposition, preview, sign-in CTA |
| S02 | Sign-in | Apple + email OTP, consent and eligibility, sign-out |
| S03 | Creature selection | 3 personality presets, naming, accessible preview |
| S04 | Island setup | Choose 2 themes; save onboarding |
| S05 | Home (tab) | Animated creature, island snapshot, today's adventure, chat CTA |
| S06 | Chat | Text chat, message history, emotion animation, report action, limits |
| S07 | Adventures (tab) | List quests, duration, availability, reward preview |
| S08 | Adventure player | Narrative, 2–4 choices/steps, progress, resume, completion |
| S09 | Workshop (tab) | Owned objects and simple placement/editing tools |
| S10 | World view | 2.5D island with tappable placed decorations, save state |
| S11 | Collection (tab) | Inventory, acquired items, progress and milestones |
| S12 | Share Studio | 3 branded image templates, safe preview, save/share |
| S13 | Plus paywall | Benefits, monthly/annual plans, restore, terms |
| S14 | Settings | Account, accessibility, notification preferences, billing |
| S15 | Privacy & help | View/edit/delete memories, report issue, account deletion, policies |

Navigation: four tabs—**Home / Adventures / Workshop / Collection**. Chat, World view, Share Studio, Paywall, and Settings open as stack screens or sheets. Every screen needs loading, empty, error, and retry states.

## 5. Functional requirements and acceptance tests
| ID | Requirement (P0 unless noted) | Acceptance criteria |
|---|---|---|
| F01 | Persistent account | After relaunch, authenticated user returns to their own saved creature and world; guest preview stores no cloud data. |
| F02 | Creature | Exactly 3 personality presets; 1 base creature with selectable accents; name editable; at least 8 animations: idle, talk, listen, think, happy, surprised, celebrate, sleepy. |
| F03 | AI conversation | Authenticated user can send text, receive a coherent reply and allowable animation state; errors don't deduct usage. |
| F04 | Memory | Only concise, relevant, user-controllable preferences are saved; user can view, change, delete; no sensitive-data collection by default. |
| F05 | Quests | Ship 3 authored quest types: interactive story, world builder, creative challenge; at least 2 handcrafted quests per type. |
| F06 | Quest rewards | Backend validates completion and awards inventory once; repeated requests cannot duplicate rewards. |
| F07 | World | One 2.5D island scene; place, move, remove owned objects within bounds; persists across devices after login. |
| F08 | Collection | Correct quantities, unlocked objects, quest history, empty state. |
| F09 | Sharing | Export 3 distinct 1080×1920 PNG postcard templates with original art; no private messages or account identifiers embedded. |
| F10 | Free/Plus access | Meter successful AI replies per UTC month: Free 150, Plus 1,500; daily anti-abuse limits also enforced by server. Limits configurable remotely. |
| F11 | Subscriptions | Display local store prices, purchase/restore/cancel instructions; only a validated server-side entitlement grants Plus. |
| F12 | Safety/privacy | AI disclosure, moderation, report button, age-appropriate protections, privacy terms, delete account/data flow. |
| F13 | Product telemetry | Anonymous/consented analytics as appropriate; key funnel, retention, errors, token and infrastructure cost. Never send raw chat content to analytics. |
| F14 | Accessibility | Screen-reader labels, dynamic type, reduced motion, sufficient contrast, no audio-only instructions. |
| F15 | Voice reply (P1) | Optional Plus text-to-speech, 15 minutes of synthesis per UTC month with clear on-screen allowance. Do not block MVP launch on voice. |

### Personalization rules
- Personality affects speech style and reactions, **not** safety policy or entitlements.
- Creature never claims to be a human or to have real-world consciousness or exclusive emotional needs.
- Progress should reward completed creative activity, not compulsive conversation length.
- No guilt-based streak reminders, manipulative notifications, public ranking, or randomized paid rewards.

## 6. Plans and monetization
| | Free | Plus (proposed) |
|---|---|---|
| AI replies | Up to 150/month | Up to 1,500/month |
| Creatures | 1 | 1 (more outfits) |
| Quests | Core rotating set | Additional authored quests/themes |
| World | Starter island, basic objects | More decorative content |
| Postcards | 3 templates, standard export | Same 3 plus premium styles later |
| Voice | None at MVP | P1: capped at 15 synthesized minutes/month |
| Privacy/safety tools | All | All |

Use store-provided localized pricing; limits and catalog offers can be changed with documented configuration. Subscription benefits must be transparent. Do not use paid currency in MVP.

## 7. Content requirements
- **Creature:** one wholly original design and personality system (three presets); own the usage rights to all commissioned art, fonts, sounds, and animations.
- **World:** two starter palettes/themes but one underlying island layout; roughly 12 placeable items, 8 initial animations, original sound effects.
- **Quests:** 6 authored quests total, each 3–8 minutes; deterministic progression; AI may embellish prose but cannot invent rewards or unlocks.
- **Share:** three branded image compositions: world reveal, creature reaction, adventure milestone. Watermark can show app name but never private account data. Sharing is opt-in.

## 8. Not in MVP
Full 3D roaming, multiplayer/chat with strangers, friend worlds, user-generated public feed, real-time duplex voice, generative video, arbitrary AI images, Android release, large character catalog, complex economies, push notification campaigns. Treat each as a post-validation decision.

## 9. Event definitions
Track `onboarding_started`, `onboarding_completed`, `first_quest_started`, `quest_completed`, `reward_placed`, `chat_reply_success`, `share_previewed`, `share_exported`, `paywall_viewed`, `purchase_success`, `purchase_refunded`, `memory_deleted`, and `account_deleted`.

- **Activation:** first quest completed **and** reward placed within 24 hours of signup.
- **D1/D7/D30 retention:** qualifying app activity on day 1/7/30 after install or signup, counted as separate date-based cohorts; exclude testers/bots.
- **Paid conversion:** net new purchasers ÷ installs over the specified attribution window.
- **Share rate:** distinct activated users exporting ≥1 postcard ÷ activated users.
- **Contribution:** recognized subscription proceeds less store/payment fees and all attributable variable AI/hosting costs, including free-tier servicing.

## 10. Release gate
Release only after: complete first-session flow; all P0 acceptance tests; purchase/restore/refund/expiration sandbox tests; RLS authorization tests; account deletion and reporting tests; accessibility pass; signed legal/privacy review; privacy disclosures; crash monitoring; and an actual-device test through TestFlight.

**Product owner decisions locked for MVP:** text-first, original 2D animated creature, 2.5D persistent island, six authored quests, PNG share cards, one Plus plan, iOS first. Do not expand scope without an explicit product decision.
