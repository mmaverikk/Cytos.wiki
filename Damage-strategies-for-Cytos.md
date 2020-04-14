## 1 Existing damage strategies

### 1.1 Multiple Runs (fixed kills) V2

The strategy has the following parameters:</br>
- **Number of runs** - number of experiments to run.
- **Number of steps in each run** - number of steps to perform in one experiment.
- **Count cells every X step** - The cell count is performed and saved into cytos.log file every X step. This is normally se to 1 to get the best granularity to allow to see how system evolved over the time during experiments.
- **No of kills in each experiment** - number of damages inflict by the strategy in each experiment.
- **Probabilistic selection Y/N** - Parameter to tell the program whether the damages shall be randomly distributed or followed a patter. If you choose ”N” that your chosen Number of kills in each experiment shall be multiple of Number of steps in each run.
- **Tile name to remove** - Name of the tile to be targeted. If the parameter is empty then the strategy targets all tiles.

In essence, the strategy works this way. If No of kills in each experiment = X is smaller than Number of steps in each run then strategy chooses X steps (either randomly or evenly based on parameter Probabilistic selection) in which damage is done to one tile. On the other hand, if No of kills in each experiment = X is greater than Number of steps in each run then strategy chooses each step, apart form first one, and reminder is distributed randomly or evenly. 

One damage is performed in this fashion. Strategy chooses randomly selected component (consider a component to be a cell at its current state of development). If required component contains a tile of targeted name, the tile is removed. If not, the strategy starts iterating components form initial randomly chosen component until there is a component with targeted tile name and the tile is removed. It is possible for a strategy to iterate all components and find no component with targeted tile. In that case, no tile is removed.

Strategy Multiple Runs (fixed kills) is deprecated and not available.

### 1.2 Multiple Runs (probabilistic kill) V2

The strategy has the following parameters:
- **Number of runs** - same as above.
- **Number of steps in each run** - same as above.
- **Count cells every X step** - same as above.
- **Probability of the kill** - a number in the interval (0, 1).
- **Tile to remove** - same as above.

This strategy can be used to remove number of cells between 1 and Number of steps in each run−1. It works in the following way: each step between 2 and Number of steps in each run is marked with probability of Probability of the kill to remove desired tile. This means, the strategy will perform removals of around Number of steps in each run ∗ Probability of the kill rounded to integer. 

Strategy Multiple Runs (probabilistic kill) is deprecated and not available.

### 1.3 One off damage test

This test is in principle different to previous test strategies. In essence, the test will let system grow until there are two complete cell. Initial cell is removed then, since this one can always grow. Therefore test start with one complete healthy cell. Next, we remove required number of particular tiles for the healthy cell and let system evolve over next few steps to see how and if it grows. 

Parameters for the test:
- **Number of runs** - number of experiments to run.
- **Tile name to remove** - name of the tile to be removed.
- **Number of tiles to remove** - how many tiles shall be removed.
- **Number of recovery steps** - number of steps to perform in one experiment after damage was inflicted.

## 2 Proposed new damage strategy

The above mentioned damage strategies have their weaknesses. For example, only strategy Multiple Runs (fixed kills) V2 is capable of inflicting damage above 100% and if we want to inflict serious damage, we must choose No of kills in each experiment well above Number of steps in each run. For example, we choose: 

- No of kills in each experiment = 180
- Number of steps in each run = 120

This will perform at least one damage in each step but the first one. Remaining 61 damages will be randomly distributed in steps 2 to 120 and hence we will have 61 steps in which systems inflict two damages. Another example is the following set up:

- No of kills in each experiment = 240
- Number of steps in each run = 120

But this selection reduces the damage almost deterministic procedure since the system will perform 2 damages in each step but the first one and only two damages will be distributed randomly in between steps 2 and 120. The damage procedure also starts its work in step two. It may be more realistic to let the system grow, for example based on parameter delay in XML configuration file, and start damaging after some initial period. We may consider a new strategy with the following properties:

- Start damaging system after initial number of steps. How the number of initial steps to be computed or whether it will be strategy parameter is to be decided.
- Consider ”percentage damage” in each step. That would mean that if strategy is supposed to damage 15% of oct small tiles, it would enumerate all oct small tiles in the system and remove each one with the probability of 15% in each step.

## 3 Data analysis

Damage strategy stores necessary information in cytos.log file. In order to produce data statistics, the following steps should be followed:
1. Adjust MSystemSeptumX1.xml file to meet the specification.
2. Remove cytos.log file before you run Cystos.exe in order to have statistics for one experimental run in one file and not to mix it with older ones.
3. Run Cytos.exe program, load MSystemSeptumX1.xml and run your chosen damage strategy from Run menu.
4. Close Cytos program and save generated cytos.log file.
5. Get statistics using into csv file by the following command in command prompt findstr STAT cytos.log > cytos.csv
6. Open cytos.csv file using Notepad, and by Find/Replace facility, remove string ”STAT>>” from beginning of each line.
7. Run R script cytos v2.R.