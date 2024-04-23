# Installation

1. Install [Git LFS](https://git-lfs.com/).
2. Clone the repository by adding the `--recurse-submodules` flag:
```
git clone --recurse-submodules --branch develop https://github.com/txusser/simpet.git
```
3. Install [python 3.9](https://www.python.org/downloads/release/python-390/). If you use [apt](https://help.ubuntu.com/kubuntu/desktopguide/es/apt-get.html) (most Debian based distros use it):
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.9
```
4. Create a python virtual environment from python 3.9, there are several options for this (we recommend [Conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html)):
  - [venv](https://docs.python.org/es/3.9/library/venv.html).
  - [Conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).
  - [virtualenv](https://virtualenv.pypa.io/en/latest/).

You can isntall miniconda in Linux with the following code:
```
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm -rf ~/miniconda3/miniconda.sh
```
Then restart your shell:
```
~/miniconda3/bin/conda init bash
~/miniconda3/bin/conda init zsh
```
5. Activate the virtual environment and install the requirements with: 
```
pip install -r requirements.txt
```
Sometimes, even activating the virtual environemnt, the shell will use the wide system `pip`, you can check it with `which pip` (in Linux). In that case, you may want to locate the python interpreter of your virtual environment or an alias (most of the times `python3.9`) then run:
```
/path/to/your/virtual-environtment/bin/python3.9 -m pip install -r requirements.txt
```

6. Install the project with (we recommend to be an user with root privileges):
```
make install
```

7. Decompress dummy data with:
```
make dummy-data
```

8. Activate your virtual environment and run a test with the simulation launcher:
```
python3.9 scripts/experiment.py
```

# Basic Usage

To make the most of this version of the project is strongly recommended to be familiar with [facebook-hydra](https://hydra.cc). The configuration of a given simulation (and reconstruction) is split into 3 groups: `global` configuration, `params`, configuration and `scanner` configuration (examples given below). The `scanner` group is a subgroup of `params` group and `params` is a subgroup of the `global` configuration.

- Example of [`global`](configs/config_test.yaml) configuration.
- Example of [`params`](configs/params/test.yaml) configuration group.
- Example of [`scanner`](configs/params/scanner/discovery_st.yaml) configuration group.

This approach allows the user to have several configuration groups and switch between them at no cost. For example, given the following tree of configurations (each subgroup has a "production" configuration and a "test" configuration):

```
.
└── configs/
    ├── config_prod.yaml  # global configuration group
    ├── config_test.yaml  # global configuration group
    └── params/
        ├── params_prod.yaml
        ├── params_test.yaml
        └── scanner/
            ├── siemens.yaml
            └── discovery.yaml
```

Using [facebook-hydra](https://hydra.cc) override syntax and the [`experiment.py`](scripts/experiment.py) launcher, switching between configurations is trivial:

```
# Running test configuration with Siemens scanner
python scripts/experiment.py --config-name config_test params/scanner=siemens
```

```
# Running prod configuration with test `params` and Discovery scanner
python scripts/experiment.py --config-name config_prod params=params_test params/scanner=discovery
```

```
# Running prod configuration with test `params` and Discovery scanner but doing only reconstruction
python scripts/experiment.py --config-name config_prod params=params_test params/scanner=discovery params.do_simulation=0
```

```
# Running prod configuration with test `params` and Discovery scanner, doing only reconstruction and overriding the scanner radius
python scripts/experiment.py --config-name config_prod params=params_test params/scanner=discovery params.do_simulation=0 params.scanner.scanner_radius=35
```
