# Korean 1A Word Deck

A single-page flashcard trainer for beginner Korean. It follows *Sejong Korean 1A* from the Hangeul introduction to Unit 3, and it also includes words from my own class notes.

**Live version:** `https://zh9muting.github.io/korean-1a-word-deck/` (this works once GitHub Pages is turned on, see below)

## What it does

- **Letters first, then words.** There are 12 stages: basic vowels, basic consonants, combined vowels, strong consonants, final consonants (받침), double finals and linking, Hangeul and culture, greetings and classroom phrases, Units 1–3, and dates. Each stage unlocks once 80% of the previous stage has been answered correctly at least once.
- **Spaced repetition.** You recall the answer, flip the card, then grade it *Again*, *Hard* or *Good*. Pressing *Good* schedules the card for 1, 3, 7, 14, 30 and then 60 days later. *Today's review* shows the cards that are due plus a set number of new cards each day.
- **Produce the Korean.** Once a word is familiar, its card shows the English first, so you have to come up with the Korean.
- **Fill-in-the-blank sentences** practise grammar: 이에요/예요, 은/는, 이/가, 이/가 아니에요, 에 있어요/없어요, and 이/그/저.
- **Memory hooks** link Korean sounds to English or Malay words, for example 나라 → *negara* and 바지 → *baju*.
- **Source tags.** Every card is marked **Textbook** or **Your notes**.
- **Audio.** The speaker button reads the word aloud using the device's Korean voice. A Naver Dictionary link is there as a fallback.
- **⭐ Exam prep.** A special set for the final exam: days of the week, months, Sino-Korean number and phone-number practice, date sentences, and O/X (true/false) cards. It also mixes in every exam-scope card from the other stages (Units 1–3, dates, food). Cards you find hard come first.
- **Several learners on one device.** Add a learner for each person. Each browser tab or window has its own learner, so up to four (or more) people can study at the same time on one laptop, and their progress stays separate.
- **Path, Stage drill and Word list** views. Progress is saved in your browser (`localStorage`).

## Run it

There's no build step and nothing to install. Open `index.html` in a browser.

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub named `korean-1a-word-deck`, and leave it empty.
2. Push this folder to it (see the commands below), or upload `index.html`, `README.md` and `LICENSE` in the browser using **Add file → Upload files**.
3. In the repository, go to **Settings → Pages → Build and deployment**, set **Source: Deploy from a branch**, and choose **Branch: `main` / root**. Then save.
4. After a minute or two, the site is live at `https://zh9muting.github.io/korean-1a-word-deck/`.

```bash
cd korean-1a-word-deck
git remote add origin https://github.com/zh9muting/korean-1a-word-deck.git
git branch -M main
git push -u origin main
```

## Getting the audio to work

The speaker uses your device's text-to-speech, so a Korean voice must be installed:

- **Windows:** Settings → Time & Language → Language & region → add **Korean** with Text-to-speech, then restart the browser.
- **Android / iPhone:** usually works already. If not, add Korean under text-to-speech or spoken content in Settings.

The speaker icon glows blue while it plays and turns red if it can't play.

## Editing the cards

All the cards are near the top of the `<script>` in `index.html`:

- `STAGES`: each line is `korean|meaning|memory hook`. Start a line with `*` to tag the word as **Your notes**.
- `SENT`: each line is `sentence with ___|answer|English|why|stage number|*`.

Saved progress is stored by card text, so editing a meaning keeps your progress, but changing the Korean resets that card.

## Credits and notes

- The word lists are personal study notes organised around the order of *Sejong Korean 1A* (National Institute of Korean Language / King Sejong Institute Foundation). This project is not affiliated with them, and it contains no textbook pages, images or audio.
- Fonts: Gowun Batang and Noto Sans KR via Google Fonts.
