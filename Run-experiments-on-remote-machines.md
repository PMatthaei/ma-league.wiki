# Using Docker (>19.0.3) on a VM
1. Connect to your remote machine via ssh `ssh <user>@<address>`
1. Clone repository `git clone https://github.com/PMatthaei/ma-league.git`
2. Navigate to docker folder `cd docker` and run `bash build.sh` script
3. `screen -ls` to see running screens
4. `screen -d -m -S <name>` to create named session in detach mode
5. `screen -r <name>` to re-attach screen
6. Run experiment via `bash run.sh` within screen
7. Follow the run configuration process presented by the script
8. `Ctrl-A+Ctrl-D` to detach from within screen
9. Download results folder via: `scp -r <user>@<address>:/ma-league/results/ <destination path>/ma-league/results/`

# Using SLURM Jobs