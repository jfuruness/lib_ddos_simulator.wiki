[Home](https://github.com/jfuruness/lib_ddos_simulator/wiki)

# Testing during development
```
cd lib_ddos_simulator
python3 setup.py test
```

# To test a specific pytest marker
```
cd lib_ddos_simulator
pytest -m <submodule_name>
```

# To avoid slow tests
```
cd lib_ddos_simulator
pytest -m "not slow"
```

# To test from a pip install
```
pip3 install wheel
# janky but whatever. Done to install deps
pip3 install lib_ddos_simulator
pip3 uninstall lib_ddos_simulator
pip3 install lib_ddos_simulator --install-option test
```