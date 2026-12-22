---
layout: post
title: "Rebuilding Zork's world with Claude: A Fable Tale"
---

In 1980, this was your view of the white house in Zork I.

> West of House<br>
> You are standing in an open field west of a white house, with a boarded front door.<br>
> There is a small mailbox here.

Zork is a text adventure. You type `open mailbox`, the game tells you there's a leaflet inside, you read it and eventually you try to figure out how to get into the house.

I'm a fan of retro games and I thought it would be fun to see what Zork would look like as one of those graphical adventure games we used to play on the PC in the early 90s.

I spent most of a Sunday trying to get Opus 4.8 to draw the rooms in Zork. This is as far as I got with the [white house](https://github.com/posabsolute/zork-ui/blob/53c6005eb129f92eeefc5dbcd9c32704e07c86fb/src/ui/roomScenes.ts#L302-L322).

![Opus 4.8, June 28](/assets/images/zork/house-opus.png)

Three days later I opened the same project in Claude Code and asked Anthropic's Fable 5 model to redo the graphics. This is the [first version I committed](https://github.com/posabsolute/zork-ui/blob/7938ff21e9d4821bc6fcb4b61c0fafa0a2a3f5d1/src/ui/roomScenes.ts#L620-L628).

![Fable 5, July 1](/assets/images/zork/house-fable.png)

I find the difference quite extraordinary. Both models wrote TypeScript functions that draw on an HTML canvas. The two screenshots above were rendered at 768 × 345 with the same animation time.

You can [play Zork in your browser](https://zork.arobase.co). The [source code is on GitHub](https://github.com/posabsolute/zork-ui).

### A Sunday with Opus

To be fair to Opus, by noon on Sunday it had the original Zork I running in the browser using [ifvms](https://github.com/curiousdannii/ifvms.js), a JavaScript implementation of Infocom's Z-machine. I'm still using the code Opus wrote to read the current room from the Z-machine's memory. Between that and the text Zork prints after each command, I can keep the graphics and the map in sync with the game without modifying the original story file.

My [original plan](https://github.com/posabsolute/zork-ui/blob/159e6cf97863f8abeccf460760fd7e556fc5bb5d/PLAN.md?plain=1#L32-L33) was to extract the room descriptions, objects and exits from [Infocom's source code](https://github.com/historicalsource/zork1) and procedurally generate the rooms in Three.js. I could then spend some time on a few of the more interesting ones and avoid drawing 110 rooms individually.

This worked quite well if you didn't particularly care what the rooms looked like.

We went from wireframes to solid 3D, eventually dropped Three.js for the house and at one point Sunday evening I had a [cyberpunk version of Zork](https://github.com/posabsolute/zork-ui/commit/0f7432ecf55c79c49a798a7570e2c1b4ea664efb).

![The cyberpunk version of West of House](/assets/images/zork/house-neon.png)

I could get Opus to fix the reflection, remove it altogether, add mist, change the lighting, etc. At the end of the day I was still looking at what I can best describe as a kid's drawing. I had very little interest in having that discussion 110 times.

### The pixel art skill

Both models helped me write a Claude Code skill for drawing the scenes. It's a Markdown file with instructions Claude can refer to every time I ask it to draw a new room or improve an existing one.

In the [skill we wrote with Opus](https://github.com/posabsolute/zork-ui/blob/53c6005eb129f92eeefc5dbcd9c32704e07c86fb/.claude/skills/retro-2d-scene/SKILL.md#L12-L26), one of the things Opus considered non-negotiable was to draw each neon stroke twice, a wide blurred stroke for the halo and a thin bright one for the centre.

One of the first instructions in [Fable's version](https://github.com/posabsolute/zork-ui/blob/7938ff21e9d4821bc6fcb4b61c0fafa0a2a3f5d1/.claude/skills/retro-pixel-scene/SKILL.md#L18-L39) is to stop doing that.

I had been nudging Claude in the direction of Daggerfall. Fable put together a fairly extensive guide to drawing pixel art, referencing the old LucasArts adventure games and Mark Ferrari's landscapes. The guide gets into how to compose a scene, how to pick a palette, where to spend your rather limited number of pixels and how to animate them.

Compare the moon in the first two screenshots.

[Opus draws a radial gradient](https://github.com/posabsolute/zork-ui/blob/53c6005eb129f92eeefc5dbcd9c32704e07c86fb/src/ui/roomScenes.ts#L131-L142) at the resolution of the canvas. Fable draws the entire scene into a 256 × 115 offscreen canvas and scales it up to 768 × 345 with image smoothing turned off.

For the glow around the moon, Fable [reduces the brightness of the sky to eight levels](https://github.com/posabsolute/zork-ui/blob/7938ff21e9d4821bc6fcb4b61c0fafa0a2a3f5d1/src/ui/roomScenes.ts#L349-L369). A repeating 4×4 Bayer matrix determines which pixels get rounded up to the next level. The further away you get from the moon, the fewer bright pixels you see.

Have another look at the lit window in Opus's version. If I'm playing Zork and there's a light on in an otherwise boarded up house, I'm going to spend some time trying to figure out who's in there.

[The skill makes a distinction](https://github.com/posabsolute/zork-ui/blob/7938ff21e9d4821bc6fcb4b61c0fafa0a2a3f5d1/.claude/skills/retro-pixel-scene/SKILL.md#L136-L170) between adding a bit of rain for atmosphere and inventing something the player is going to interpret as a clue. It also asks Claude to check which parts of a scene can change before redrawing it and to take screenshots of both states afterwards. The trap door in the living room floor, for example, is [the same door](https://github.com/posabsolute/zork-ui/blob/8660ad714a02bc9049cbe92727321238f41af9b2/src/scenes/state.ts#L62) you see in the cellar ceiling.

Fable redid all 110 rooms. I still complained about the map, a railing in the cellar and the fact that I could barely see the mailbox in the grass. With Opus I was having that discussion about pretty much everything it drew.

Here's where we ended up, complete with a considerably more visible mailbox.

![Zork I running in the browser](/assets/images/zork/hero-west-of-house.png)

### The skill is on GitHub

I posted the [pixel art skill](https://github.com/posabsolute/zork-ui/blob/8660ad714a02bc9049cbe92727321238f41af9b2/.claude/skills/retro-pixel-scene/SKILL.md) along with the game. If you're working on a game of your own, the sections on composition, colour, texture and animation should be fairly easy to reuse. The room flags and the drawing functions are specific to Zork.

[Someone on Reddit](https://www.reddit.com/r/ClaudeAI/comments/1up7jdr/comment/ow02bj8/) already tried the skill on another project and told me “it instantly made my visuals better.”

Fable had the benefit of a day's worth of failed experiments with Opus. I don't know how well Opus would have done had I given it the pixel art skill we wrote with Fable.

I spent most of my Sunday trying to explain to Opus how to draw a game from the early 90s. Three days later Fable had written a considerably better explanation than I had managed to give Opus. And other people are using it.
