[Home](https://github.com/jfuruness/lib_ddos_simulator/wiki)

### Running Manager Comparisons
* [lib\_ddos\_simulator](#lib_ddos_simulator)
* [Usage](#usage)

This way of running the simulator will chart (for each scenario) the utility over all the rounds, and will chart all managers on one plot. The X axis will be percentage of users that are attackers.

Note, higher utility = better manager

#### From the command line:
```bash
lib_ddos_simulator --graph_combos
```
To display debug info:
```bash
lib_ddos_simulator --debug
```
#### Optional command line parameters:
| Parameter  | Default                    | Description                                                                                        |
|------------|----------------------------|----------------------------------------------------------------------------------------------------|
| debug          | False    | Display debug info   |
| tikz           | False    | Saves plots as tikz|
| save           | False    | Stores graphs or shows them |
| high_res       | False    | Uses higher resolution (slower) |
| graph_dir      | "/tmp/lib_ddos_simulator" | graph_dir |
| trials         | 2       | Number of trials to run |

#### From a script:

> Note the optional parameters included below
> These are all the possible parameters to supply

```python
from lib_ddos_simulator import Combination_Grapher, Sieve_Manager_Base, Attacker

# stream_level and graph_path defaults, can be omitted
grapher = Combination_Grapher(debug=False,
                              graph_dir="/tmp/lib_ddos_simulator",
                              tikz=False,
                              save=False,
                              high_res=False)

# For the full list of managers that is run by default, see Managers section
grapher.run(managers=Sieve_Manager_Base.runnable_managers,
            attackers=Attacker.runnable_attackers,
            percent_attackers_list=[x / 100 for x in range(1, 92, 5)],
            num_buckets=10,
            users_per_bucket=20,
            num_rounds=10,
            trials=2)