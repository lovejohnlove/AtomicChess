# Hybrid Chessboard Concept — v0

**Status:** concept only; not a hardware specification or implemented feature.

![Concept sketch: a conventional chessboard beside a phone app](hybrid-board-concept-v0.png)

## The simple version comes first

A person should be able to use an ordinary chessboard and pieces, with the phone app acting as the shared game record and virtual opponent. Players can enter or confirm moves manually. No special board, sensors, motor, account upgrade, or purchase should be required to play.

## Optional ways to connect boards

Use one shared game state so players can choose their setup:

- **Phone to phone:** both people use virtual boards.
- **Physical to phone:** one person moves real pieces and enters moves; the other plays in the app.
- **Physical to physical:** both sides use their own ordinary boards and exchange moves through the app.
- **Connected board:** an optional board can detect a move and relay it to the game. Detection is an enhancement, not the baseline.

Automatic piece-moving hardware is not part of this first concept. It could be considered later, after the simpler modes prove useful.

The illustration is a mood/concept image: the phone suggests a virtual counterpart, but the piece positions are not intended as a precisely matched game state.

## Chess engine

Do not create a new chess engine. Keep the app's game/rules layer separate from a pluggable engine interface and reuse an existing engine. The upstream README says the AtomicChess project used Stockfish 11 for standalone play; verify the current integration, version, and engine license before product work.

## Early design questions

Before implementation, decide how move entry is corrected when a player makes a mistake; how captures, castling, promotion, clocks, and takebacks are represented; and what happens offline or when two boards disagree. The first prototype can test manual move confirmation before any hardware is designed.

## Provenance and license notes

This work is in a public fork of [RBEGamer/AtomicChess](https://github.com/RBEGamer/AtomicChess), whose root `LICENCE.md` contains GNU AGPL version 3. The upstream README separately cites the included thesis PDF under GPL-2.0; that citation should not be treated as a blanket license for every image, dependency, or other repository asset. The original files and notices are left intact, and this concept note and illustration are new work.

The AGPL permits modification and redistribution, including commercial use, subject to its terms. In particular, distribution and making a modified network service available can carry source-code and notice obligations. This branch is not a legal opinion; review the precise license and each component's terms before release or commercial deployment. The app should remain usable with a plain board even if optional hardware is later sold.
