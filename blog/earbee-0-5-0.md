---
title: "EarBee 0.5.0: undo, your own shortcuts and safer projects"
description: "What's new in EarBee 0.5.0: undo and redo, your own keyboard shortcuts, the controls in a bar for a wider waveform, and projects that are safer to save."
keyword: "EarBee 0.5.0"
date: 2027-01-02
---

EarBee 0.5.0 is out. [EarBee](/) is a free, open-source player for learning songs by ear, and most of what's new in this version is there because somebody wrote to me and asked for it. Below: what's new, what's fixed, and how to get it.

Thank you for that, and for downloading it at all. I never expected EarBee to be more than a personal tool, but it's been downloaded hundreds of times.

## Undo and redo

Delete a mark by accident, or drag a region to the wrong place, and you can now take it back. It works for marks and regions, which are the part of a project you make by hand, and so the part that hurts to lose.

## Your own keyboard shortcuts

When you transcribe, your hands should be on your instrument or on the keys, not on the mouse. But a shortcut is only useful if you can find the key. EarBee used to show the keys of a US keyboard to everyone, so on a Finnish one, for example, the list named keys that weren't there.

Now every key is shown the way your keyboard prints it. And if you don't like a shortcut, change it, in Settings › Shortcuts.

## More room for the waveform

The controls can now sit in a bar at the top or the bottom of the window, instead of at the side. The waveform then gets the whole width, so you see more of the song at once.

<figure class="shot">
  <picture>
    <source srcset="/img/blog/earbee-0-5-0-panel-bar-light.webp" media="(prefers-color-scheme: light)" />
    <img
      src="/img/blog/earbee-0-5-0-panel-bar-dark.webp"
      width="1280"
      height="800"
      alt="The EarBee window with its controls in a bar near the bottom: a concert video at the top, the song's waveform under it across the whole width of the window, and below it the speed, pitch and volume controls side by side."
    />
  </picture>
  <figcaption>The controls in a bar at the bottom: the waveform gets the whole width.</figcaption>
</figure>

## Small things around the loop

- The loop has an ✕ that removes it.
- A click on the loop's time takes you to its start.
- If you'd like Play to always begin at the start of the loop, there's a setting for it.

## Projects are safer

To me this is the most important part of the release, even if it's the least visible. Saving no longer loses the stems or the song inside a project, in cases where it could before. If a project has changed since you opened it, in another window for example, EarBee asks before replacing it. And if you've moved the song somewhere else, you can still save.

There are security fixes too, from a user who went through the code and wrote to me about what they found. That's one of the good things about open source: somebody can look.

## And the rest

- Your recent files have a panel of their own on the welcome screen.
- On a Mac, the menu bar has File, Edit and the rest, as it should.
- Songs with long titles in Japanese, Chinese, Hindi or Cyrillic download properly.
- If an update fails, you still have the EarBee you had.

The full list is in [the release notes](https://github.com/wiktor-rocks/earbee/releases/tag/v0.5.0).

## How to get it

If you already have EarBee on Windows or Linux, it updates itself. On a Mac, it tells you there's a new version, and you download it.

If you don't have it yet: there's [no trial, no paid version and no account](/#free). It runs on Windows, macOS and Linux: [download it here](/#download). If you're new to learning songs by ear, start with [how to loop a part of a song](/blog/loop-a-part-of-a-song/) or [easy songs to transcribe](/blog/easy-songs-to-transcribe/).

And if something's missing or broken, write to me at contact@earbee.org, or report the bug [on GitHub](https://github.com/wiktor-rocks/earbee/issues). As you can see, it works.
