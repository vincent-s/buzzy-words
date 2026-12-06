# Buzzy Words

A phonics game built for a 6-year-old, with short lessons on a honeycomb path.

**Play it live: https://vincent-s.github.io/buzzy-words/**

Or open `index.html` directly in a browser. It's a single self-contained file.

![Buzzy Words home screen, showing the first unit and its honeycomb lesson path](screenshot.png)

## What it practises

1. **Letters and sounds**: first sounds, matching pictures to letters, small and capital letters (in phonics order, starting with s a t p i n)
2. **Tricky words**: *the, said, was, they, come…* by listening, filling a sentence gap and spelling from tiles
3. **Digraphs**: sh ch th ck ng qu ai ee oa oo ar or ur ow oi
4. **Trigraphs**: igh tch dge air ear ure, plus a mixed review

## Features

- 15 lessons of 8 questions each, unlocked in order
- Tap an answer to hear it and select it, then press **Check**
- "Hear again" buttons to replay any question or answer
- Digraph and trigraph options are spoken as their sounds, not letter names
- Picks an Australian female voice when the device has one, otherwise the most natural female voice (Microsoft Edge has the best free ones)
- Missed questions come back at the end of the lesson, with 1 to 3 stars per lesson
- Honey points, a daily streak and a confetti celebration
- Grown-up settings: unlock all lessons, choose the voice and speed, sound effects, reset progress
- Works on phones and tablets and respects reduced-motion settings

## Tech

Single self-contained `index.html` with no build step. Speech uses the browser's built-in voices, and progress is saved in that browser only.
