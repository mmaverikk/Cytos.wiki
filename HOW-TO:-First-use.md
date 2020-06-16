M System Simulator
===================================
The application is currently available only in version for Windows. To install, simply unpack the contents of the ZIP file to any directory. Installation of .NET framework version 4.6.1 or higher is required. The simulator is launched by running Cytos_v2.exe.The file CytosV.exe is a standalone visualizer of simulation outputs (snapshots) based on the Unity framework.

On some machines the OS might block the software. It can be fixed by clicking "More info" and choosing "Run anyway". 

Note: Visualization is supported only on 64bit OS.

To simulate an M System, please follow these steps:
===================================================
1. Load an M system description from an .xml file. The installation package contains an example file named SystemDescription.xml. The format of the file is rather simple and you can edit it in any text editor. An intuitive editor of M System input files will be included in the next version.

2. To start the simulation, select Run from the menu, or click the Run button.

3. During simulation, a statistics of tiles and floating objects can be viewed in the Simulation log file.

3. Stop button stops the simulation. When run again, the simulation continues from the last step.

4. Restart button or menu item restarts the simulation, so than next Run starts from the beginning. Since the simulation is stochastic, results can differ in each run.

5. Simulation results are automatically saved into Snapshot File and they can be visualized anytime by choosing "Visualize snapshot" from menu. Visualization controls:

* ->, <-: move forward and backward through simulation steps
* W, S: zoom in and out
* Q, E, A, D: rotate view
* Mouse movements: change position of the observer

6. A sequence of snapshots (in .xml format) can be also saved to a specified file by choosing "Save snapshot", and it can be later viewed by running the CytosV.exe visualizer.

7. Some functions of the simulator are not publicly released in this version (e.g., multiple runs producing statistics).