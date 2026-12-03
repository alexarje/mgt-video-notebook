# Video as data: the Musical Gestures Toolbox

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alexarje/mgt-video-notebook/blob/main/mgt-video.ipynb)

A twenty-minute tour of the [Musical Gestures Toolbox for Python](https://github.com/fourMs/MGT-python) on its own example videos, a dancer and a pianist: spatial, temporal and spatiotemporal views of motion from the pixels, full-body tracking without markers and the analyses it allows, faces blurred for privacy, sound beside motion, and a cell for your own video. Made for the PhD course Human Measurements at the University of Oslo, 3 December 2026.

A companion notebook on wearable physiology, the Equivital vest, is at <https://github.com/alexarje/equivital-notebook>.

## Run it

- In the browser: press the Colab button above and run the cells from the top. The first cell installs the toolbox; restart the session once after it.
- On your own laptop, with Python 3.10 or newer and FFmpeg installed:

      git clone https://github.com/alexarje/mgt-video-notebook.git
      cd mgt-video-notebook
      python3 -m venv .venv
      .venv/bin/pip install -r requirements.txt        (Windows: .venv\Scripts\pip ...)
      .venv/bin/jupyter lab mgt-video.ipynb

## Files

- `mgt-video.ipynb`: the notebook. It is written by `tools/make_notebook.py`, which is the source to edit; regenerate the notebook after a change.
- `tools/make_notebook.py`: the script that writes the notebook.

## Licence

Code and text: MIT (`LICENSE`). The example videos come with the toolbox and are under its licence.
