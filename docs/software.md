[← VISTA-AI home](https://github.com/upstate-vista-ai)

# Software

Open-source tools developed by Upstate research groups and made available for others to use.

## PHASOR

**Population HMM Analysis of Stimulus-locked Output in the Retina**

[github.com/Phasor-population-hmm/PHASOR](https://github.com/Phasor-population-hmm/PHASOR) · MIT License

PHASOR is a web application for analyzing multielectrode array recordings of retinal ganglion cell activity. It runs locally, so recordings and all computation stay on your own machine.

| Stage | What it does |
| --- | --- |
| Pipeline | Stimulus alignment, preprocessing, contrast filtering, UMAP and OPTICS clustering |
| Cell classification | Label index maps, Fourier cell classification, sustained and transient classification |
| HMM | Hidden Markov model fitting and Viterbi decoding; fits keep running if the browser is closed |
| Reporting | Firing rate plots, polar plots, dominant modes, interactive Viterbi decoding |

**Requirements:** Python 3.10 or newer, Node.js 20 or newer, and three CPU cores during HMM fitting.

**Getting started:** clone the repository, install the Python and Node dependencies as described in its README, start the web app, and open one of the sample recordings included in `example_data/`.

---

[About](about.md) · [Research areas](research-areas.md) · [Computing](computing.md) · [Resources](resources.md) · [Training](training.md) · [Collaboration and access](access.md)
