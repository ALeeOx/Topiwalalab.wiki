# **Working in R Studio**
[This](https://dnanexus.gitbook.io/uk-biobank-rap/working-on-the-research-analysis-platform/running-analysis-jobs/rstudio) is the UKBRAP guide to using RStudio on the RAP. It is very comprehensive!

This page is an abbreviated version.

## Starting a session:
1. Tools > RStudio > NewRStudio (upper right) Note: use 'High' priority to avoid losing your interactive work, and consider changing 'Instance' to a higher memory one if you are working with a large dataset. More information about instance types [here](https://documentation.dnanexus.com/developer/api/running-analyses/instance-types) > Start Environment
2. Once the RStudio session status changes to Ready, click on the session name or 'Open' next to status to open the RStudio environment.

## Getting files into your workspace
1. Go to the Terminal tab (next to Console)
2. Download DNAnexus project files into the environment using dx download. E.g. `dx download test.csv`. RStudio will automatically look in the main project folder for the file, so if your file is in your folder, add the path, e.g. `dx download /Angie/test.csv` Downloaded files will appear on the bottom right 'Files'. Think of this as putting the appropriate .csv or data files into a box that RStudio can use. RStudio is operating in a separate environment to our main project DNANexus folders, so it cannot see anything you have not added to your virtual environment.
3. Once you've done this, go back to 'Console' and use the usual method of opening your dataset e.g. fread from data.table

## Saving files when you are done
1. Go back to Terminal
2. `dx upload test.txt` Saves the file test.txt into the main project storage
3. `dx mv test.txt some_folder/` Moves the file test.txt into 'some_folder'. 

If 'some_folder' does not exist it renames the file to 'some_folder.txt', so remember to check this.
**IMPORTANT:**
1. Please check file names because it can overwrite files with the same names or cause confusion because it doesn't prompt you to say there are 5 files with the same name in the same folder and you'll have to guess or go by timestamps to know what to delete. Easier to rename your files before saving to avoid the whole hassle.
2. Remember to check your files have saved by navigating into the folders you would expect them to be in before terminating your R Studio session!! Files you work on in RStudio are saved on a temporary drive that gets erased the moment the session is terminated so you will lose it unless you save. You can also save your .Rmd file directly into the project.

## Terminating a session
To terminate a session, select the 'Terminate' button on the upper right side of the Rstudio environment header. Note: closing the browser does not stop the app and you WILL be charged for computing time until you terminate it. As long as the job is running, you can return to that RStudio environment by going back to Tools>RStudio>RStudiosessionname.
