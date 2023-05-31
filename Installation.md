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

# Install for development
```
python3 -m venv env
source env/bin/activate
git clone https://github.com/jfuruness/lib_ddos_simulator.git
cd lib_ddos_simulator
python3 setup.py develop
```

# To test from a pip install
```
# I know this is wrong, I figured out how to fix it, but it works so whatevs
pip3 install wheel
pip3 install lib_ddos_simulator
pip3 uninstall lib_ddos_simulator
pip3 install lib_ddos_simulator --install-option test
```