# Podcast picks for Lab 1: rhit-kennym1

Checked December 3, 2026. I got the episode counts and audio hours from each show's RSS feed, not from AI estimates.

## 1. The Official Podcast

- **Link:** [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-official-podcast/id1186089636) · [YouTube](https://www.youtube.com/@TheOfficialPodcast) · RSS: `https://feeds.megaphone.fm/HMG1981169825`
- **What it is:** A weekly comedy podcast hosted by Jackson Clarke, Andrew Wagenheim, Charlie White (MoistCr1TiKaL/penguinz0) and Kaya Orsan. They talk about whatever comes up and often have internet-creator guests, such as PewDiePie and h3h3Productions.
- **Why search it:** The archive goes back 10 years (December 2016 to now). Fans remember bits, stories and guest appearances but not which episode they were in. Questions like "Which episode had PewDiePie?", "What has Charlie said about AI?" or "When did they first bring up X?" are hard to answer without search. That makes it a good test for RAG. The conversation is loose and unscripted, so it's also a harder retrieval test than a scripted show.
- **Transcript source:** **Audio only.** The RSS feed has no `podcast:transcript` tags, and I found no published text transcripts. Full episodes are on the YouTube channel, so YouTube's auto-generated captions might be downloadable as `.vtt` with `yt-dlp`. That would save a lot of Whisper time, but I haven't confirmed it yet.
- **Episodes:** **514** in the RSS feed, about **711 hours** of audio. At about 17× realtime, Whisper would take about 42 hours for the whole archive. To keep it manageable we could transcribe a subset, such as the last 100 to 150 episodes, or check the YouTube captions first.

## 2. Service95 Book Club With Dua Lipa

- **Link:** [Apple Podcasts](https://podcasts.apple.com/us/podcast/service95-book-club-with-dua-lipa/id1818337291) · [YouTube](https://www.youtube.com/@Service95) · RSS: `https://feeds.megaphone.fm/service95bookclubwithdualipa`
- **What it is:** Dua Lipa's book club podcast (launched May/June 2025). Each month she interviews the author of that month's pick, for example Claire Keegan, Roxane Gay, Kae Tempest and Jez Butterworth. There are also "From the Archive" episodes from the earlier YouTube-only book club.
- **Why search it:** Every episode is a long, focused talk about one book and its themes, so it suits questions like "Which authors talked about grief?", "What did Claire Keegan say about misogyny?" or "Recommend a book from the club about family." It's a calm, structured contrast to The Official Podcast, which makes it useful for comparing how retrieval does on different kinds of speech.
- **Transcript source:** **Audio only** for our purposes. The RSS feed has no transcript tags. Pocket Casts shows a "View Transcript" option on some episodes, but that text is auto-generated inside the app, not a file we can download. Whisper is cheap here because the show is small.
- **Episodes:** **55** in the RSS feed (May 2025 to December 2026), about **30 hours** of audio, so about **2 hours** of Whisper time.

## Notes for the team

- Together these add **569 episodes**, but **neither one has caption files** we've confirmed. The team's third pick should publish caption files, such as `.vtt`, the way Tech Won't Save Us does.
- If YouTube auto-captions work for The Official Podcast, it becomes the cheap one and saves about 40 hours of Whisper.
