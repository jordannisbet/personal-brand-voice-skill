# Linguistic Fingerprint

A Claude skill that extracts your exact psychological and conversational voice, then generates content that sounds indistinguishable from you, and not polished AI output.

---

## What it does

Most AI writing tools make you sound like a press release. Linguistic Fingerprint does the opposite.

It runs a structured 23-question interview across 5 rounds, building a deep profile of how you actually think and speak — your crutch words, your punctuation habits, your personal paradoxes, the metaphors you reach for without thinking. That profile gets locked in as your **Master Persona Profile**. From then on, every piece of content Claude generates is filtered through it.

The result: LinkedIn posts, emails, X threads, and bios that sound like *you wrote them*. Not like someone cleaned up your ideas.

---

## The 3 phases

**Phase 1 — The Deep-Dive Interview**
Five rounds of questions, asked one at a time. You answer raw and messy; that's the point. The questions extract everything from your industry rants and career mistakes to your childhood memories and irrational fears. Voice dictation works great here.

**Phase 2 — The Master Persona Profile**
Claude analyzes your responses and synthesizes a profile across three dimensions: Conversational Mechanics (sentence rhythm, punctuation fingerprint, crutch words), Psychological Blueprint (core values, decision-making logic, emotional drivers), and Friction Points (personal paradoxes, cultural references, tone style). It closes with a "Voice in One Sentence" (i.e., a single line that captures your gestalt).

**Phase 3 — Content Generation Engine**
Give Claude a messy brain dump and a target platform. It writes in your voice. Strict rules are enforced on every generation: no AI fluff openers, no polishing, no imposing structure that doesn't match your natural rhythm.

---

## Supported platforms

| Platform | What it enforces |
|---|---|
| LinkedIn Post | Hook-first, real ending (no engagement-bait questions) |
| X / Twitter Thread | Each tweet self-contained; thesis buried in setup |
| Cold Email | 5 sentences max, no "I hope this finds you well" |
| Newsletter | Conversational opening, not article-style |
| Bio | First person unless you'd genuinely tolerate third |
| DM / Slack | Matches your casual register, never formal |

---

## How to install

This skill is built for [Claude](https://claude.ai). You can also upload it to ChatGPT as a Custom GPT. To use it:

1. Download `SKILL.md` from this repository
2. In Claude, go to **Settings → Skills** (or your team's skill library)
3. Upload the file
4. Start a new conversation and Claude will recognize the skill automatically when you say things like *"write in my voice"*, *"capture my tone"*, or *"build my persona profile"*

Alternatively, you can paste the contents of `SKILL.md` directly into a Claude system prompt if you're building on the API.

---

## Example trigger phrases

- *"Write in my voice"*
- *"Make this sound like me"*
- *"Capture my tone"*
- *"Build my persona profile"*
- *"Ghost-write this for me"*
- *"Clone my writing style"*
- *"Run the linguistic fingerprint interview"*

---

## Tips for best results

**Answer Round 1 like no one's reading.** The Rant, The Teacher, and The Story questions are designed to catch you off guard. The messier your answers, the more accurate the profile.

**Voice dictation > typing.** If you're on mobile or have a mic, speak your answers aloud. Typed answers tend to be more self-edited; spoken answers capture the real rhythm.

**Don't clean up your brain dumps.** In Phase 3, the messier your input, the better the output. Bullet fragments, half-thoughts, and run-ons are all useful signal.

**The profile is frozen per conversation.** If your voice or goals evolve, start a fresh conversation and run the interview again.

---

## What's in this repo

```
SKILL.md    — The Claude skill file (install this)
README.md   — You're reading it
```

---

## License

MIT. Use it, fork it, adapt it for your own voice or your clients'.
