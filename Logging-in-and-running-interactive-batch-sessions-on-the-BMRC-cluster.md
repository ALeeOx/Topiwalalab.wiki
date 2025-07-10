If you're working with bulk genomic or imaging data you may have to use the BMRC cluster (otherwise known as rescomp). The BMRC already provide a very comprehensive guide on how to use this [here](https://www.medsci.ox.ac.uk/for-staff/resources/bmrc/r-and-rstudio-on-the-bmrc-cluster).

But just in case you're starting off new without having done this before, this is a short guide.

## Log in to the BMRC cluster
First load Terminal in your Mac (Linux for windows) and connect to the BMRC cluster.
BMRC guidance [here](https://www.medsci.ox.ac.uk/for-staff/resources/bmrc/cluster-login)
`ssh username@cluster1.bmrc.ox.ac.uk`

The first factor is a password you've chosen, and the second factor is a 6 digit code from your Authenticator app. 
Note: Two factor codes are single use and cannot be reused after a failed login attempt!! Wait 30 seconds and use the next 6 digit code.
Note2: Nothing appears on the terminal when you're typing for privacy reasons so it is really weird, you're typing and it doesn't look like anything is happening. Just type in the passwords and press enter to proceed. If you're not sure you've made a mistake just backspace ++ then retype. 
If you are logging in for the first time you may have to change your password from what was given to you on the welcome email. Full instructions are on the link above (BMRC guidance for logging in)

## Orientation within the BMRC cluster
When you first log in, you are on the cluster home directory (username folder in cluster 1). This is not where you are going to do all your work, as the cluster doesn't have the storage to keep everyone's individual folders and settings. So you will have to navigate to your data directory folder within the group:
`cd /well/topiwala/users/[username]` (Change Username to yours e.g. abc123)

This is your data directory where your stuff should be saved.
The app [FileZilla](https://filezilla-project.org) is really helpful for uploading/downloading stuff off your cluster. Use the client version, and you can log in using the same password and code system that you use to log into the BMRC cluster and then transfer files into your cluster folders or download files off it.

## Requesting an interactive cluster session
The BMRC Cluster is made up of a small number of login nodes and a large number of compute nodes. The BMRC Cluster uses Slurm to distribute jobs to compute nodes. So from your perspective, you login and if you're running an interactive analysis session, you join a login node and tell the Cluster what you need, e.g. imaging analysis might require 3 nodes, and the Cluster will allocate you 3 nodes to work on. If you're running a long code that will take some time, you again login and submit it to the Cluster and it will arrange to run it. You can't run jobs just off the login nodes because all users will be impacted especially by high computing memory requirements - you'll make everyone slow if you're doing everything in the entryway, basically. So let's start with an interactive session.

You will need this for any analysis, and increasing file sizes or analytical requirements will mean you need more space.

Login to the cluster as usual, navigate to your /well/topiwala/users/[username] folder, then run:
`srun -p short --pty bash` for small jobs
`srun -p short --cpus-per-task 3 --pty bash` for larger jobs, in this case I've asked for 3 cpus for the task to do a big imaging analysis. 

The output you see on screen will look as follows: 

[username@rescomp1]  srun -p short --pty bash 

srun: job 84496 queued and waiting for resources 

srun: job 84496 has been allocated resources 

[username@compe028 ~]$

When you have finished with the session, logout as normal by typing `exit` and you will return to the home directory. 

## Running a longer job on SBATCH

The BMRC guide for SBATCH is [here](https://www.medsci.ox.ac.uk/for-staff/resources/bmrc/using-the-bmrc-cluster-with-slurm).
The easiest way of running a long job is by submitting a bash script file to the Cluster. So if you're running an R job, for example, you will need 2 scripts - a bash script telling the cluster to run a job on R, e.g. hello.sh and the actual R code in a file e.g. hello.R.

The BMRC link above gives you a worked example, but it's not R specific, so here's an example of a .sh script that works. Change job name, output and error path usernames (the abc123) and the output/error file name if you like (output.out), and change the module if you're loading a different R module, and your Rscript name (test.R).

`#This is now the bash script to pair with the R script`

`#!/bin/bash `

`#SBATCH -J jobname`

`#SBATCH -A Topiwala.prj `

`#SBATCH -p long`

`#SBATCH -o /well/topiwala/users/abc123/output.out `

`#SBATCH -e /well/topiwala/users/abc123/error.err `

`#SBATCH -c 3`
`# Some useful data about the job to help with debugging` 

`echo "------------------------------------------------" `

`echo "Slurm Job ID: $SLURM_JOB_ID" `

`echo "Run on host: "`hostname`` 

`echo "Operating system: "`uname -s``

`echo "Username: "`whoami`` 

`echo "Started at: "`date`` 

`echo "------------------------------------------------" `

`module load R/4.3.2-gfbf-2023a`

`Rscript test.R`

`# End of job script`

And the test.R file should look something like this:

`library(data.table)`

`library (ggplot2)`

`test<-as.data.frame(fread("/well/topiwala/users/abc123/cohortfile.csv"))`

`#R code here`

`write.csv(final result,"/well/topiwala/users/abc123/testresults.csv",row.names=F)`

Then you put the sbatch into the command line:

`sbatch test.sh`

And voila, it should run and give you a job number e.g. 12345678. To check the job status, you can either check the output file `nano output.out`. If there's an error you can see it on `nano error.err` (or whatever file names you've chosen for output/error), or to check the job status in case it's a slow one and you just want to make sure it's already running, then run `sacct -j 12345678`