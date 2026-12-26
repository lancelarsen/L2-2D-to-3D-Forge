---
name: l2-voice-acting
description: Cast and direct spoken character dialogue. Use for voice auditions, saved voices, emotion, intonation, pronunciation, alternate reads, flat or mechanical pacing, emphasis within phrases and timing speech to player actions. For input recognition or microphone setup, use the project's input workflow.
---

# Voice Acting

## Keep the Character Recognizable

Start with the player's last action, who can hear the speaker and what the speaker wants to happen next. Preserve the requested words and language. For a script or advice request, deliver the text. For a recording, follow the available speech tool's voice, consent, recovery and delivery instructions. With Sound, read the generate-audio skill and its speech guide.

- **Established character.** Find the private character folder. Read `voice.json`, the acting notes and the selected audition or approved dialogue script. Check the exact voice ID and play the original reference. A nickname or audition number alone can select the wrong speaker. Resolve conflicts before rendering. Keep the approved voice when the user changes the delivery.
- **Open role.** Compare distinct eligible voices on one representative line at similar listening levels. Include a change of thought and a difficult name if appropriate. Keep the wording, direction, distance and time budget comparable. Number the options and leave room for the last syllable. For an eight-voice reel, eight-second starts work only if every read fits. Let the user choose.
- **Save a choice.** In the character's own records, link the role, exact voice ID, provider, approved audition, reference audio and optional checksum. Keep a reusable performance guide. Track delivery experiments separately from the approved speaker. A selected catalog voice can be reused directly. Get authorization before creating a new private voice.

## Direct the Change of Thought

Give the actor something to react to. Imagine the apprentice's fingers trembling as the flame flickers. The flame steadies and the teacher sees an opening. Translate those events into audible choices.

| Intention | Direction to Try |
|---|---|
| Calm a worried student | Ease the first consonant, slow down and let the pitch settle on the reassurance. Leave space to breathe. |
| Show pride or delight | Let a smile appear when the player succeeds. Lift one word and let the following phrase move faster. |
| Show surprise or amusement | Break the expected rhythm. Take a small breath before the discovery or let the joke land quietly on its last word. |
| Lose patience | Shorten the lead-in and sharpen one consonant. Keep the actual instruction clear. |
| Warn of danger or show anger | Decide how far the warning must carry. Reserve the strongest stress for the action the listener needs to take. |
| Give a confident command | Keep the voice supported and close. Lift the cue, connect the quick words in one breath and land on a clear final consonant. |

