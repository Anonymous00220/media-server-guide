# Part 10: Subtitles and the "no transcoding" problem

**In plain words:** our media server is a tiny, cheap computer. It plays video well, but it's too weak to *convert* video on the fly. This part explains what that means, why it affects which movies you keep, and how we handled foreign-language subtitles without making the server work harder.

This part is optional reading, but if a movie ever stutters, won't play, or shows no subtitles, the answer is probably here. It comes after [Part 3](03-storage-and-media.md) (Jellyfin) and pairs with [Part 9](09-download-automation.md) (the subtitle script).

## What "transcoding" means

Every TV, phone or Roku can only play certain kinds of video. When you press play, Jellyfin has two choices:

- **Direct play.** The player understands the file, so the server just sends it along. This is cheap. A tiny computer can do it for several people at once.
- **Transcoding.** The player can't handle the file, so the server converts it into something it can, live, while you watch. This is heavy work. On a small board it can stutter, hog all the memory, or freeze the whole machine.

Our boards have no good way to transcode. (A real fix exists: a used mini PC with a recent Intel chip can do it in hardware. We plan to add one later, and Part 3 mentions it.) Until then, the rule for the whole library is simple: **everything must direct play.**

## What forces a transcode

These are the usual culprits, in the order we ran into them:

1. **The video format.** Older Roku sticks only do 1080p and can't play H.265 (also called x265 or HEVC) at all. A file in that format makes the server transcode. Newer 4K players handle it fine, which is one reason we bought one for the main TV.
2. **HDR and Dolby Vision.** Some releases of the same movie are made for HDR screens. On a TV or stick that isn't ready for it, the colors look washed out or the file won't play at all. One of our test movies did exactly this. We grabbed a different release of the same movie and it played perfectly.
3. **Image-based subtitles.** This is the sneaky one. Some subtitles are stored as small pictures (a format called PGS), not text. Jellyfin can't hand a picture to most players, so it *burns* it into the video, and that means transcoding. Plain-text subtitles (a `.srt` file, for instance) don't have this problem, because the player draws the words itself.
4. **A player that can't show a subtitle format.** Same result: the server steps in and converts.

## How to check what's happening

While something is playing in Jellyfin, open the player's menu (the gear icon), then **Playback Info**. It says **Direct Play** or **Transcoding**, and for transcoding it tells you why. If it says Direct Play, you're fine.

Do this on every kind of device you own, once, with a movie that has subtitles on. It takes two minutes and saves hours of guessing later.

## The rules we ended up with

We wrote these down so our scripts and Claude would follow them every time:

1. **Keep the copy that direct plays.** If you have two copies of a movie, keep the one that plays on your devices without transcoding and is at least 1080p. A better-looking file that stutters is worse than a plain one that works.
2. **Delete or hide the copy that can't direct play.** If it's still seeding, keep seeding it until you've met the tracker's minimum ([Part 9](09-download-automation.md)), hide it from Jellyfin, and only then trash it. Never delete something that's still seeding.
3. **Subtitles must be plain text,** or already burned into the video by whoever made the release. Never image subtitles on a server that can't transcode.
4. **Turn transcoding off for guest accounts.** Jellyfin lets you do this per user: **Dashboard > Users**, click the user, stay on the **Profile** tab, and in the **Media playback** section untick "Allow video playback that requires transcoding" and "Allow audio playback that requires transcoding". Leave "Allow video playback that requires conversion without re-encoding" ticked: that one only repackages the file and costs almost nothing. A friend watching remotely can't accidentally overload the server, and if something doesn't direct play, it simply won't start rather than freezing everything.

## Foreign-language scenes: what we cared about

We didn't need English subtitles on English dialogue. The goal was narrower: when characters speak another language (invented languages in fantasy shows, for example, or a few lines of Spanish in an action movie), the English translation should show up.

Movies and shows come in three flavors for this:

- **Burned in.** The translation is part of the picture. It always works on every device and never causes a transcode. Releases that say "forced subs" or "hardcoded" often have this. It's our first choice for foreign-language scenes. The only downside is that you can't switch it off.
- **A separate plain-text file** next to the video. It works everywhere and you can switch it on and off. This is our second choice, and it's what the subtitle script fetches.
- **Image-based subtitles inside the file.** Avoid these on a small server, for the reason above.

If a show's newest episode doesn't have a good release yet, we simply waited a day for one to appear. We never accepted a bad one just to have something.

## The subtitle script

Part 9 lists the subtitle script in its table. Here's how it behaves, in plain words:

- It runs twice a day and looks for movies with foreign-language scenes and no English subtitle file.
- It asks a subtitle website for a match for that exact file. We used the free tier of a well-known subtitle site, which allows only a few downloads a day, so the script does at most five per run and stops when the site says no. If you pay for a bigger plan, you can raise that limit.
- It checks that the subtitle lines up with the speech before keeping it. A subtitle that's two seconds off is worse than none.
- It never overwrites a subtitle file you already have.
- Sign-ins and captcha checks on the subtitle site are yours to do by hand. Don't let a script (or an AI) try to get around them.

There's an AI prompt for building this script in [Part 9](09-download-automation.md#-ai-prompt-subtitle-fetch).

## Making the subtitles look good

On our Roku, the subtitles first appeared with an ugly black bar behind every line. We fixed it in the Roku's own settings (caption style), choosing bold text without the background box. Many TVs and sticks have a similar option, so look there before blaming Jellyfin.

## Mistakes we made here

- **We assumed a bigger file was a better file.** The biggest, best-looking release was the one that didn't play on our older Rokus.
- **We found out about the HDR problem by hitting it.** Check Playback Info on one example of each kind of file early, before you build a library full of them.
- **We nearly kept image subtitles.** They look fine on a PC and then quietly force a transcode on a Roku.

## Checklist

- [ ] You know which of your devices can't play H.265 or HDR
- [ ] You've checked Playback Info once on each device
- [ ] Guest accounts have transcoding turned off
- [ ] Subtitles are plain text or burned in, never pictures
- [ ] Your subtitle script (if you use one) has a daily limit and never overwrites
