# phonics

**Snowflake Sounds**: a calm phonics app that helps children learn to read and spell in British English.

Open `index.html` in a browser. Keep the `audio` folder next to it. There is no build step, and it saves progress on the device.

## What it covers

- All 44 sounds, with every spelling, in one-syllable words. There are 6 stages: short vowels, consonants, consonant teams, long vowels, gliding vowels and r sounds.
- A **Longer words** section for spellings that only appear in words with more than one syllable, such as ti in motion and y in baby.
- 72 **tricky words**, each with its own set of 10 or more short winter-themed sentences. The tricky word is shown on a pink chip.

## Finding your way

Four tabs at the top, hidden during a lesson:

- **Today**: opens first. It carries on with the lesson and step the child was on, and offers the last topic opened.
- **Topics**: all the sounds, tricky words, tracing and spelling rules.
- **Themes**: pick a look.
- **Progress**: for the grown-up. Lessons done, words learnt, recording the sounds, and starting again.

Back buttons go back one word or sentence.

**Settings**: a button at the top of each tab, to change the child's name and age. Both stay on the device (`snowflake-child-v1`).

**Guide**: a button beside Settings that explains the app to the grown-up: each section, the scoring buttons, how review cards are picked, and when to move on. The text is in `GUIDE`. Update it when any of those change.

## Onboarding and reading check

A first visit asks the grown-up two questions, lets the child pick a theme, then runs a short reading check that suggests a starting lesson. Devices that already have progress skip this. **Assess my child** on Today and Progress runs the check again at any time, starting from the child's current part.

- The games are in `CHECKS`, in lesson order. Each item is tied to the lesson that teaches it. A word game needs 4 of 5 and ends after 2 misses.
- The suggested lesson is the one that teaches the first thing missed. Pass marks are our own judgement, not a validated test.
- Moving to the suggested lesson never removes lessons already done. Earlier lessons not done are marked Checked.
- Do not use a "New words check" word in `CHECKS`. Those must stay unseen until their lesson.

**Trace words**: the child reads a word, traces it, then reads it again. There is one set per lesson, using only sounds already taught.

## Themes

The grown-up can pick a theme on the Themes tab: Snowflake, Moonlight, Swing, Tower, Bramble, Wonderland, Zoo, Kitty or Puppy. It changes the colours, pictures, tricky-word sentences and sound sentences, and is remembered on the device. Daily lesson sentences are the same in every theme. To add a tricky word or sound, add its lines to each theme in `THEME_TEXT` too. A new theme also needs its sky colour in `SKIES`.

## Daily lesson

125 guided lessons of about 15 minutes for a child and a grown-up, built on Orton-Gillingham ideas. They run in 9 parts: first letters, more letters, letter teams and blends, magic e, vowel teams, r sounds, rare spellings, longer words, and word endings.

- **Six steps**: listen, cards, blend, new (see, say, write in the air, trace the small letter and then the capital), read, spell.
- **Splitting longer words** (part 8): find the vowels, tap where to split, read one beat at a time, then join. This step replaces Blend and covers small words joined together, two consonants, blends, one consonant (try both ways), endings and beginnings, consonant + le, two vowels, lazy vowels and three beats.
- **Syllable types**: closed, open, magic e, vowel team, bossy r, and consonant + le. A Sort step asks which type a word is. It appears when a type is taught and in later checks.
- **Rule cards**: spelling rules with a memory trick and three quick tries, such as k with the stick letters E, I and Y. The card comes back when a spelling goes wrong. The Spelling rules page keeps them all.
- **Endings** (part 9): find the ending, find the base word, then read it and say what it means. Covers -s, -es, -er, -est, -ing, -ed, -ly, -ful, -less and -ness, with the rules for doubling, dropping e, and changing y to i.
- **Trace letters page**: any small or capital letter, at any time.
- **Fair words only**: every word uses only spellings and tricky words already taught. Keep this rule when adding lessons.
- **Scoring**: the grown-up taps Not yet, With help or Got it. A missed word gets a cue that matches the mistake, then comes back later. An item is secure after a clean answer on 3 different days.
- **New words check**: each part ends with six words that never appear earlier in the lessons.
- **Sound**: recorded clips say whole words. A grown-up can record the single sounds, which stay on the device.

To add a lesson, add a line to `MORE_TEXT`, and list how each new word splits into spellings in `DSEG_TEXT`. Spellings are in `DU_TEXT` and tricky words in `DT_TEXT`. Longer words also need their split in `SPLIT_TEXT`, and words with endings need their base word and rule in `ENDS_TEXT`. Rule cards are in `HOOK_TEXT`.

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
