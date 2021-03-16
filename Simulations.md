[Home](https://github.com/jfuruness/lib_ddos_simulator/wiki)

# Table of Contents
* [Simulation Setup](#Simulation-Setup)
* [Combination Grapher](https://github.com/jfuruness/lib_ddos_simulator/wiki/Combination-Grapher)
* [Animater](https://github.com/jfuruness/lib_ddos_simulator/wiki/Animater)
* [Grapher](https://github.com/jfuruness/lib_ddos_simulator/wiki/Grapher)
* [Managers](https://github.com/jfuruness/lib_ddos_simulator/wiki/Managers)

# Simulation Setup
* [Home](https://github.com/jfuruness/lib_ddos_simulator/wiki)
* [Table of Contents](#Table-of-Contents)

The simulation works like the following. You choose an attacker, which will have a specific attacker behavior. You choose a good user, which will have a specific behavior (currently one choice for good user). Then you will have a manager controlling the DDOS system. The manager controls the algorithm that is used to move users and attackers around. It puts attackers and users into "buckets". In a real world environment, each bucket might be a different port on a server, or even different servers entirely. The simulation uses arbitrary rounds. Every round, attackers can choose to attack or not attack. When an attacker attacks, all users that are connected to that bucket lose service. The attackers goal is to minimize the service to good users. After the attackers either attack or not attack, the manager can act. The manager, based on it's algorithm, can create new buckets, move users around, or kick users out of the system. The managers goal is to maximize profit. The manager gains revenue from all users that get service. Every bucket a manager has is considered a cost.
 
1. Simulation is initialized with arguments to specify attack/defense scenario (see [Usage](#usage))
2. Users and attackers are shuffled together
3. Managers are initialized with the same starting configuration of users
4. Each round:
    a. Buckets are attacked
    b. The grapher and animater captures the data
    c. The manager detects attackers and shuffles (according to that manager's algorithm)
    d. All buckets are reset to "not attacked"
8. The grapher or animater represents the data