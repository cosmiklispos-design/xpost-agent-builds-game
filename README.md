[![make.fun](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800) [![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/cosmiklispos-design/xpost-agent-builds-game/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800) [![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/cosmiklispos-design/xpost-agent-builds-game/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)

# The Agent Builds a Game from One Prompt

A 16-second video for the make.fun bounty
[post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800):
one prompt, one game — the prompt, the agent working, and the finished
game running, ending on make.fun's referral end card.

- **Format:** 1920x1080, 30fps, H.264, no voice, text on screen.
- **Structure:** prompt (0–2.5s) → agent working in a terminal (2.5–7s)
  → the finished Star Catcher game running, score ticking up to 12 and
  "YOU WIN" (7–12.5s) → "IT WORKS. Come build on make.fun" (12.5–13.5s)
  → official make.fun 16:9 referral end card (13.5–16s), with our
  referral code typed into the field.
- **Render:** `main.ts` (Node, standard library only) drives ffmpeg:
  drawtext/drawbox scenes for the prompt, terminal and gameplay, then
  the official transparent end card from the make.fun press manifest
  over the last 2.5 seconds (blur sigma 28, saturation 0.35, easing in
  over 0.8s), with the referral code typed in JetBrains Mono Bold 62px
  ink #191419. Run it with `node main.ts` — it verifies the output
  with ffprobe, and where ffmpeg is absent it verifies the committed
  `video.mp4` with pure-Node MP4 parsing instead.
- **Referral:** our code is `fhhchmnw` — https://make.fun/r/fhhchmnw
- **Post:** the video is posted as a native video from the public X
  account; the post URL goes into `POST.json` after posting. The play
  code for the post text is `makefun-mandolin-anemone-acorn` (it is not in
  the video itself).
