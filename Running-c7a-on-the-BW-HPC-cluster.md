## Account Creation and Credentials

Please refer the [BW HPC wiki](http://www.bwhpc-c5.de/wiki/index.php/BwUniCluster_User_Access#Login). 

Basically you use your u-account, but there are some forms to fill prior online. 

## Login

With SSH:

`ssh uagvu@bwunicluster.scc.kit.edu`

Replace `uagvu` with your handle. Also works from outside the KIT network (did not work for me from eduroam -ts).

For lazy people add an alias to ~/.ssh/config

    Host cluster
        User uxxxxx
        Hostname bwunicluster.scc.kit.edu

Then copy your public ssh key to the cluster

    ssh-copy-id cluster

You can now login password-less with

    ssh cluster

## Clong the c7a repo

Use `unset SSH_ASKPASS` to disable UI password queries, so you can enter your git password.

Clone the repository with `https://emiswelt@github.com/PdF14-MR/c7a.git`, replace `emiswelt` by your username (or if you know my password, you can use `emiswelt` too :))

## Compiling c7a on the HPC

Use `module load compiler/gnu/4.9` to enable the g++ 4.9, which is needed to compile c++14. Then, excute the c7a compile script, `./compile.sh` in the c7a directory. 

## Running jobs on the HPC manually

Basically, jobs can be queued for execution using the `msub` tool. 
[Relevant section in the BW HPC Wiki.](http://www.bwhpc-c5.de/wiki/index.php/Batch_Jobs)

### Examples:

Queue an interactive execution of `./invoke.sh`, with the name `test`, on a single machine,
and with estimated running time of one second:

`msub -I -V -N test -l nodes=1:ppn=1,walltime=0:00:01 ./invoke.sh`

Queue a non-interactive execution of `./example.sh`, with the name `example`, on ten machines 
with an estimated running time of one second and write the output to the file `example.out`:

`msub -N example -l nodes=10:ppn=1,walltime=0:00:01 example.sh -o example.out`

Note: If the output file is omitted, an output file name is generated from the job id. 

### Monitoring jobs

It is possible to list all own queued, idle and running jobs with the `showq` command. 

Details for a job can be shown with `checkjob`.

### Remarks on file system

The directories `$WORK` and `$HOME` are the same on each machine.

## Running c7a programs on HPC 

**Important**: Before c7a can be executed, the gcc 4.9 module has to be loaded with `module load compiler/gnu/4.9`.

There is a helper script (`invoke.sh`) that wraps c7a applications and provides c7a with sufficient input arguments (rank and hostlist) to run on the BW HPC cluster. Since passing params trough `msub` is not possible, the command to execute and port to use are defined inside the script as variables that can be changed. 

The script automatically parses the hostlist given by the SLURM resource management system and converts it into a representation suitable for invoking c7a. 

The helper script `invokeInteractive.sh` spawns an interactive version of the task given in invoke.sh on a single node. 

The helper script `invokeCluster.sh` spawns the task given in invoke.sh on a number of nodes specified by the first parameter. 