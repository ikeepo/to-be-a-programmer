# uv

# Commands

```shell
uv python list  # The avaiable Python versions managed by `uv`
uv pip install . # from pyproject.yaml [dependencies]
uv pip list
uv run # select a python version based on requires-python in pyproject.yaml or python-version file
uv remove package # --dev for dev group
```

## Configuration

```shell
[tool.uv]
extra-index-url = ["https://download.pytorch.org/whl/cpu"] # 优先找这里的源
override-dependencies = ["markupsafe<3.0.3"] # 强制覆盖类型
```

# Best Practice

```shell
uv self update
uv init --bare # only create pyproject.yaml without main.py and README.md
uv python pin 3.13.3 # create .python-version file and pip python version
uv add --dev doorstop # add new module, add --no-sync to update pyproject.yaml only without create .venv and install
# --dev add [dependency-groups] in the pyproject.yaml

```
