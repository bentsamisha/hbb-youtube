# HBB autopilot: how it works

```
1 Inbox  ->  transcribe + match the script + Claude edit + render  ->  2 Review  ->  (you) 3 Approved  ->  4 Scheduled  ->  5 Posted
```

## Weekly use (about 15 minutes of your time after recording)
1. Record the episode from the prompter. Retakes are fine: just say the sentence or paragraph again,
   the pipeline keeps the **last complete take** of every script paragraph.
2. Put the SD card in the Mac. New clips (recorded after 20 Nov 2026, longer than a minute) are copied into
   **`HBB/1 Inbox`** by themselves and you get "Card imported": eject the card then. No renaming needed: the
   pipeline recognises the episode from what you say against the scripts. Record **one clip per episode**.
   The card is never changed; `System/imported.json` remembers what was copied. The first time, macOS may ask
   whether Python may access removable volumes: allow it. (Copying by hand still works: drop the file or a folder
   named e.g. `EP12` into `1 Inbox`.)
   Once picked up, the footage moves to `Raw Footage`.
3. You get "New recording", and 20-40 minutes later "Ready for review" (4K takes a while on the MacBook).
4. Open **`HBB/2 Review/EP.12 <name>/`**:
   - watch `EP.12 <name>.mp4` and look at `cover.jpg`
   - read `YOUTUBE.txt` (title options, description, tags, pinned comment, card times)
   - watch the vertical Shorts in `Shorts/` and read `SHORTS.txt` (2 per episode, 3 for a long one). Approving the
     folder approves them too; they go live at 12:00 on the Wednesday, Friday (and Sunday) after the episode.
   - B-roll: the script's B-roll moments are already covered by animated explainers (like EP.11 v3). If you still want
     a real clip somewhere, save it as `broll_01.mp4` ... in the episode's `B-roll` folder and say where in
     `CHANGES.txt`; the video is rendered again by itself ("Updated" notification).
   - **Want changes?** Create `CHANGES.txt` in the episode folder and write in plain words what to change
     ("use the first take of the intro", "the on-screen text at 02:10 should say ...", "title option 2").
     Claude redoes it. If it's a lasting rule, say so; it goes into `System/pipeline/EDITOR_NOTES.md` for every future video.
   - **Happy?** Drag the whole folder into **`3 Approved`**.
   - **No time?** Nothing is skipped: Thursday 18:00 you get a reminder, and Friday 18:00 the oldest episode still in
     `2 Review` (without a `CHANGES.txt`) is approved as it is when the coming Monday is still empty ("Auto-approved").
5. Approved: uploaded right away as private with a publish time (next free Monday 09:00 Lisbon), with the thumbnail,
   subtitles, description and tags. YouTube publishes it itself.
6. Cards and end screen: Claude adds them in YouTube Studio through Claude in Chrome (the API can't set those),
   from the to-do list in `System/studio_queue.json`; see `Studio Links.md`. When the next episode goes live, the
   previous one's "next video" card and end screen are pointed at it.
7. LinkedIn: about 10 minutes after it's live, Claude posts the launch post from `LINKEDIN.txt` (after your yes in the
   chat only if not approved with the episode) and puts the YouTube link in the first comment; see `LinkedIn Posting.md`.
8. After it's live: Claude posts the pinned comment from `YOUTUBE.txt` under the video and pins it (Monday run).
9. Comments: every morning Claude reads new YouTube and LinkedIn comments and drafts replies in the chat.
   Claude never posts a reply: you copy the ones you like.
10. Archive: once an episode is live, the finished video goes to its numbered folder on Google Drive (next to
    `Video_N_Script`) as `Episode N HBB.mp4`, its Shorts as `Episode N Short 1.mp4` and so on. Each file is checked
    on Drive (same size, same MD5 checksum, same picture size once Drive has processed it) and only then deleted
    from the Mac to save space. Needs Drive write access once: `hbb.py auth drive` (the Mac reminds you).

## What the edit does
- **Retakes and pauses**: every paragraph of the production table is matched to the transcript; the last complete
  take wins, repeated phrases inside a take are cut, pauses longer than about half a second are tightened.
- **The look is the published EP.11 v3**: navy cards with a gold edge, Fraunces + Outfit type, honeycomb hexes.
  Claude places the graphics from the script's Details column, timed to the words you say:
  hook title and name card, key lines, chapter stings with a 1-2-3 hex tracker, split screens (you slide right, a
  cream panel opens on the left) for agendas, lists, checklists and definitions, full-screen explainers instead of
  AI B-roll (clause on a paper sheet with a highlighter, two-column comparisons, citation cards), the LinkedIn card,
  the subscribe click and the brand card at the sign-off.
- **Camera feel**: slow zoom in at the opening, a 1.2x punch-in that alternates at bigger cuts, a very slow push,
  a gentle zoom out at the sign-off.
- **Captions**: a clean `.srt` from the transcript, uploaded as YouTube subtitles (not burned in, like v3).
- **End screen**: 12 s cream honeycomb card with the logo, the tagline and two frames for YouTube's end-screen videos.
- **Output**: 1080p 25 fps (the graphics are drawn at 1080p, like v3).
- **Sound**: rumble filter, light denoise (the LG air conditioner), gentle compression, loudness -14 LUFS for YouTube.

## Settings (`System/pipeline/config.json`)
- `autopilot.first_slot_date`: no video goes live before this day (set to 2026-11-23 so Ep 12 is the first). Clear it once it has passed.
- `autopilot.review_deadline`: reminder / auto-approve times (`"thu 18:00"`, `"fri 18:00"`); `"on": false` turns it off.
- `autopilot.card_import`: SD card import; `since` (only clips recorded after it), `min_seconds` (shorter test clips are ignored).
- `autopilot.post_times`: e.g. `{"mon": ["09:00"], "thu": ["17:00"]}` for two slots a week.
- `look.face_x` / `face_y`: where your face sits in the frame (0..1), used for punch-ins and the thumbnail.
- `brand`: name, role line, tagline and colours used on the cards.
- `fixes`: words Whisper mishears, `[heard, correct]`.

## Check the queue
```bash
~/HBB/System/pipeline/.venv/bin/python ~/HBB/System/pipeline/hbb.py status
```
The Mac must be awake for the edit and the upload. If it sleeps, everything continues when it wakes up.
