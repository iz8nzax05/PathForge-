# PathForge

A visual editor for building interactive, choice-based stories. You drag nodes around a canvas,
link them together with choices, and can play through the result to test it. It comes with two
apps: PathForge itself, the story editor, and Nodepad, a smaller node-based note-taking tool
built on the same canvas.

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

You can give a node up to 8 choices (A through H), each pointing at the node it leads to, drag a
single node or a whole subtree at once, and auto-layout the tree with a grid, a random spread, or
the custom Tree Reaction algorithm, which was pulled out and open-sourced on its own as
[tree-reaction-algorithms](https://github.com/iz8nzax05/tree-reaction-algorithms). There's also a
tool for generating test trees up to 8192 nodes instantly, and a built-in file manager for
bulk-editing nodes.

Every feature, dragging, zoom, pan, the right-click menu, and so on, lives in its own plugin file
routed through a small PluginManager, so they stay out of each other's way.

```bash
cd pathforge_1.1
python story_visualizer.py
```

Or just run `PathForge.exe` directly on Windows, no install needed. Nodepad lives in
`nodepad_1.1/nodepad.py`.

There's a hidden dev-tools panel behind a password, `dev1211`. It was left over from development
and there's no real harm in it now that the source is open.
