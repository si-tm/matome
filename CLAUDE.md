# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A browser-based falling-block puzzle game (Tetris-like), implemented as a single self-contained HTML file with no build system or dependencies.

## Running the Game

Open `game/index.html` directly in a browser — no server or build step required.

## Architecture

- **`game/index.html`** — The entire game: HTML structure, CSS styles, and JavaScript game logic in one file. Key sections:
  - `COLORS` / `SHAPES` constants define the 7 piece types
  - High score persistence via `localStorage` (`HS_KEY = 'fallingpuzzle_hs'`)
  - Screen state machine: title screen (`#title-screen`) ↔ game screen (`#game-screen`) controlled by `showTitle()` / `showGame()`
  - Game loop driven by `requestAnimationFrame` via `loop(ts)`
  - Drop speed formula: `Math.max(80, Math.floor(1000 * Math.pow(0.9, level - 1)))` ms — increases 10% per level

- **`claude-setting/instructions.md`** — Specification file. When the user references this file, treat its contents as the authoritative requirements for what to implement.

## Dev Environment

Runs in a devcontainer (Ubuntu base image). Claude Code CLI is installed automatically via `postCreateCommand`.
