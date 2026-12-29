![Bangla Jingle Studio — a Bengali vocalist and ukulele player](assets/cover.jpg)

# Bangla Jingle Studio

Bangla Jingle Studio is a Codex skill for Bengali advertising jingles, male and female duets, ElevenLabs Music prompts and pop-art video storyboards.

Turn a Bengali script into a timed commercial with conversational Bangladeshi vocals, an acoustic hook and a sung chorus. The [Softway Travels example](references/softway.md) pairs a 60-second lyric sheet with shot directions for a vertical 4:5 ad.

## Hear the arrangement

[Listen to the voices](assets/Vocals.mp3) · [Listen to the instrumental](assets/Music.mp3)

These 14-second clips come from the same passage of the IFIC Bank reference ad. Listen for the switch from conversation to singing around seven seconds in. The two parts were separated digitally, so faint overlap remains.

## See how the shots change

![Screenshots of the IFIC reference showing alternating speakers, Bengali speech bubbles and shared chorus panels](assets/panels.jpg)

Read left to right, one frame every two seconds. The questions and replies alternate between close-ups. Both characters appear together when the chorus starts. For a travel ad, replace the savings illustrations with destination postcards and luggage.

## Install in Codex

Clone this repository into your personal skills directory if you do not already have it installed.

```sh
git clone https://github.com/alfahad8214-beep/bangla-jingle.git ~/.codex/skills/bangla-jingle
```

Start a new chat and try this prompt.

> Use $bangla-jingle to create a 60-second Bengali travel ad. Keep the supplied lyrics, alternate female questions with male answers, and bring both voices together for the chorus. Give me an ElevenLabs prompt and a shot-by-shot storyboard.

> $bangla-jingle ব্যবহার করে আমার বাংলা বিজ্ঞাপনের জন্য প্রশ্নোত্তর, দ্বৈত কণ্ঠে কোরাস আর দৃশ্যভিত্তিক স্টোরিবোর্ড তৈরি করো।

## What’s included

- [Skill instructions](SKILL.md) for vocal direction, arrangement and review
- [Music and visual references](assets/) for timing, comic panels and Bengali speech bubbles
- [Softway lyrics and storyboard](references/softway.md) with a whistle intro and travel scenes

Audio rendering requires a compatible music service and available credits. Reference excerpts are study material. Use original recordings and artwork for new campaigns. No rights to third-party media are granted here.
