# Duplicating a Python Environment

Record the python version (example 3.9.19)

If the python environment was built using Conda:

- Open anaconda prompt
- `conda activate myEnvironment`
- `conda env export > environment.yml`
- `conda env create -n new-env-name -f environment.yml python=3.9.19`

If only pip was used:

- Open command prompt
- Change directory to python scripts folder
- `pip freeze > requirements.txt`
- Create or download the new python environment with the desired version number
- Change directory to new python environment
- `pip install -r requirements.txt`

[Using Requirements.txt](https://www.freecodecamp.org/news/python-requirementstxt-explained/)

[Create conda env documentation](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment)

[How to install Conda from yaml](https://stackoverflow.com/questions/76040332/conda-install-cant-install-packages-from-requirements-txt)