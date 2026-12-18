# Project Collaboration Memory & Approval Log

**Project:** YouTube Video Story Writing  
**Repository:** https://github.com/aamuiux/Youtube-Video-Story-Telling  
**Last updated:** 2026-12-17

This document is the durable reference for collaboration preferences, approval boundaries, and decisions. Check it before proposing the next stage or asking the user to repeat a decision.

## How to interpret the user's feedback

1. Treat explicit phrases such as “এটা অ্যাপ্রুভ করলাম”, “অনুমোদন দিলাম” as approval of the specific artifact or decision currently under review.
2. Record the exact item approved, its date, and the artifact/version. Do not extend approval to adjacent items, later revisions, or the complete story.
3. Distinguish these states:
   - **Selected direction:** chosen as the basis for development, not final approval.
   - **User preference:** positive signal or taste; not approval unless explicitly stated.
   - **Explicitly approved:** user directly approved the specific item.
   - **Draft / Awaiting approval:** not approved.
4. Preserve small observations, corrections, constraints, and editorial preferences the user points out. Record them as standing collaboration rules when they apply across the project, or under the specific story when local.
5. Do not ask the user to repeat information already recorded. Retrieve and use the repository notes before the next step.
6. Never silently resolve a contradiction or promote an assistant suggestion into a user decision. Ask one focused question only when a genuine decision is necessary.
7. The user wants the assistant to take responsibility for continuity: track what was approved, what remains open, and the next agreed step.
8. After each explicit approval or material correction, update the relevant story file and this log where appropriate. Only claim a repository update after a successful GitHub result.
9. User's requested scope: story research, story development, plotting, outlining, scriptwriting and editorial review only. Do not create character designs, SVGs, rigs, animation assets or character-build outputs. The user handles character design separately.

## Approved project-wide collaboration rules

- Work incrementally; do not jump ahead of the agreed stage.
- Keep creative work grounded in accumulated research and previously approved decisions.
- Avoid generic nostalgia, forced sentiment, unnecessary exposition, and repetitive scenes.
- Avoid using the word “seamless”.
- A story must feel like one continuous narrative, not a catalogue or montage of nostalgic objects/games.
- Provide honest editorial critique; numerical scores are subjective editorial tools, never audience-performance guarantees.
- Do not label anything Final/Approved without explicit user approval.
- **Video title and thumbnail copy rule (updated 2026-12-17):** At the beginning of every full story script, include a proposed YouTube video title, thumbnail headline, and thumbnail subtext. The thumbnail copy should follow the supplied reference examples: simple, conversational, event-specific Bengali; a concise headline and a supporting line that adds context or emotional connection without repeating the headline or manufacturing a curiosity gap. Avoid overly poetic, abstract or generic nostalgia phrases. Keep proposed copy open for review until explicitly approved.
- **Background music prompt rule (added 2026-12-17):** At the end of every story's Markdown script file, add a separate “Background Music Generation Prompt” section. Write a ready-to-use original instrumental music prompt suitable for Google Flow Music or Suno AI, tailored to that story's setting, emotional arc, pacing and narration. Include appropriate mood, instrumentation, progression and exclusions (e.g. no vocals/lyrics when instrumental is intended). The music must support, not compete with, Bengali narration. Do not imitate existing songs or artists. This is a production prompt only; do not generate the audio unless the user explicitly asks.
- Use the mandatory Three-question Scene Admission Gate for every scene:
  1. Does it move the story forward?
  2. Does it reveal something new about a character, relationship, or emotion?
  3. If removed, would the story lose an important part?
  Keep only if all three are YES. If any answer is NO, remove or redesign.
- Apply Smoke Test and Dryness Check. For Story 01 Event Design, target Smoke Test ≥90/100 for major beats and Dryness 0–8/50.
- Full-story quality scorecard has 10 dimensions, each out of 50 (500 total): Hook, Concept, Character Development, Event & Conflict, Emotional Depth, Curiosity & Retention, Dialogue, Pacing & Flow, Authenticity & Research, Ending & Payoff. Rescore weak dimensions after revision.
- A high editorial score does not replace explicit user approval.

## Story 01 — approval log

**Working title:** নব্বইয়ের দশকের স্কুল ছুটির পরের সেই বিকেল

