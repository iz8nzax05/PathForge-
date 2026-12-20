# PathForge

Visual editor for building interactive, choice-based stories — drag nodes around a canvas, link
them with choices, and play through the result to test it. Comes with two apps: PathForge itself
(the story editor) and Nodepad, a smaller node-based note-taking tool built on the same canvas.

![PathForge Logo](screenshots/pathforge_logo.png)

Each node is a story beat, written as a plain `.txt` file:

```
N: 1
T: The Dark Forest
S: You stand at the edge of a dark forest. The path ahead splits in two.
A: Take the left path -> 2
B: Take the right path -> 3
C: Turn back -> 4
```

Up to 8 choices per node (A–H), each pointing at the node it leads to. You can drag single nodes
or whole subtrees at once, auto-layout a tree with a grid, random spread, or the custom Tree
Reaction algorithm (pulled out and open-sourced on its own as
[tree-reaction-algorithms](https://github.com/iz8nzax05/tree-reaction-algorithms)), generate test
trees up to 8192 nodes instantly, and bulk-edit nodes through a built-in file manager.

Each feature — dragging, zoom, pan, the right-click menu, and so on — is its own plugin file
routed through a small `PluginManager`, so they stay out of each other's way.

```bash
cd pathforge_1.1
python story_visualizer.py
```

Or just run `PathForge.exe` directly on Windows, no install needed. Nodepad lives in
`nodepad_1.1/nodepad.py`.

There's a hidden dev-tools panel behind a password (`dev1211`) — left in from development, no
harm now that the source is open.
