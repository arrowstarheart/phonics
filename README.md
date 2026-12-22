# phonics

**Snowflake Sounds**: a calm phonics app that helps children learn to read and spell in British English.

Open `index.html` in a browser. Keep the `audio` folder next to it. There is no build step, and it saves progress on the device.

## What it covers

- All 44 sounds, with every spelling, in one-syllable words. There are 6 stages: short vowels, consonants, consonant teams, long vowels, gliding vowels and r sounds.
- A **Longer words** section for spellings that only appear in words with more than one syllable, such as ti in motion and y in baby.
- 72 **tricky words**, each with its own set of 10 or more short winter-themed sentences. The tricky word is shown on a pink chip.

## Daily lesson

113 guided lessons of about 15 minutes for a child and a grown-up, built on Orton-Gillingham ideas. They run in 8 parts: first letters, more letters, letter teams and blends, magic e, vowel teams, r sounds, rare spellings, and longer words.

- **Six steps**: listen, cards, blend, new (see, say, write in the air, trace), read, spell.
- **Splitting longer words** (part 8): find the vowels, tap where to split, read one beat at a time, then join. This step replaces Blend and covers small words joined together, two consonants, blends, one consonant (try both ways), endings and beginnings, consonant + le, two vowels, lazy vowels and three beats.
- **Fair words only**: every word uses only spellings and tricky words already taught. Keep this rule when adding lessons.
- **Scoring**: the grown-up taps Not yet, With help or Got it. A missed word gets a cue that matches the mistake, then comes back later. An item is secure after a clean answer on 3 different days.
- **New words check**: each part ends with six words that never appear earlier in the lessons.
- **Sound**: recorded clips say whole words. A grown-up can record the single sounds, which stay on the device.

To add a lesson, add a line to `MORE_TEXT`, and list how each new word splits into spellings in `DSEG_TEXT`. Spellings are in `DU_TEXT` and tricky words in `DT_TEXT`. Longer words also need their split in `SPLIT_TEXT`.

Lesson progress is stored separately from the rest of the app (`snowflake-lessons-v1`).

## How each sound works

- **Meet**: all the spellings of the sound, plus a short rule.
- **Blend**: tap the letter tiles from left to right, then blend them into the word.
- **Sort**: choose which spelling a word uses.
- **Spell**: build the word from tiles, with other spellings of the same sound as decoys.
- **Read**: short sentences made from sounds already taught.

## Word audio

Every spelling word has a clip in `audio/`, played by the "Hear the word" button. If a clip is missing, the device voice is used instead.

The clips are computer-made with [Kokoro](https://github.com/thewh1teagle/kokoro-onnx) (Apache 2.0 model, British voice `bf_isabella`), using British dictionary pronunciations. To add a word, save it as `audio/<word>.mp3`, in lower case.
