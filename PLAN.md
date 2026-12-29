# Content control worlds

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Stop forbidden or copyrighted content in interactive generated worlds, or pay owners when it is used.

## Has anyone done it?
Taken. Yes for the basic job, and not only inside big hosts: NVIDIA's Cosmos Guardrail checks both prompts and generated frames and comes as a free installable package, ordinary live-stream moderation services sell frame checks, and Roblox already scans user-made games for owned characters and collects the owner's share.

## What is still missing
A working method that foresees where a playable session is heading and steers it away before a bad frame appears, an agent that explores generated worlds to collect evidence of protected characters, and pay-per-use licensing inside a generated world. I found no published test of harmful content that emerges through user actions in playable world models, and no confirmed deal between a world-model maker and an outside moderation vendor. No rights holder asking for the explorer or per-use payment was found. Not rechecked: Moonbounce, the 3D-world auditing paper, and the news claim that Google can end a running Genie stream.

## The simplest thing people would do instead
Rewrite or block prompts and starting images, then run an ordinary image classifier on output frames and blur or cut the session; use CopySight or Moonbounce for the checks.

## How it could be tested
Needs a rented GPU. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
