[Home](https://github.com/jfuruness/lib_ddos_simulator/wiki)
   * 0.1.0
     * Huge refactor of the animater
     * Lots of docs written
     * More unit tests
     * API functionality removed for stable release
     * Fluid simulators removed for stable release
   * 0.0.91
     * Flasgger updates
     * Added MOTAG algorithm
     * Added stopping condition to Sieve
     * Removed MOTAG due to bugs in their sudo code of their paper
     * Added Protag Manager Smart Merge - conservative and non conservative
     * Added attacker that attacks every time until it's the last one in the bucket
     * Added attacker that attacks every time until it's the only attacker in the bucket
     * Fixed animation naming overlap
     * Fixed bug in sieve that would shuffle according to ID if suspicion was equal (which grouped attackers together)
     * Fixed sims to always start from 1 bucket
     * Fixed sieve and motag to always start from 10 buckets
   * 0.0.9
     * Fixed worst case attacker legend
     * Fixed broken import on unit test
     * Flasgger updates
   * 0.0.8
     * Changed combination grapher to iterate over sim classes in most inner for loop
     * Updated flasgger required args
   * 0.0.7
     * Fixed worst case attacker bug. Added api endpoints, metadata. Added fluid users throughout.
   * 0.0.6
     * Updated because version wasn't shown correctly in pypi
   * 0.0.5b
     * Fixed install bug - needed manifest.in and incude_data=True for yml
   * 0.0.5
     * Fixed flasgger bug from pip install
     * Fixed console scripts (I hope)
   * 0.0.4
     * Fixed broken flasgger
   * 0.0.3
     * README updates
     * default trial change
     * logging removed due to inhibiting mp
     * animation resolution fixed, animation bug where users don't go into buckets fixed
   * 0.0.2 - Fixed bug where it always through pytest was running - multiprocessing now works correctly. Moved conftest.py and added other credits.
   * 0.0.1 - Added APIs, multiple managers, animations, etc
   * 0.0.0 - Basic simulation capabilities, no API