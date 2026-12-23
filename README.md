# How Kindtix works

An animated page that shows how Kindtix finds the gaps in a robot's practice and suggests what to record next.

Open `index.html` in a browser. There is nothing to install or build. It loads its fonts from Google Fonts and falls back to system fonts offline.

## Data

The grey dots and recording 31 are real joint readings from [lerobot/svla_so101_pickplace](https://huggingface.co/datasets/lerobot/svla_so101_pickplace) (Apache 2.0): 50 recordings of an SO-101 arm. The pick-ups were found by Kindtix Studio. The teal dots that the page adds are examples, not recordings.

## Keep in step with Kindtix Studio

- The gap finder is the rule of `curation/coach.py` with its default settings, written again in JavaScript. The map has the shape of `export/coach_map.py`.
- The coach reads the base and shoulder joints only. It does not know the lengths of the arm, so its map is a sketch.
- Following the coach has not yet been shown to train a better robot.
- The simulation software is planned, not built.
