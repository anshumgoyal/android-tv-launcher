# Android TV launcher: my personal build

A home screen for my living-room TV that puts everything I was watching in one row.

**Credit first:** this is my customized version of [CleanYourTV](https://github.com/Gathin23/cleanyourtv) by Gathin and its contributors, released under the MIT License. The base launcher is their work. The list below is what I added.

## The problem

Each streaming app keeps its own "continue watching" list. To resume a show you first have to remember which app it was in.

## What I added

| Feature | What it does |
|---|---|
| Up Next row | Reads Android TV's Watch Next data and shows one row across apps, newest first, with progress. OK resumes the title in its own app |
| Home cards | A carousel with weather, news, Panchang, markets, fuel and gold prices, this day in history, a quote and a Mandarin word of the day |
| Control Center | A glass panel for quick controls and the sleep timer. It opens over whatever is playing |
| Backdrops | Artwork from Up Next titles and TMDB's trending list |
| Panchang | Today's tithi and Hindu month, calculated on the TV with no network |

## How the Up Next row works

```mermaid
flowchart LR
  A[Streaming apps] -->|publish progress| B[Android TV Watch Next]
  B --> C[Launcher reads and sorts by newest]
  C --> D[One row with posters and progress]
  D -->|press OK| E[Show resumes in its own app]
```

## Things worth knowing

- Text is sized for reading from about three metres, following tvOS text styles.
- Android only shows other apps' Watch Next rows to an app holding `READ_TV_LISTINGS`, which I grant over ADB. Without it the row is empty.
- Cards refresh only while Home is on screen, and keep the last good result when the network fails.

## How it was built

Java for Android TV, with AI coding assistants.

## Status

Runs as a personal build for a Hisense TV. My build's code is private. To try the base launcher, go to [CleanYourTV](https://github.com/Gathin23/cleanyourtv).

By [Anshum Goyal](https://www.linkedin.com/in/anshumgoyal/), Product Manager, AI.