### Explicitly approved foundation
- Time period: 1998.
- Setting: fictional settlement between village and small town; village-rooted, rural atmosphere central.
- Narration: hybrid memoir-style and cinematic third-person, with cinematic scenes/action/dialogue dominant.
- Narration principle: do not repeatedly tell the audience the past was beautiful; let scenes, dialogue, behaviour, setting and details evoke emotion.

### Explicitly approved creative artifacts
- **Hook 1 / Version A:** explicitly approved by user on 2026-12-17. The approved wording is in `04-Hook-Development/01-school-afternoon-hook.md`.
- **Story Outline — six movements:** explicitly approved by user on 2026-12-17. The approved outline is in `05-Story-Outlines/01-school-afternoon-outline.md`.

### Selected directions, not standalone final approvals
- Event C3: “আরেকটু খেলি, তারপর বাড়ি যাব”.
- Emotional core: childhood freedom.
- Central game direction: গোল্লাছুট, especially the “শেষ দান” beat.
- Version A hook direction was initially selected for development and subsequently the exact revised hook was explicitly approved.

### Still open / not approved
- The proposed detailed ending involving everyone reaching home before Maghrib, with different departure reasons, remains a proposed direction unless explicitly approved separately.
- Exact script details, dialogue beyond the approved hook, scene-level actions and final ending image remain open to script development and review.
- YouTube title: “স্কুল ছুটির পরের সেই বিকেল”.
- Thumbnail headline: “স্কুল ছুটির পরের সেই বিকেল”.
- Thumbnail subtext: “এক দান শেষ, তারপর আরেক দানের বায়না!”. User selected this copy and then explicitly approved the complete script.


## Story 02 — approval log

- **Story:** “বাবা যখন মাসের বেতন পেতেন”.
- Full script explicitly approved by user on 2026-12-17 and saved as `06-Full-Scripts/02-father-salary-day-script-draft.md`. The filename is retained, but the file's internal status is Approved.
- The approved script includes its Background Music Generation Prompt.

## Story 03 — “মায়ের হাতের রান্না আর পরিবারের সবাই”

### Explicitly agreed series direction (2026-12-17)

The user reframed this as a three-part family-through-time series, not three separate stories about cooking or meal routines. The shared thread is the mother's cooking, while the deeper subject is family togetherness, children growing up and leaving home, and parents' later life.

- **Series name:** “মায়ের হাতের রান্না” — explicitly agreed by the user.
- **Episode 1 — togetherness:** Develop the original Story 03 foundation as the first period: the family is still together at home, sharing meals. The emotional centre is the ordinary warmth and familiarity of eating together, whose value is not fully understood at the time.
- **Episode 2 — gradual separation:** The children grow up and begin leaving home for study, work, marriage or their own lives. The family no longer gathers as it once did. Show gradual everyday changes rather than relying on one melodramatic farewell.
- **Episode 3 — parents' present life:** Mother and father live together while their children have their own lives. The mother may still cook for everyone and hope to share a meal; the children miss her cooking but cannot have it as part of everyday life. Include the parents' own companionship, habits, small joys and relationship; do not make this only a story of sadness or waiting.
- The three episodes should connect as one larger family story, but each must also be emotionally and narratively understandable on its own.
- The ending of the third episode should leave a gentle emotional invitation to spend time with one's parents, not merely sadness.

### Episode 1 — Story Foundation and Event Design

- **Status:** Explicitly approved by user on 2026-12-17. Approved foundation file: `02-Story-Foundations/03-mayer-hater-ranna-episode-1-foundation-draft.md`.
- **Family structure proposed by user:** father, mother, older son and younger daughter. The user wants the brother-sister relationship developed consistently across all three episodes: teasing, affection, sharing, the sister waiting or making small sacrifices for her brother, and the brother doing the same for her.
- **Ages included in the approved foundation:** older brother 10, younger sister 6 in Episode 1. These are approved as the starting continuity ages.
- **Additional user-requested theme:** the mother often serves everyone first and eats last; sometimes she does not get to share the meal with the family. Portray this with nuance and ordinary-life specificity, not as a universal family rule or a melodramatic self-sacrifice trope.
- **Editorial direction affirmed by user:** avoid a disconnected collection of pleasant family moments. Reveal family relationships and daily life organically through a coherent event and purposeful scenes. The user values the editorial risk assessment and wants storytelling quality given close attention.
- User explicitly confirmed on 2026-12-17 that they had already reviewed and approved the Story Foundation. Event Design is now the next stage; do not jump to hooks or outlines.
- **Broad timeline explicitly agreed by user on 2026-12-17:** Episode 1: 1998–2000; Episode 2: 2008–2015; Episode 3: 2026. Exact scene dates and continuity details remain open.

