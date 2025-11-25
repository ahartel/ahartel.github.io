+++
title = "What I learned about game design from this train game"
date = 2025-11-24

[taxonomies]
tags = ["creativity", "creative process", "game design", "rust", "godot"]
+++

A few weeks ago I stumble upon the [2025 Game Off](https://itch.io/jam/game-off-2025) game jam and wanted to give it a try.
The theme of the jam was "waves" and I decided to go with a train theme.

My initial idea was very fuzzy, I think I wanted to make a train ~~tower~~ station defense game.
Trains come in waves and need to be steered into their desired stations.
I had vague ideas about how one would have to program a network of switches and signals to make trains arrive at their destinations.

I had previously played the game [Conduct This!](https://play.google.com/store/apps/details?id=co.northplay.ConductTHIS) on my phone and really enjoyed controlling the little trains on their way from station to station, gaining points for each successful person delivered.
The one thing I didn't like about the game, which was honestly the one thing that makes it exciting, was the time pressure.
I wanted to make a more relaxed experience, where the player can take their time to plan out the train routes.

But after some more thinking I realized that I had no idea how to make a game like that at all.
It was not clear to me what the central gameplay mechanic should be.
How would the player program the switches? How would the trains behave?
I had no idea how to implement any of this in a way that would be fun and engaging and without actual programming.

But I nonetheless started prototyping.
I asked Claude which game engine would be best suited for this kind of game and in which language it would best be able to support me and it suggested Godot.
The options I gave it were unity, godot and bevy.

I had never used Godot before, but I had heard good things about it.
So I followed [a tutorial](https://www.youtube.com/watch?v=LOhfqjmasi0) and got a basic understanding of how to use the engine.
I also went looking for some assets that I could use and stumbled upon a repository called [simple-godot-train](https://github.com/moonbench/simple-godot-train).
I was impressed by what it can already do and how easy it was to set up a basic train scene.