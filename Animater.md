### Running Animations
* [lib\_ddos\_simulator](#lib_ddos_simulator)
* [Usage](#usage)

This way of running the simulator will animate the simulations

***WARNING***: Don't crash your computer by rendering a simulation that is too heavy. Only show simulations that are small. Only save simulations low resolution (that should also be small).

Note also that animations actually run about 1.5x faster in python than they do in pypy, likely something to do with numpy or matplotlib.

#### From the command line:
```bash
lib_ddos_simulator --animate
```
with some additional parameters:
```bash
lib_ddos_simulator --num_users 9 --num_attackers 1 --num_buckets 3 --debug --save --high_res --animate
```

#### Optional command line parameters:
| Parameter  | Default                    | Description                                                                                        |
|------------|----------------------------|----------------------------------------------------------------------------------------------------|
| num_users      | 1000     | Number of good users |
| num_attackers  | 10       | Number of attackers  |
| num_buckets    | 100      | Number of buckets    |
| rounds         | 20       | Number of rounds to run |
| debug          | False    | Display debug info   |
| animate        | False    | Save animations |
| save           | False    | Stores graphs or shows them |
| high_res       | False    | Uses higher resolution (slower) |
| graph_dir      | "/tmp/lib_ddos_simulator" | graph_dir |

A note on these parameters:
* If you choose to not save the animations and instead let it run, the animation will have lower dpi and quality because that is meant for debugging purposes. I turned off several moving parts for this to speed things up.
* If you choose to save the animations it will take much longer to run
* If you choose to save the animations with high res, it will take quite a long time depending on the simulation you are running and how many users/buckets you have in your simulation (and how long it takes). Note that when I run this for large simulations, it takes up to 15GB of RAM.

#### From a script:

> Note the optional parameters included below
> These are all the possible parameters to supply

```python
from pathlib import Path

from lib_ddos_simulator import DDOS_Simulator, Protag_Manager_Merge, Basic_Attacker

# Parameters to change for the animations
############################################################
num_users = 10
num_attackers = 1
num_buckets = 5
num_rounds = 10
# All the managers to run. See manager section for a list
manager_child_classes = [Protag_Manager_Merge]
# The type of attacker. See attacker section for a list
attacker_cls = Basic_Attacker
############################################################

# Not necessary to change below this line for typical use

sim = DDOS_Simulator(
    # Options to change above
    num_users=num_users,
    num_attackers=num_attackers,
    num_buckets=num_buckets,
    Manager_Child_Classes=manager_child_classes,
    attacker_cls=attacker_cls,
    # Not necessary to change for animations
    graph_dir=str(Path("~/Desktop/ddos_anim").expanduser()),
    save=True,
    high_res=False
)
sim.run(num_rounds, animate=True, graph_trials=False)
```