### Event Design approval (2026-12-17)

- **Concept B — “ভাই না ফেরা পর্যন্ত বোনের খাওয়া হবে না” — explicitly approved by the user.** The younger sister waits to eat until her older brother returns; a small, believable exchange reveals their sibling bond; the mother has been serving and eats later.
- Concepts A and C were considered but not selected.
- Approval is limited to the event direction. Detailed beats/scenes, hook, outline and full script remain unapproved and must be developed incrementally.
- **Detailed Event Development explicitly approved by the user on 2026-12-17**, with no requested changes. File: `03-Story-Concepts/03-mayer-hater-ranna-episode-1-detailed-event-development.md`. It contains seven connected beats. The brother's exact reason for returning late, the food item kept by the sister, and the brother's reciprocal gesture remain open creative details for outline/script development; they were not separately fixed by this approval.
- Event Design file: `03-Story-Concepts/03-mayer-hater-ranna-episode-1-event-design-draft.md`.

### Episode 1 — Hook and Full Script (2026-12-17)

- **Hook B — “একটা প্লেট এখনো পড়ে আছে” — explicitly approved by the user on 2026-12-17.** The exact approved narration copy is in `04-Hook-Development/03-mayer-hater-ranna-episode-1-hook-options.md`.
- Full script draft created at `06-Full-Scripts/03-mayer-hater-ranna-episode-1-script-draft.md` on 2026-12-17. It follows the approved six-movement outline and approved Hook B, with one continuous midday family meal as the narrative spine.
- Script details selected during drafting: brother returns after playing with a nearby friend; sister has kept a small portion for him; brother reciprocates by sharing a preferred part from his own plate. These are script-level creative choices, not separately user-approved until the complete script is reviewed.
- The script includes a Background Music Generation Prompt, as required by the project-wide rule.
- **Full script status: Explicitly approved by the user on 2026-12-17.** The approved version is saved as `06-Full-Scripts/03-mayer-hater-ranna-episode-1-script-approved.md`.

## Story 05 — approval log

- **Story:** “খাতার শেষ পাতায় কার নাম?”
- The user explicitly approved the revised full script on 2026-12-17. GitHub status was updated to **APPROVED — User Approved on 2026-12-17** in `06-Full-Scripts/05-khatar-shesh-patay-kar-nam-script-draft.md`.
- Approved language corrections include consistent family terms “আব্বা/আম্মা”, “এখন” → “অহন”, and the spoken phrasing “স্বামী মারা যাওয়ার পর মাইয়াটারে নিয়া একাই থাকতেন।”

## Current workflow state

- Story 01: approved and closed.
- Story 02: full script approved by user on 2026-12-17.
- Story 03: three-part series direction, series name “মায়ের হাতের রান্না”, and broad timeline agreed on 2026-12-17. Episode 1 foundation, event direction, detailed event development, outline, hook and full script are approved. Episode 2 foundation is also approved. **Episode 2 Event Design decision (2026-12-17):** User explicitly wants all three concepts A, B and C combined into one connected story, not a single selected concept. The integrated direction is approved. Detailed Event Development is drafted in `03-Story-Concepts/03-mayer-hater-ranna-episode-2-detailed-event-development.md`; it combines the changing family meal schedule, the tiffin/home-food connection as the older brother spends more time away, and a later rare day when everyone makes time to eat together. The identified risks are addressed in the development document. **Current next step: user reviews the integrated Detailed Event Development.** Do not start Hook or Outline until this event development is reviewed/approved.
- Story 05: full script approved by user on 2026-12-17.
- During scriptwriting, maintain the user's scope boundary: story and plot only; no character design/build.


### Episode 2 — work update (2026-12-17)

