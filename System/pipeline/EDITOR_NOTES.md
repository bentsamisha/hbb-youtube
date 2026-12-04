# Editor notes (Mykhailo's lasting feedback)

The Claude editor reads this before every edit and appends a dated line when a change request says it's a lasting rule.

- 2026-11-19: Episodes 1-11 are published and locked; never re-edit or re-upload them.
- 2026-11-19: Descript labels the speaker "Michael"; captions and text always say "Mykhailo".
- 2026-11-19 (Ep 12 review): **Retakes: use his LATEST take** of a line. He re-records until it's right, so the last
  complete attempt is the one he wants. Don't stitch an earlier take with a later one.
- 2026-11-19 (Ep 12 review): **His face must never go down** (looking at notes/prompter between attempts). End a kept
  range BEFORE his head starts to move and start the next one only once he is looking at the lens again. Check with
  frames: for every cut, look at a frame ~0.3 s before each range end and ~0.2 s after each range start; if he is
  looking down, move the cut.
- 2026-11-19 (Ep 12 review): **No jumpy joins.** Never join two pieces of one sentence across a long pause or a
  head/position change ("Add one question to your change | or release process" jumped in sound and picture). Use one
  continuous take of the whole sentence; if none exists, cut at a sentence boundary in the silence, not mid-sentence.
- 2026-11-19 (Ep 12 review): **Don't rush the ending.** In the sign-off and the next-video tease keep natural pauses
  (0.5-0.8 s) between sentences, and a full beat before "link below" / the last line. Fast-cut endings feel like
  he's being chopped off. Elsewhere the normal tight pauses are fine.
- 2026-11-19 (Ep 12 review): the company card (`brand`) is small and sits low in the bottom-left; the `subscribe`
  graphic is only the button, bottom-right, no extra line of text. Both are built that way in motion.py.
- 2026-11-19 (Ep 12 review): every video gets the channel's own generated music (assets/music, mixed automatically):
  a calm bed under the talk and a track that builds during the next-video tease and lands on the end card. Nothing to
  do in edit.json; just keep the tease as the last spoken part before the end card.
- 2026-11-20 (Ep 13 review): **Text inside every yellow (or navy) pill is centred, with the same space before and after
  the words.** motion.py draws all pills through `pill()`, which centres by the real ink. A `tag` under a list sits
  right under the last item; never let a pill float alone at the bottom of a panel.
- 2026-11-20 (Ep 13 review): when he repeats a phrase ("in July ... in July") or restarts a sentence, keep only the
  last complete version; never leave both. Drop throwaway fragments between two lines (e.g. a half-started aside
  before "I'm not a lawyer") so one line runs straight into the next.
- 2026-11-20: review renders are 1080p (fast); when a folder moves to 3 Approved the pipeline renders the final in 4K
  (camera at full 4K, graphics drawn at HD and scaled) and uploads that. Nothing to do in edit.json.
- 2026-11-28 (Ep 14 review): **No two graphics may ever be on screen together, and every graphic must sit fully
  inside the frame.** End each one (until incl. its fade) before the next starts; a chapter sting lasts 3.6 s, so the
  next card starts after it. Keep panel kickers short (they don't wrap). Every card's text must be fully visible for
  at least 1.5 s before it leaves. Anchors match the words AFTER `fixes`, and a word starting before a keep range is
  not in the kept words: re-check every phrase you anchor on, or a failed match falls back to a single word elsewhere.
- 2026-11-29: **"Again" marks a retake.** When Mykhailo says "again" (the transcript may write it "gain", "a gain",
  "ok again"), the attempt of that passage just before it failed. Cut that failed attempt (from where the redone
  passage starts, not everything earlier) together with the word "again", and keep the attempt after it. If he says
  "again" once more, that attempt failed too. The take with no "again" after it is the good one.
- 2026-11-29 (from Ep 17): **"Wait, one more thing" before the next-video tease.** From Ep 17 the script has a short
  hook after "like and subscribe" ("Wait, wait. Don't go yet..." / "Hold on, before you click away..."), so viewers
  don't treat the subscribe line as the end. Keep it with its natural pauses and put a `lower` card on it:
  `{"type": "lower", "kicker": "Wait", "title": "One more thing", "accent": ["One more thing"]}` from the hook's first
  word (after the `subscribe` button has ended) until just before the `next` card's anchor, as the "Before you go"
  card in Ep 14 at 6:12. Add a `zoom` cue `{"kind": "in"}` from the hook to the end of the tease so the camera
  punches in on "Wait". Never cut the hook as a throwaway line.
- 2026-12-04 (confirmed by Mykhailo on EP.15/EP.16 review): **The tease hook is ALWAYS kept, in every episode**, also when
  it is not in the script and he improvises it ("Please, please wait, wait", "This is not the end of the video. Wait
  for this."). Take its last good take (the "again" rule applies) and put it right after the `like and subscribe`
  clip. The treatment is the one above: a `Wait · One more thing` lower card on the hook (about 4 s, ending before the
  next lower card) and a `zoom` `{"kind": "in"}` from the hook to the end of the tease. If a lower card in the tease
  is anchored on a mis-transcribed phrase, anchor it on its source second instead. Reference: EP.15 v2 at 5:20.
