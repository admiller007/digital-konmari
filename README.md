# Digital KonMari ✨📱

A [Claude](https://claude.ai) skill that walks you through a **KonMari-style digital declutter**: apps, screen time, notifications, subscriptions, email, files and photos. One category at a time, together, asking the only question that matters:

> **Does it spark joy?** (Or at least: does it earn its place by being genuinely useful?)

![What Digital KonMari does: 7 categories, a 4-step loop for each, and safety rules](assets/digital-konmari.png)

## Why

Most of us never chose to spend hours a day on our phones. The apps, badges and newsletters just piled up. Marie Kondo's method works on a closet because it makes you decide what to *keep* instead of what to throw out. It turns out it works on a phone too.

## What it does

Claude becomes your tidying partner. It:

1. **Starts with your why.** A few questions about what an ideal day with your phone looks like, plus a screen-time target you'd be proud of.
2. **Takes a baseline** from Screen Time (daily average, top apps, pickups, notifications).
3. **Goes category by category, in KonMari order**, easy first and sentimental last:
   1. Apps and home screen
   2. Notifications
   3. Subscriptions and accounts
   4. Email
   5. Files and folders on your computer (Downloads first)
   6. Komono (tabs, bookmarks, contacts, calendars, notes, cloud storage)
   7. Photos and messages
4. For each one: **gather everything, hold each item, thank and let go, give what stays a home**, and log the results.
5. **Closes the loop** with a before/after comparison and a light weekly and monthly routine so the clutter doesn't creep back.

### Safe by design

- Claude **never deletes, moves, unsubscribes, cancels or changes a setting without your explicit yes** for that batch. It shows you the list first.
- It prefers **reversible** moves: archive over delete, offload over uninstall, a `Thank You (to review)` folder over the trash.
- It can't touch your phone. It gives you exact Settings paths and you tap.
- No guilt about screen time. The goal is intention, not punishment.

## Install

### Claude.ai (web, desktop or mobile)

1. Download this repo as a ZIP (**Code > Download ZIP**), or just download `SKILL.md`.
2. Put `SKILL.md` in a folder named `digital-konmari` and zip that folder.
3. In Claude, open **Skills** (under **Settings > Capabilities** or **Customize**, depending on your app version), make sure code execution is on, and upload the zip.

### Claude Code

```bash
mkdir -p ~/.claude/skills/digital-konmari
curl -o ~/.claude/skills/digital-konmari/SKILL.md \
  https://raw.githubusercontent.com/admiller007/digital-konmari/main/SKILL.md
```

## Use it

Just ask Claude something like:

- "Let's do a digital KonMari."
- "Help me declutter my phone, my screen time is out of control."
- "Start my digital tidy with notifications."

It works best in a few focused sittings over a week or two. Connecting a folder (for your Downloads) or your email lets Claude do more of the gathering for you, but it isn't required.

## Credits

The method comes from Marie Kondo's *The Life-Changing Magic of Tidying Up* and [konmari.com](https://konmari.com), including KonMari consultant Amanda Jefferson's "An Expert Guide to Digital Tidying". This is an independent, unofficial project and isn't affiliated with or endorsed by Marie Kondo or KonMari Media.

## License

MIT. Use it, remix it, share it. If it helps you, I'd love to hear what you let go of. 🙏
