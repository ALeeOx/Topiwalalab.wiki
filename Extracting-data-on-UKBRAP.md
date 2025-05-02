**Extracting data on UKBRAP** last updated 2.5.25

If you are working in our group you are likely to require a large amount of phenotypic and imaging/bulk data from the UKB. This is a guide written for beginners who have never coded before so it may be a bit simplistic if you are more advanced, but please feel free to add to it/change it if you have a more elegant way to do this!

**Step 1: Getting a list of field IDs you are interested in - needs to be in a .txt file**

First, have a look at the dataset and work out which fields you are interested in. To do this, navigate to the UKBRAP group main page. You should create a folder for your own work here with your name so we know whose it is and know not to alter any files in it. 

**Method 1: CohortBrowser**

On the main project page (before you go into your folder), you will find at least one CohortBrowser type file:

<img width="802" alt="Screenshot 2025-05-02 at 12 27 27" src="https://github.com/user-attachments/assets/615db5f8-3a9e-4efd-b6c4-01158aeb1dae" />

Click on the file name, in this case, "Imaging", and the CohortBrowser will open.

<img width="1491" alt="Screenshot 2025-05-02 at 12 28 48" src="https://github.com/user-attachments/assets/e0a3f6c1-8398-47c0-87af-a7f64f1bfad1" />

Here you will see the main cohort of 502,129 participants at time of writing. You can make this cohort more suited to your needs by changing 'Add Filter' - where you can select only females, for example, or only people who answered "yes" to having chronic pain; and you can also add negative filters, e.g. NOT anyone who is currently employed. You can save this Cohort for future use by clicking the floppy disk (square) icon on the top right. 

If you are looking to get everyone's data without filtering, then go straight to the 'Add Tile' button on the right. This shows you the entire UKB Showcase, and you can look into each different data field and see what information it contains.

<img width="1033" alt="Screenshot 2025-05-02 at 12 30 39" src="https://github.com/user-attachments/assets/57b783ad-2fbf-4552-bcfb-f02824f90a41" />

The value of 'Link' is how the data is coded on the RAP. In this case p670_i0 means it is from the participant cohort (p) for data field 670, at baseline (instance 0, i0). You will need to generate a .txt file of a list of these codes formatted like this (you can just enter p670 if you want all the instances), separated by rows, as below.


<img width="140" alt="Screenshot 2025-05-02 at 12 36 25" src="https://github.com/user-attachments/assets/bedc2168-3d16-430d-b5da-2f0570c17ed8" />


Next, you upload your .txt file into the UKBRAP by navigating to your folder, clicking 'Add' on the top right, and select 'Upload data'.

**Method 2: Using the main data dictionary**

The data dictionary containing a list of all the variables within Anya's master dataset is in the main page of the project. The data dictionary is a csv file of what each code means, the UKB path to it, and which data field/instance it relates to and unit of measurement. The current file is named 'data_dictionary_2025feb.csv'.

If there has been a new data download and you are trying to do this for a new dataset, follow the instructions on here: https://community.ukbiobank.ac.uk/hc/en-gb/articles/15955597101085-Is-there-a-data-dictionary

The dictionary can be used within RStudio/Jupyter Lab or downloaded onto your computer. You can then look through the variables of interest and generate your field ID .txt file from this.

If you want to do this on RStudio on UKBRAP, [start a session](https://dnanexus.gitbook.io/uk-biobank-rap/working-on-the-research-analysis-platform/running-analysis-jobs/rstudio), then upload the data dictionary in the Terminal tab using dx download, e.g. 
`dx download data_dictionary_2025feb.csv`

Change the file name if you have a new data dictionary. Once you have the dictionary on R, you can extract the field IDs of interest to save into a .txt file.

**Working in R Studio**
In terminal, save files by using dx upload into the project storage (if your session is based in the main project space) then remember to move into your own folder so we don't clog up the project storage.

`dx upload test.txt` #Saves the file test.txt into the main project storage
`dx mv test.txt some_folder/` #Moves the file test.txt into 'some_folder'. 

If 'some_folder' does not exist it renames the file to 'some_folder.txt', so remember to check this. 
Remember to check your files have saved by navigating into the folders you would expect them to be in before terminating your R Studio session!! Files you work on in RStudio are saved on a temporary drive that gets erased the moment the session is terminated so you will lose it unless you save. You can also save your .Rmd file directly into the project.