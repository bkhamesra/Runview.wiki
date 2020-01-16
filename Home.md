
Welcome to the Runview wiki!

### About RunView 
 The main purpose of these scripts is to analyse the data produces from ongoing and completed numerical relativity simulations. 

### Current Versions 
 This is a development version which currently works only for Binary Black Hole simulations. 

### Features 
 The current versions can stitch all the important data from multiple outputs of a BBH simulation and compile them under a single directory. Further, it then analyses the data about trajectories, Psi4, Momentum, Angular Momentum and Energy, Runstats and Spins of BH and compiles the results into a webpage. It can also identify the different regions like merger phase, quasi normal modes and peak of amplitude. 

### Usage 
 To use the Runview scripts for your simulations you can start by choosing the help option which displays the important functions - 
` python Runview.py --help`

To create the webpages from a simulation with multiple outputs - 
`python Runview.py --stitch_data <system-type> <path to simulation directory> <path to webpage directory>`

* system-type: This is type of system you want to analyse. (Currently BBH.)
* path to simulation directory - insert the path of simulation directory (should not have '/' at the end). Eg. /localdata/bkhamesra3/Runs/QC0_2centeres). All the stitched data will be placed in the same location inside the simulation. 
* path to webpage directory - insert the path where you want to output webpages. This will create an output directory with the same name as simulation with all important figures and webpages. 

### Optional Arguments:
* -h, --help :                 Show this help message and exit
* -v, --verbosity :            Add this option to print details about running processes - Mainly for debugging. Usage:       
                              -v or --verbosity (This is currently not functional)
*  -ah, --include_horizon :    Add this option to include the horizon outputs in results. Usage: -ah or
                              --include_horizon
*  --stitch_data :             Use this option to stitch multiple outputs. Usage:  --stitch_data
*  --find_merger :             Use this option to track the merger and final black hole. Usage: --find_merger
*  --find_qnm :                Use this option to find the quasinormal modes using Psi4. Usage: --find_qnm
*  -pd, --puncture_dynamics : Creates the necessary plots for puncture dynamics project. Usage: --puncture_dynamics

### Things to do - 
* Thorough testing and debugging on different platforms, with different BBH simulations (i.e. with multiple outputs).
* capability to rsync the code and create the plots while simulation is running.
* Include all the missing features of previous runview scripts. 
* Create files - hnmass-spin
* Add the following plots - mass, kicks, memory diagnostics, timer report, psi4 frequency plots
* Add more info in metadata (like puncture masses, time of merger, ringdown, max amp etc)
* Create Animations of trajectories, horizons etc and add to webpage. 
* Improving the layout of webpage - add the css script. Add options to include movies. 
* Merge the strain scripts. 
* Extend to other systems. 
* Shift from Matplotlib to Dash (or other alternate)
* Comparing results of two or more simulations. 
