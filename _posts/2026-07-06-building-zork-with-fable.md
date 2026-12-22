---
layout: post
title: "Rebuilding Zork's world with Claude: A Fable Tale"
---

In 1980, this was your view of the white house in Zork I.

<pre class="zork-terminal"><strong>West of House</strong>
You are standing in an open field west of a white house, with a boarded front door.
There is a small mailbox here.

&gt;</pre>

Zork is a text adventure. You type `open mailbox`, the game tells you there's a leaflet inside, you read it and eventually you try to figure out how to get into the house.

I'm a fan of retro games and I thought it would be fun to see what Zork would look like as one of those graphical adventure games we used to play on the PC in the early 90s.

I spent most of a Sunday trying to get Opus 4.8 to draw the rooms in Zork. This is as far as I got with the [white house](https://github.com/posabsolute/zork-ui/blob/53c6005eb129f92eeefc5dbcd9c32704e07c86fb/src/ui/roomScenes.ts#L302-L322).

![Opus 4.8, June 28](/assets/images/zork/house-opus.png)

Three days later I opened the same project in Claude Code and asked Anthropic's Fable 5 model to redo the graphics. This is the [first version I committed](https://github.com/posabsolute/zork-ui/blob/7938ff21e9d4821bc6fcb4b61c0fafa0a2a3f5d1/src/ui/roomScenes.ts#L620-L628).

![Fable 5, July 1](/assets/images/zork/house-fable.png)

I find the difference quite extraordinary. Both models wrote TypeScript functions that draw on an HTML canvas. The two screenshots above were rendered at 768 × 345 with the same animation time.

Opus had already done a pretty good job of getting the original Zork I running in the browser with [ifvms](https://github.com/curiousdannii/ifvms.js), a JavaScript implementation of Infocom's Z-machine. The interface reads the interpreter's memory and the text Zork prints after each command to keep the graphics and the map in sync with the game.

I could get Opus to change the lighting, move the mailbox or fix a reflection. I had very little interest in having that discussion for each of the 110 rooms in Zork.

You can [play Zork in your browser](https://zork.arobase.co). The [source code](https://github.com/posabsolute/zork-ui) and the [pixel art skill we wrote with Fable](https://github.com/posabsolute/zork-ui/blob/8660ad714a02bc9049cbe92727321238f41af9b2/.claude/skills/retro-pixel-scene/SKILL.md) are on GitHub.

### The Opus day

My original idea was to generate the rooms in Three.js using the exits and objects defined in [Zork's source code](https://github.com/historicalsource/zork1). By noon on June 28, Opus had a wireframe version of Zork running in the browser. That afternoon we rebuilt the white house in solid 3D, right down to the slightly open kitchen window at the back. By supper time we'd given up on 3D for the house and somehow I had a [cyberpunk version of Zork](https://github.com/posabsolute/zork-ui/commit/0f7432ecf55c79c49a798a7570e2c1b4ea664efb), complete with a neon mailbox.

Every one of those passes was competent. The hidden-surface removal worked. The neon glow was a perfectly good neon glow. And every one of them looked like a kid's drawing. That is the phrase I used at the time, and I stand by it.

I didn't keep screenshots of the neon era. The commit log is the only witness. This turned out to be a mistake for writing this post, and it tells you something about how confident I was that any of it would survive.

Well, after a full day of it I had learned enough. I stopped iterating on the art direction. I had better things to do with my time.

To be fair to Opus: everything structural it built that day is still in the shipping product. The Z-machine integration, the room resolution, the command interception. That work was solid and none of it was thrown away. What it could not do was know what a 90s game screen looked like, or why. It executed every instruction and had no opinion of its own. Every increment of visual quality came out of my pocket: I squinted, I explained, it redrew. I was the taste and I was the QA, and that does not scale past about ten rooms.

### The Fable pass

A few days later I pointed Fable at the same repo and told it to redo everything.

The first thing it did was not draw. It wrote down the craft: a rules file naming Daggerfall and SCUMM as the reference era and Mark Ferrari's dithered landscapes as the standard. A 256-pixel offscreen buffer upscaled hard with smoothing off, ordered Bayer dithering, hue-shifted color ramps, selective outlining. Plus an anti-pattern list that read like a post-mortem of the Opus day: no glowing vector outlines, no flat silhouettes, no soft blur pretending to be glow.

Then it redid all 110 rooms, one at a time, and screenshot-verified every single one before calling it done, including both states of every interactive element, because the world in this thing reacts. Open the mailbox and the little door swings up. Kill the troll and the hall clears. Press the wrong button in the maintenance room and a pipe bursts, the water rising in the art turn by turn, exactly as fast as the game says it is:

![](https://github.com/posabsolute/zork-ui/raw/main/docs/screenshots/maintenance-flood.png)

The renderer reads the Z-machine's object tree directly, decoding object names out of raw memory, so the brown sack sits painted on the kitchen table until the moment you take it, or the moment the thief takes it from you.

![](https://github.com/posabsolute/zork-ui/raw/main/docs/screenshots/entrance-to-hades.png)

![](https://github.com/posabsolute/zork-ui/raw/main/docs/screenshots/cyclops-room.png)

When I asked, offhand, whether anything was worth refactoring, it split a 4,000-line scene file into region modules, then proved nothing changed by pixel-hashing all 110 scenes before and after, in two state configurations, byte-identical. When it rewrote 45 regex triggers into a declarative table, it ran the old code and the new table against a 57-case corpus of real game output and showed zero divergence before deleting anything. When production started returning 502s, it did not restart and pray; it root-caused the failure to an IPv4-only socket bind meeting Railway's IPv6 fabric after a sleep/wake cycle, fixed the bind, then deliberately let the app fall asleep and hit it again to prove the wake worked.

### Why Fable is better

Not speed. Not fewer syntax errors; neither model really makes those anymore. Three things, in order of importance:

**Taste.** Fable knew what good looked like before drawing, and could name where the standard came from. Knowing Mark Ferrari is not trivia. It is the difference between "make it retro" producing neon glow and "make it retro" producing ordered dither. You cannot review your way out of a model that does not know what it is aiming at.

**A verification reflex.** Verification is damn important. If the model proves its own work (a screenshot, a hash comparison, an equivalence corpus, a probe against production), you read evidence instead of hunting bugs, and you can hand over larger pieces. With Opus, checking was my job. With Fable, my job was reading the proof. This is the right way of doing things, like reviewing a diff that arrives with its tests already written and run.

**Coherence over a long project.** A week of "the mailbox blends into the terrain", "your map is a nightmare to understand", "the railing looks bad, rethink this completely". Each note landed exactly once. It kept the whole system in its head: the art rules, the game data, the deploy quirks, the voice I wanted for the hint system.

To be clear about the limits: I was still the art director. I caught the mailbox, the map, the clues that gave too much away. It needed direction. But there is a world of difference between direction and supervision, and between these two models is where that line moved.

The wider point is not really about Opus. Think about what most people are actually running: the free tier of some chatbot, a fast cheap model in an autocomplete box, whatever their company licensed two years ago. When they say "AI can't do real work," that is the experience they are describing, and against that experience they are right. But the ladder above them is longer than they think. Opus sits well above the models most people have touched, it built the bones of this project in a single day, and it is _still_ not where things are. Everyone is debating a capability level that is two or three rungs below the current top of the ladder, and the rungs are not evenly spaced.

### Reception

Posting a Zork project on [r/zork](https://www.reddit.com/r/zork/comments/1ulh4j8/imagining_zork_with_a_small_ui/) made me a bit nervous. These people have been playing the original for forty years, and they notice everything. Instead, they got to work. Within hours someone had broken the game on mobile, someone else pointed out that listing a room's items spoils the joy of realizing you forgot to pick something up, and both fixes shipped the same day. Between [r/ClaudeCode](https://www.reddit.com/r/ClaudeCode/comments/1umi07s/zork_ui_entirely_built_with_fable_5_with_110/), r/zork, and [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/comments/1up7jdr/the_original_zork_from_1980_gets_a_claude_pass/), more than 1,000 people have played so far.

Zork was written by four people at MIT on a PDP-10, inventing a genre with one MHz to work with. They shipped no graphics because graphics were impossible, and it didn't matter: the renderer was the player's imagination, and it ran fine on 1980 hardware. Forty-six years later I pointed one of the most capable machines ever built at their world, and the most respectful thing it could do turned out to be the same thing the original did: trust the text. Every scene it drew defers to their words; every sound fades under their sentences. The game still carries the whole experience. The shell just lights the lantern.

_It is pitch black. You are likely to be eaten by a grue._
