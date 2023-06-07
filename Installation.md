[Home](https://github.com/jfuruness/lib_ddos_simulator/wiki)

# System Requirements
* Linux (possibly works on others, but untested)
* The more cores, the faster certain aspects will run

# Dependencies
You need pip.

```sudo apt-get install -y python3-pip```

If you want to run animations, you need ffmpeg

```sudo apt-get install -y ffmpeg```

```sudo apt-get install -y python3-tk```

```sudo apt-get install libjpeg-dev zlib1g-dev```

# Install
```pip3 install lib_ddos_simulator```

# Install for development with pypy

NOTE: This does not currently work on ahlocal, which does not have the latest ubuntu version.

1. First download the pypy tarball from https://buildbot.pypy.org/nightly/release-pypy3.10-v7.x/pypy-c-jit-latest-linux64.tar.bz2
2. Extract the tarball
3. Run steps below

```
pypy-c-jit-latest-linux64/pypy-c-jit-107425-07561e2940ea-linux64/bin/pypy3.10 -m venv pypy_310_env
source pypy_310_env/bin/activate
git clone https://github.com/jfuruness/lib_ddos_simulator.git
cd lib_ddos_simulator
pypy3 -m pip install -e .
```

# Install for development
```
python3 -m venv env
source env/bin/activate
git clone https://github.com/jfuruness/lib_ddos_simulator.git
cd lib_ddos_simulator
pip3 install -e .
```

# To test from a pip install
```
# I know this is wrong, I figured out how to fix it, but it works so whatevs
pip3 install wheel
pip3 install lib_ddos_simulator
pip3 uninstall lib_ddos_simulator
pip3 install lib_ddos_simulator --install-option test
```