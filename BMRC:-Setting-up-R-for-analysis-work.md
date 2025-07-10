BMRC Cluster allows you to run R or RStudio to do analysis work using the computing power of the cluster. However it doesn't run in the way you would imagine, so this is a common pitfalls page for someone setting up their rescomp. The BMRC official guidance is [here](https://www.medsci.ox.ac.uk/for-staff/resources/bmrc/r-and-rstudio-on-the-bmrc-cluster).

When you login to the cluster initially you can still access the internet. You can navigate to your data directory `cd /well/topiwala/users/abc123` and load up an R module. At time of writing the most up to date module is R/4.3.2-gfbf-2023a.

Check which modules are available: `module avail R/`

Load your desired module:

`module load R/4.3.2-gfbf-2023a`

This comes with some preinstalled R libraries, which you can check using: `module whois R/4.3.2-gfbf-2023a`

But if you are working with some packages that are not there, you will have to install them yourself. This has to be done when you are logged in to the cluster, before you navigate to your data directory.

Set up an R profile: `nano ~/.Rprofile`

Add the following code to the R profile:

R_LIBS_BASE="/well/<group>/users/<username>/R"

BMRC_RPROFILE="/apps/misc/R/bmrc-r-user-tools/Rprofile"

if (Sys.getenv("SINGULARITY_CONTAINER") == "") {

source(BMRC_RPROFILE)

} else {

print("[BMRC] Warning: The BMRC Rprofile has been de-activated because R is running inside a singularity container.")

}

NB1 Please add one blank line to the end of your ~/.Rprofile file or it will not load.

NB2 You need to customise the first line by setting R_LIBS_BASE to the directory you chose in Step 1. You can choose any directory that you have access to but you need at least to change "<group>" and "<username>" to your real values. Everything up to but not including the last directory of R_LIBS_BASE must already exist.

NB3 The code above ensures that the BMRC-provided Rprofile is installed when running R directly on the cluster. However, the BMRC Rprofile should not be installed when running R inside a Singularity container such as the BMRC-provided [SAIGE](https://www.medsci.ox.ac.uk/scientific-software-directory/#software-singularity) container. For this reason, the code above automatically ensures that the BMRC RProfile is de-activated when running inside a Singularity container.

Then navigate to your data directory `cd /well/topiwala/users/abc123` and set up an empty folder R for all the locally stored packages to be downloaded to `mkdir R`

`module load R/4.3.2-gfbf-2023a`

`R`

And it should look something like this:
[1] "[BMRC] You have sourced the BMRC Rprofile provided at /apps/misc/R/bmrc-r-user-tools/Rprofile"
[1] "[BMRC] Messages coming from this file (like this one) will be prefixed with [BMRC]"
[1] "[BMRC] You are running R on host <XXX> with CPU <YYY>"
[1] "[BMRC] While running on this host, local R packages will be sourced from and installed to /well/<group>/users/<username>/R"

The path in the final line should an extension of your R_LIBS_BASE variable, with sub-directories for the R version and the CPU architecture i.e. /<R_LIBS_BASE>/<R version>/<architecture>
As a final check, from within R run the .libPaths() command and check that the first entry shows the same directory as specified in the last line of the output in (a).

If all of that works then you can start installing packages the usual way on R:

`install.packages("packagename")` 

After installing packages then you can request interactive nodes on the cluster and submit jobs in sbatch. Once you receive a cluster node login, it cannot access the internet so you cannot install packages at that stage and will have to open a new terminal window and start a session where you are not on the cluster and install the packages there. Occasionally if you are working on the cluster on a node e.g. ivybridge and your session gets interrupted and you try to resume your R session on a different node then R will refuse to load. To overcome this problem you can either move your R session to a different node or delete the .RData file from your saved session and restarting your R session. Another time it won't load is if you are in your home directory because it's looking for files from your data directory, so navigating there and loading R from within your data directory will solve that problem.