# Self-Tuning PI
**Commands to run the gfc-dumbbell example with STPI ON for 100 seconds.**

./waf --run "scratch/gfc-dumbbell --stpi=true --queue_disc_type=PiQueueDisc --useEcn=true --stopTime=100"

A directory named by the time of simulation will be created in results/gfc-dumbbell directory. This directory will contain all the results like congestion window traces, queue length traces, pcap files, etc. In order to generate the graphs, run the ploTshell.sh file in the pcap folder in the respective directory. All the graphs will be finally collected in a directory called Graphs.

