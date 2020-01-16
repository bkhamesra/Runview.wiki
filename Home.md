
Welcome to the Runview wiki!

### About RunView 
 The main purpose of these scripts is to provide tools to analyse the data produced from ongoing and completed numerical relativity simulations and present them as a visually understandable summary in form of HTML pages/Jupyter notebooks. 

### Current and Upcoming Versions 
 Runview-v1 - This is a initial version which currently works only for Binary Black Hole simulations developed using GT-Maya code. It can be easily adopted to Einstein Toolkit or ET-based codes. 

 Runview-v2 - This version will aim to extending the scope of Runview from Binary Black holes to any compact object simulations (Stating, Rotating or Boosted Star/Black hole, Binary black holes, Binary Neutron star, Neutron star-Black holes etc). A lot of new functionalities will also be added including checking status of ongoing simulations, construction of gravitational waveform templates for LIGO and performing match calculations. 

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
* Add capability to rsync the code and create the plots while simulation is running.
* Add the following plots - quasinormal modes, kicks, memory diagnostics, timer report, psi4 frequency plots
* Add more info in metadata (like puncture masses, time of merger, ringdown, max amp etc)
* Integrate Plotly version