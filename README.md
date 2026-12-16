# SafeFrame

Check your Short before you post.

SafeFrame checks a vertical video (9:16, 1080 × 1920) and its subtitle file before you post it on YouTube Shorts, TikTok or Instagram Reels. It tells you if the platform buttons will cover your text, if the subtitle blocks are easy to read, and if the end card stays long enough. The result is **Pass** or **Needs fixes**, with each issue at the exact second.

Live app: https://safeframe-vert.vercel.app

## Why I made it

I make Shorts at work. Each Short went through many rounds of fixes: a subtitle under the TikTok buttons, a block with too many words, an end card that was gone too fast. I wrote down each fix. The result is my Short Standard: about 80 rules with numbers.

SafeFrame turns the rules that a computer can measure into an automatic check. People still check the rest (typos, facts, music licence), with a checklist.

## Scope

This is the first step of a bigger tool. I made it for the Product Lab AI course. I chose one task on purpose, the check before you post, so that I could do the full process from the course: idea, design and design system in Figma, code with Claude, GitHub, Vercel and tests. I also made a quick brand (mark, colours, welcome screen, landing page), so that all parts look like one product.

SafeFrame reads text from the subtitle file and from the headline that it draws. It does not read text that is already burned into the video. So you check your subtitles before you burn them in.

## What it checks

| Group | Rule |
| --- | --- |
| File | The video is 9:16 and 1080 px wide or more |
| File | No subtitle starts after the video ends |
| File | A block with a broken time (for example `00:00:xx,000`, or an end before its start) is an issue |
| Safe zones | Text stays inside the safe frame: 250 px from the top, 340 px from the bottom, 90 px from the sides |
| Safe zones | The headline does not cover the subtitles |
| Safe zones | All text is 24 px or larger |
| Subtitles | Each block has 3 to 8 words |
| Subtitles | Each block has 3 lines or fewer |
| Subtitles | Only one block is on screen at a time |
| Subtitles | Each block stays on screen 1 s or longer |
| End card | The end card with the call to action stays 1.5 s or longer (you mark where it starts) |

SafeFrame checks the subtitles in the style that you set in the app (font, size, position, width). The report shows this style. Use the same style in your editor.

The safe frame is stricter than each platform. Text inside it is clear on YouTube Shorts, TikTok and Reels. You can also show each platform's layout on the frame.

The length of the video is information only, not an issue.

## How to use it

1. Open the app and click **Start a check**, or **Try a sample Short**.
2. Add a vertical video (MP4, MOV or WebM) and its subtitles (.srt or .vtt).
3. Click **Run check**.
4. Click an issue. The video goes to that second and shows the problem on the frame.
5. Fix the issue and check again. With the sample, click **Load fixed version** to see a Pass.
6. Use the **Checklist** for the items that you check yourself. Click **Download report** to save the result as a text file.

## Privacy

There is no account and no server. Your video and subtitles stay in your browser. The app keeps your last check after a reload (IndexedDB and localStorage).

## How it is built

- One HTML file (`index.html`) with plain HTML, CSS and JavaScript. No build step, no libraries.
- Fonts are local woff2 files in `fonts/` (Geist, JetBrains Mono, Space Grotesk, all SIL Open Font License). The app works offline.
- Dark and light mode. The app follows the system setting and remembers your choice.
- Works on desktop and on a phone (the report and the frame; editing works best on a computer).
- The landing page is in `landing/`.

To run it on your computer, open `index.html` in a browser, or start a local server in this folder:

```bash
python3 -m http.server 8000
```

## Next steps

The next version starts from a finished, edited video:

1. Add a 30-second edited video. SafeFrame makes the subtitles from the speech. The blocks already follow the rules (3 to 8 words, inside the safe frame, one key word highlighted).
2. Edit the subtitle text and pick a subtitle style from the standard.
3. Check the format and the safe zones while you edit.
4. Export the subtitles for Premiere, or a finished video with the subtitles burned in.
5. Optional AI help with Claude: choose the key word, fix typos, rate the hook in the first seconds, write a title and description for each platform.

Editing the video and the sound stays in your video editor.

## Credits

Made by Hanna Dąbrowska, Product Lab AI course, December 2026. Code written with Claude Code.
