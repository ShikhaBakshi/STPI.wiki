# Self-Tuning PI

**Command to run the gfc-dumbbell example with STPI ON for 100 seconds.**

./waf --run "scratch/gfc-dumbbell --stpi=true --queue_disc_type=PiQueueDisc --useEcn=true --stopTime=100"

**Command to run the gfc-dumbbell example with STPI OFF for 100 seconds.**

./waf --run "scratch/gfc-dumbbell --stpi=false --queue_disc_type=PiQueueDisc --useEcn=true --stopTime=100"

## Results

The following directory structure will be created in the ns-3 root directory to store the results of the simulation:

_ns-3/results/gfc-dumbbell_

A directory named by the simulation date and time will be created in the gfc-dumbbell directory for each simulation.
This directory has the following folders:
* cwndTraces : Contains the congestion windoe traces
* pcap : Contains the pcap files
* queueTraces : Contains the drop and mark traces
* ProbTraces : Contains the probability traces, etc.

### Commands to generate Graphs

1. cd results/gfc-dumbbell/respective_simulation_folder/pcap

2. ./ploTshell.sh

On running the above shell script the overall throughput of the senders and the router will be printed on the terminal. Also, all the graphs will be collected in a directory named Graphs in the respective simulation folder.





