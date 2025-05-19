# **Extracting data on UKBRAP** 

Updated 2.5.25

If you are working in our group you are likely to require a large amount of phenotypic and imaging/bulk data from the UKB. This is a guide written for beginners who have never coded before so it may be a bit simplistic if you are a more advanced coder, but please feel free to add to it/change it if you have a more elegant way to do this!

## **Step 1: Getting a list of field IDs you are interested in - needs to be in a .txt file**

First, have a look at the dataset and work out which fields you are interested in. To do this, navigate to the UKBRAP group main page. You should create a folder for your own work here with your name so we know whose it is and know not to alter any files in it. 

### **Method 1: CohortBrowser**

On the main project page (before you go into your folder), you will find at least one CohortBrowser type file:

<img width="802" alt="Screenshot 2025-05-02 at 12 27 27" src="https://github.com/user-attachments/assets/615db5f8-3a9e-4efd-b6c4-01158aeb1dae" />

Click on the file name, in this case, "Imaging", and the CohortBrowser will open.

<img width="1491" alt="Screenshot 2025-05-02 at 12 28 48" src="https://github.com/user-attachments/assets/e0a3f6c1-8398-47c0-87af-a7f64f1bfad1" />

Here you will see the main cohort of 502,129 participants at time of writing. You can make this cohort more suited to your needs by changing 'Add Filter' - where you can select only females, for example, or only people who answered "yes" to having chronic pain; and you can also add negative filters, e.g. NOT anyone who is currently employed. You can save this Cohort for future use by clicking the floppy disk (square) icon on the top right. 

If you are looking to get everyone's data without filtering, then go straight to the 'Add Tile' button on the right. This shows you the entire UKB Showcase, and you can look into each different data field and see what information it contains.

<img width="1033" alt="Screenshot 2025-05-02 at 12 30 39" src="https://github.com/user-attachments/assets/57b783ad-2fbf-4552-bcfb-f02824f90a41" />

The value of 'Link' is how the data is coded on the RAP. In this case p670_i0 means it is from the participant cohort (p) for data field 670, at baseline (instance 0, i0). You will need to generate a .txt file of a list of these codes formatted like this (you must enter all the instances separately, e.g. p670_i0 and p670_i2. Leaving it blank e.g. p670 results in an error), separated by rows, as below.


<img width="140" alt="Screenshot 2025-05-02 at 12 36 25" src="https://github.com/user-attachments/assets/bedc2168-3d16-430d-b5da-2f0570c17ed8" />

**Important:** Always add 'eid' to the top of your text file otherwise you won't have the EIDs to work from!
Next, you upload your .txt file into the UKBRAP by navigating to your folder, clicking 'Add' on the top right, and select 'Upload data'.

### **Method 2: Using the main data dictionary**

The data dictionary containing a list of all the variables within Anya's master dataset is in the main page of the project. The data dictionary is a csv file of what each code means, the UKB path to it, and which data field/instance it relates to and unit of measurement. The current file is named 'data_dictionary_2025feb.csv'.

