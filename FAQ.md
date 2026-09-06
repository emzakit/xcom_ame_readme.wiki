# ❓ Questions that keep coming in

Same handful of questions, on repeat. Here they all are in one place, so I stop retyping the same answer.

---

## 🎛️ How does this compare with Wwise for resource efficiency?

**Short version: they aren't doing the same job, and the answer flips depending
on whose money you're counting.**

**Wwise is audio middleware** — a professional sound engine that games are built
around, running *inside* the game itself and owning every noise it makes. It's
built for thousands of sounds a second: footsteps, gunfire tails, an alien
snarling from behind you, music that changes inside a single frame.

Anarchy Music Engine is a radio station that happens to be listening to your game.
It's a separate program that sits outside XCOM and plays records. Comparing the
two is a bit like comparing a mixing desk with a bloke in a van, which — fair.

### What the *game* pays: almost nothing

This is the one where our design wins, and it wins by a mile.

Our half inside XCOM is **thirteen small scripts** whose entire job is noticing
which screen you're on and saying so out loud. Here is the whole cost of a
screen change, copied straight out of the mod (`XiPod_UISL_Shell.uc`, if you
want to go and look):

```unrealscript
class'XiPod_Settings'.static.SetCurrentScreen("SHELL_MENU");
`log("XIPOD: STATE_SHELL_MENU");
```

Setting one value, and printing one line of text. That's it. **XCOM holds none
of our audio in memory, reserves nothing to play it with, runs no effects for
us, and never reads a file on our behalf.** We can't be competing for the game's
sound budget, because we never go near it.

A Wwise setup is the exact opposite, on purpose. Its sound files sit loaded and
waiting, it books out slots for however many noises might play at once, its
effects run on the game's audio thread every few milliseconds, and big files
stream off your disk through the game's own reading. Every bit of that is money
well spent when you're mixing a firefight — and every bit of it comes out of the
game's pocket.

### What the *machine* pays: Wwise would win comfortably

We should be straight about this rather than flattering ourselves.

We unpack music into raw, uncompressed sound before playing it, which is roughly
**10 MB per minute** sitting in memory. An hour-long station rip would be about
**657 MB** if we swallowed the lot in one go — which is exactly why we don't, and
why Radio Mode works five minutes at a time. On top of that we're a whole
separate program with a window, a decoder and an effects chain in it.

Wwise would use a fraction of that for the same result. It keeps its audio
compressed and unpacks it in small pieces as it goes, it budgets its memory
properly, and its effects are hand-tuned code rather than ours. If your question
is *how much of my RAM does this cost*, middleware wins and it isn't close.

The trade is deliberate. We spend the **desktop's** memory — which in 2026 is
plentiful and sitting idle while a turn-based game thinks about its next move —
so that we can spend none of the **game's**.

### Reaction time: Wwise wins, and we built around it

Wwise reacts inside a single frame. We react to a line turning up in a log file,
so our floor is a few hundred milliseconds rather than a few.

For a radio station that mostly doesn't matter — you're picking a record for the
next four minutes, not ducking a gunshot. Where it *does* bite is the thing we've
documented rather than buried: a cinematic starts, XCOM stops writing to its log
until the film's over, and the news of it arrives far too late to be any use.
That's a real limit of listening to a log and no amount of cleverness fixes it.
It's why the mod shouts *before* a cinematic starts instead of reacting when one
does.