Give the speaker the previous line or action as context. What did they expect? What just changed? Use a playable intention such as "buy the pupil time" or "warn them before they reach the edge." Keep that context out of the spoken text. A breath, hesitation or broken rhythm should come from what the character is doing. Preserve locked dialogue without adding filler. See [DB Cooper on directing game dialogue](https://designingsound.org/2013/09/09/sounding-real-directing-vo-for-games/).

For a read **between two examples**, listen to both at similar levels. Identify what stays fixed and where they diverge. Choose separately how fast the words move, how far the voice carries and how sharply pitch changes. A louder whisper still sounds whispered. Record a connected performance at the intended effort. Avoid blending overlapping dialogue or averaging waveforms.

## Vary Pacing and Emphasis Within Each Phrase

Group words by the thought the listener needs to follow. Start with one focus word per thought. Move the stress when the meaning changes. "Open your **hand**" tells the pupil what to move. "**Open** your hand" corrects a pupil who keeps closing it. See [Baruch College on contrastive stress](https://tfcs.baruch.cuny.edu/contrasting-and-clarifying/).

In English, let familiar words and small connecting words run together lightly. Try lengthening the stressed vowel or changing its pitch before raising the volume. Keep key sounds clear without punching every consonant. Follow the speaker's language and accent when choosing what to shorten. See the [British Council's rhythm guide](https://www.teachingenglish.org.uk/professional-development/teachers/knowing-subject/rhythm).

### From Reassurance to Action

> Steady. Now open your hand.

| What the Speaker Sees | Words | Direction |
|---|---|---|
| The pupil is trembling. | Steady. | Let the vowel carry the word. Keep it voiced as the pitch settles and the sound tapers. |
| The shaking stops. | Now | Wait for that change. Give the cue a short, distinct beat. |
| The pupil is ready to move. | open your hand. | Glide through "open your" and give the vowel in "hand" more time. Leave room for the word to finish. |

Keep "open your hand" connected in one cue. If "Now" runs into it, give "Now" a separate cue in the same performance. Leave a pause when the speaker is waiting for something. Elsewhere, a change in pitch or vowel length can carry the thought forward without silence.

## Record and Time the Line

With Sound, use the approved `voice_id` with `extend_audio` for a fresh reading. Use the matching continuation only for a true continuation. Describe the situation, delivery and microphone perspective in the caption. Let the voice reference supply identity. Record each speaker dry and separately.

Separate the direction for the whole scene from a change at one word, as in [GenMedia Voice Director](https://www.skills.sh/googlecloudplatform/genmedia-creative-studio/genmedia-voice-director). With Sound, keep the overall delivery in the caption. Put a brief cue just before the affected words, such as `[quick through the first two words, settling on hand] open your hand.` Keep exact dialogue outside brackets. Keep rehearsal marks, extra punctuation and other providers' tags out of the script.

Use timed rows at changes of intention. Leave room to breathe and finish the final sound. Save the request beside each source take, including voice, timings and seed when used. Keep the complete WAV and its matching private continuation file together. Preserve originals when editing.

For recurring names or invented terms, keep the approved pronunciation and a short example with the character. Check it in context with the selected voice. For separately recorded lines, listen across the join for a change of accent, distance, energy or breath. Carry the previous line's intent into the reply. The [ElevenLabs speech skill](https://www.skills.sh/elevenlabs/skills/text-to-speech) illustrates why neighboring lines matter for continuity.

For a Forge character with a saved voice and timed script, run this optional check from the Forge checkout before recording. It compares the voice ID, verifies the reference checksum when supplied and checks cue order. Use `--line` to compare every take to one exact line. Omit it for a batch of different lines by the same speaker. Reported gaps describe the plan. Listen to the result to find the actual pauses.

```sh
python scripts/voice_check.py voice/voice.json voice/scene/script.json --line "Steady. Now open your hand."
```

For an interactive lesson, separate the instruction, wait and response. Let the player's confirmed action trigger the next cue. Check delayed, missed and repeated inputs for interruptions or premature praise. For a fixed animation, align to the visible event and measure the spoken onset in the final audio. Hand the edited timings to character animation for mouth, eyes, breath and gesture. Recheck sync after any cut. Keep a voice-only request scoped to audio.

## Listen and Correct

1. Listen at normal speed with the script and visuals hidden. Which word stood out? Where did the pace change? What did the speaker notice? Compare what you heard with the intended meaning and approved voice. Then check the exact words, names and endings against the script.
2. Diagnose the first miss. If the words sound evenly spaced, shorten the lead-in and let the stressed syllable last longer. If the pitch stays flat, try a lift or fall on that vowel. Play adjacent lines together. If each has the same rise, pause and emphatic finish, let an unfinished thought carry forward and vary where the reply lands.
3. Change one thing you can hear, then replay it. If slowing down leads to an unintended whisper, ask for a gentle, supported speaking tone. If the whole line comes out shouted, put the urgency on the action cue. Prefer a connected take. Follow the audio tool's correction limits. Never replace an uncertain or blocked generation.
4. A single speed change keeps the same relative rhythm. On an edit copy, ease into and out of local timing changes. Check for pitch drift, stretched S sounds and clipped consonants. When reusing part of a take, match the tone, breath and background across the join.
5. Play the changed phrase from each reading back to back, then play the whole line. Check that the same person seems to be speaking on both sides of an edit. Match listening levels while preserving the contrast within a take. Pitch and loudness measurements can locate a change. Judge its emotional effect by ear.
6. Listen through the final export. Check distortion, silence, duration and playback in each delivered format. Verify the full scene only when requested and available. Call out uncertain words, timing or untested sync.

Keep the final recording, source takes, request and edit notes with the character. Explain what changed and which performance remains proposed. Share the requested audio and keep provider receipts, continuation files and private character records out of the shared skill.

## Finish Each Character Turn

Follow the user's standing GitHub and private character backup instructions when configured. Respect local-only requests. Verify the relevant checks, review and commit only the authorized changes and confirm the remote commits. Verify backups before cleaning up this turn's disposable files. Preserve originals and other work.
