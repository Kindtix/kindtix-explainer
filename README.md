# How Kindtix works

An animated page that shows how Kindtix finds the gaps in a robot's practice and suggests what to record next.

There is nothing to install or build, but the 3D arm needs the page to come from a web server: run `python -m http.server` here and open http://localhost:8000. Fonts load from Google Fonts and three.js from jsDelivr. Without them the page still works, with system fonts and no arm.

## Data

The grey dots and recording 31 are real joint readings from [lerobot/svla_so101_pickplace](https://huggingface.co/datasets/lerobot/svla_so101_pickplace) (Apache 2.0): 50 recordings of an SO-101 arm. The pick-ups were found by Kindtix Studio. The white dots that the page adds are examples, not recordings.

## The 3D arm

`so101.bin` holds the SO-101 model by [TheRobotStudio](https://github.com/TheRobotStudio/SO-ARM100) (Apache 2.0, see `so101-LICENSE.txt`, commit 141aea7), the one in Kindtix Studio's 3D arm panel. It was changed for this page: fewer triangles (points merged on a 1 mm grid) and stored as 16-bit numbers. In recording 31 the arm follows the six joint readings, read as degrees as Studio does. On the maps it moves to each dot as an illustration.

## Keep in step with Kindtix Studio

- The gap finder is the rule of `curation/coach.py` with its default settings, written again in JavaScript. The map has the shape of `export/coach_map.py`.
- The coach reads the base and shoulder joints only. It does not know the lengths of the arm, so its map is a sketch.
- Following the coach has not yet been shown to train a better robot.
- The simulation software is planned, not built.