If there has been a new data download and you are trying to do this for a new dataset, follow the instructions [here](https://community.ukbiobank.ac.uk/hc/en-gb/articles/15955597101085-Is-there-a-data-dictionary).

The dictionary can be used within RStudio/Jupyter Lab or downloaded onto your computer. You can then look through the variables of interest and generate your field ID .txt file from this.

If you want to do this on RStudio on UKBRAP, [start a session](https://dnanexus.gitbook.io/uk-biobank-rap/working-on-the-research-analysis-platform/running-analysis-jobs/rstudio), then upload the data dictionary in the Terminal tab using dx download, e.g. 
`dx download data_dictionary_2025feb.csv`

Change the file name if you have a new data dictionary. Once you have the dictionary on R, you can extract the field IDs of interest to save into a .txt file.

**Important:** Always add 'eid' to the top of your text file otherwise you won't have the EIDs to work from!

***

## **Step 2: Using table Exporter**

The best way of extracting a high amount of phenotype data for a cohort is using Table Exporter. There are other ways, detailed [here](https://dnanexus.gitbook.io/uk-biobank-rap/working-on-the-research-analysis-platform/accessing-data/accessing-phenotypic-data), but the main way I've found that works for me with the least amount of headache/python coding is Table Exporter.

Go to Tools dropdown menu on the top of your UKBRAP page and select 'Tools Library'.
![Screenshot 2025-05-02 at 15 38 22](https://github.com/user-attachments/assets/21e56f0a-8cbb-401d-9bf8-06150baae3bf)


Scroll down the list (it's alphabetical) and find 'Table Exporter' and click on the words 'Table Exporter'. It takes you to the Table exporter information page which actually contains all the inputs and details on what you can modify here. Click the green 'Run' button on the top left. 
![Screenshot 2025-05-02 at 15 39 55](https://github.com/user-attachments/assets/dd2c47cd-39cc-4c2b-9af3-a659d2b081d7)

This then takes you to a few menus where you can input information. Please change the Job Name to whatever you want your job name to be, and please select your output location (ideally your folder within the main project, to reduce clutter).

![Screenshot 2025-05-02 at 15 45 29](https://github.com/user-attachments/assets/a612ce0e-5d91-4636-9959-606df4a203ea)

The next screen allows you to populate your dataset. Under 'Dataset or cohort or Dashboard', select the main dataset or cohort you are interested in. The class can be CohortBrowser or Database or Dataset. The file containing Field Names is the .txt file you generated earlier. 

**IMPORTANT:** 
Remember to rename your dataset here, under 'Options'>Output Prefix, otherwise it will save a file called data.csv into your output folder. The RAP overwrites if there are 2 files with the same name so you could potentially overwrite yours or someone else's file if you are not careful!! Just put in the name of your file here, e.g. smokingcohort. Table Exporter adds the .csv automatically at the end. The coding option 'RAW' presents the data in a format coded by the biobank, e.g. Sex = 0 for "Female". Header style "UKB-Format" gives you headers that match the original UKB format, e.g. 123-4.5. "Field-Title" should give you the actual title of the field e.g. "Age at recruitment". 

**IMPORTANT:** Make sure you select the 'Entity' (i.e. participant, olink) you are extracting your data from before running the table-exporter job, otherwise sometimes the exporter runs for ages and will rack up costs. This is based on [this resource](https://github.com/UK-Biobank/UKB-RAP-Notebooks-Access/blob/5b19f3bee877733991d303a82fe902a01731ddac/RStudio/A110_Export_participant_data.Rmd#L8). A dictionary of the current entities available is called 'entity_dictionary_2025feb.csv' in the main page of our project. Enter the value in 'entity' into Table Exporter, e.g. participant for phenotype data, and olink_instance_0 for Olink Instance 0 NPX Result.

![Screenshot 2025-05-02 at 15 51 06](https://github.com/user-attachments/assets/15ce36b2-6864-4144-b9df-ea66c0fcfa52)

Depending on how many fields you are exporting, you may need to use a higher Instance to run Table Exporter. The UKB guidance recommends using instance mem1_hdd1_v2_x8 or up for large amount of data extraction. The default instance is mem1_ssd1_v2_x4. Change this in the final screen after you click 'Start Analysis' (see screenshot below). Using this instance, they estimate that even if you are exporting >1000 fields from Table Exporter, it should take about 15 minutes and cost around £0.05. A good rule of thumb is to set a timer on your phone or something to check back after 20 minutes and see if the job is done. If it's still running after 20 minutes then it's probably best to terminate the job on Monitor and do something different to avoid racking up costs. Troubleshoot by going through each element of this tutorial and making sure you've done things like specify the entity and change the instance and your variable list is not excessive.

<img width="638" alt="Screenshot 2025-05-08 at 13 33 23" src="https://github.com/user-attachments/assets/f9766df8-cc6e-4eb1-8cbe-f28a8cbd40f4" />


Monitor your progress in the Monitor tab (it will automatically redirect you to this, or access it on the top bar next to the project homepage). Once it is ready, you will be notified via email. To access the file you can click the link in the file or go to your project and navigate to where you are expecting it to be.

Voila, you have extracted data!