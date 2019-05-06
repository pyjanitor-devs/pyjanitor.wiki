# Getting Setup for Development on `pyjanitor`

tl;dr for experienced users:

1. Fork repository and clone fork locally.
1. Switch to default branch, `dev`. 
1. Create new virtual environment that houses dependencies:
    1. `conda` recommended:
        1. `conda env create -f environment-dev.yml`
        1. `conda activate pyjanitor-dev`
        1. `python setup.py develop`
    1. `venv` also possible. I don't know exact commands, but definitely installing everything in `environment-dev.yml` should be correct.
1. Create new feature branch!
1. Hack away!