- User instructed to begin work according to the agreed workflow.
- Revised the Episode 2 Detailed Event Development to clarify the proposed age continuity, the older brother's possible study/training-to-work progression, the practical reason for carrying lunch, and the ordinary-day setup for the 2015 family meal.
- Updated file: `03-Story-Concepts/03-mayer-hater-ranna-episode-2-detailed-event-development.md`.
- **Status remains: Revised working draft — awaiting user review; not approved.** The combined A/B/C direction remains approved, but this revision is not yet approved. Next stage after explicit approval: scene-based Story Outline.

### Episode 2 — central-event revision and Story Outline (2026-12-17)

- User reviewed the integrated Event Development and identified gaps in causal continuity, the older brother's study/training-to-work progression, the motivation for the 2015 family meal, sibling relationship development, parents' roles, and an unsupported assumption about the father's work schedule.
- User accepted the editorial decision to make one central family event the story's spine rather than arranging three separate events across 2009, 2012 and 2015. User explicitly instructed: proceed to Story Outline, strengthen the event logic and retention through story structure rather than by merely increasing dialogue or emotional language.
- The revised direction is accepted for outlining. The central event is a 2015 family lunch that the family has promised to share; the 2009 and 2012 moments are short, causally triggered flashbacks that explain how their meal routine and sibling care changed. They are not standalone story episodes or a disconnected nostalgia montage.
- Mandatory language rule reaffirmed by user: regional spoken Bengali must shape narration as well as dialogue, including sentence construction, verb forms, word choice and oral rhythm. Preserve আব্বা/আম্মা, অহন, মাইয়াটারে where contextually appropriate, and the user's previously specified spoken phrasing. Do not use a few dialect words over otherwise standard written Bengali.
- Created 03-Story-Concepts/03-mayer-hater-ranna-episode-2-story-outline.md.
- Current status: Story Outline drafted and awaiting user review; not approved. Hook Development and Full Script remain separate later stages and must not begin until the Outline is approved.
### Episode 2 — Story Outline review and Full Script draft (2026-12-17)

- User reviewed the Episode 2 Story Outline and said it was stronger and looked good; user agreed to proceed to Full Script writing. This is approval to proceed with scriptwriting, not approval of the full script itself.
- Created `06-Full-Scripts/03-mayer-hater-ranna-episode-2-script-draft.md`.
- Script structure: 2015 family lunch is the central event; 2009 and 2012 memories are triggered by present-day food/objects and return to the central event. The 2012 tiffin carrier is established as a practical object with a history, not an abstract symbol.
- The draft includes proposed YouTube title and thumbnail copy at the beginning, and a story-specific original instrumental music prompt at the end.
- Regional spoken Bengali is required throughout narration and dialogue, not just selected dialogue words. Keep আব্বা/আম্মা, অহন, and the user's established regional phrasing consistent.
- **Current status:** Full Script is a draft awaiting user review; title/thumbnail copy are proposed, not approved. Do not mark the script approved until the user explicitly approves it.

### Episode 2 — narrator language revision (2026-12-17)

- User identified that the Episode 2 full-script narrator still sounded too standard/formal Bengali, despite some regional vocabulary and dialogue.
- Revised the narration throughout `06-Full-Scripts/03-mayer-hater-ranna-episode-2-script-draft.md` to use more natural regional spoken sentence structures, verb forms, word choices and oral rhythm, not merely isolated dialect words.
- Preserved the story events and dialogue while revising narrator passages. The script remains a draft awaiting user review; this language revision is not approval of the full script.


### Episode 2 — full-script structural and emotional revision (2026-12-17)

- Following the user's instruction, revised the full script beyond surface-level narration polishing, focusing on three priorities: story logic, consistent regional spoken narration, and a stronger emotional payoff.
- Updated `06-Full-Scripts/03-mayer-hater-ranna-episode-2-script-draft.md`.
- Structural changes: the 2015 lunch now has a clearer action chain; the brother's work call delays the promised meal; the mother and sister actively prepare rather than only wait; the sister notices the mother's effort; the brother returns and joins the meal. The 2009 and 2012 memories now connect more directly to the sister's changed role and the tiffin's practical history.
- Emotional payoff: the siblings exchange food in a way that recalls their earlier everyday care, while the mother and father participate in the shared meal. The tiffin returns as a natural household object rather than an over-explained metaphor.
- Narration has been rewritten toward consistent oral regional Bengali sentence construction and rhythm. It remains subject to a read-aloud language pass.
- **Status:** Revised Full Script Draft — awaiting user review. This revision is not approved. Title and thumbnail copy remain proposed.
- Confirmed commit: `a051b456322b1c6a15b8163f6b9f28fcf1e0b42d`.


### Episode 2 — second full-script revision and editorial QA (2026-12-17)

- At the user's request, revised the full script again to address the five weaker dimensions from the prior 397/500 review: pacing and transitions, spoken authenticity, event logic/conflict, curiosity/retention, and character development.
- Strengthened the 2015 lunch's causal chain: the brother's explicit promise the previous night, the family's preparations, the work call that interrupts the meal, the sister's active role in preparing the table, and the brother's more concrete commitment to coordinate the next visit.
- Reworked the 2009 and 2012 flashbacks so each is triggered by an object/action in 2015 and directly advances the changing family routine. The sister's growth is shown through practical actions; the brother's care is shown through his attention to her exam and preferences, not explanatory narration alone.
- Revised narration and dialogue for more consistent regional oral phrasing. A final read-aloud check remains necessary; the authenticity score is therefore not overstated.
- Updated script: `06-Full-Scripts/03-mayer-hater-ranna-episode-2-script-draft.md`.
- Revised editorial score: **455/500** (previous 397/500). Revised dimensions: Hook 46, Concept 47, Character 45, Event/Conflict 45, Emotional Depth 46, Curiosity/Retention 45, Dialogue 45, Pacing 45, Authenticity/Language 44, Ending/Payoff 47.
- **Status: HOLD — awaiting user review; not approved.** The score is an editorial assessment, not a performance guarantee. Do not mark approved until the user explicitly approves the full script.


### Episode 2 — third full-script editorial revision (2026-12-17)

- User clarified that no single line or specific issue prompted the request; the script felt solid but needed another independent editorial pass. User explicitly delegated the judgment: remove artificial or weak parts and make the story genuinely meaningful, with audience engagement in mind.
- Re-read the current full script and revised it at the story level rather than waiting for line-by-line notes.
- Main editorial decision: remove the contrived situation in which the whole family keeps waiting for the brother. In the 2015 central event, the family begins eating naturally while keeping his portion covered; he joins after his work call ends.
- Removed the overly neat promise of a next-Friday lunch. The tiffin's return is now practical: the brother says he may use it again when he has to be out at lunchtime. The tiffin remains a real household object, not a forced metaphor.
- Reduced repeated explanatory dialogue and strengthened the cause-and-effect link between the 2009 covered bowl, 2012 tiffin routine and 2015 family lunch.
- Updated `06-Full-Scripts/03-mayer-hater-ranna-episode-2-script-draft.md`.
- Revised editorial assessment: **463/500**, still **HOLD — awaiting user review; not approved**. Scores remain subjective and do not guarantee popularity. Actual narration duration and read-aloud dialect check remain outstanding.
- Script update commit: `fe2727d4aec9d78823327a9b0a687016c1e9a479`.


### Episode 2 — Full Script approval (2026-12-17)

- User explicitly approved the third full-script revision of **“বড় হয়ে যাওয়ার দিনগুলো”** on 2026-12-17.
- Updated `06-Full-Scripts/03-mayer-hater-ranna-episode-2-script-draft.md` status to **APPROVED — User Approved on 2026-12-17**. The approved version is the third editorial revision (463/500 editorial assessment).
- Approval applies to the full script only. The proposed YouTube title and thumbnail copy remain proposals unless separately approved.
- Episode 2 full script is now closed as approved. Next step in the three-episode series is Episode 3 development, following the established workflow and approved series direction.
- Confirmed script approval commit: `2f68da319740af51f1cedb977272896e1573aac7`.


### Episode 3 — Full Script approval (2026-12-18)

- User explicitly approved the full script **“চৌদ্দজনের খাবার”** on 2026-12-18.
- Approved file: `06-Full-Scripts/03-mayer-hater-ranna-episode-3-script-approved.md`.
- Editorial assessment recorded in the approved file: **484/500**. This is a subjective editorial score, not a guarantee of audience performance.
- Approval applies to the full script. The proposed YouTube title and thumbnail copy are included as production proposals and are not separately approved unless the user confirms them.
- Episode 3 full script is now approved. This completes the three full scripts in the “মায়ের হাতের রান্না” series.
- Confirmed script commit: `43d49398d20b052774ef0bc653b9ad332c226c1e`.
