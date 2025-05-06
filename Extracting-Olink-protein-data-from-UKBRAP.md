# Extracting O-link protein data from the UKBRAP

You may be using bulk data such as proteins measured using the O-link method in the UKBRAP. The extraction for this set is not the same as the Phenotypic data in earlier wikis because O-link data is in a different entity.

If you are using Olink data from the 7th Feb 2025 data download, skip all this and just go to Project > Angie > Olinkdata and the .csv files there are the Olink data from Baseline, Instance 2 and Instance 3 respectively. Olinkfields0, 2 and 3 are the field names for each file.

If there has been a new download, follow the steps below to extract Olink data:

## Step 1: Extract the field names
The field names are currently extracted on Angie's folder on the main page and called olink_fieldnames.txt, olinkfields2.txt and olinkfields3.txt for each of the instances that Olink was measured, and this contains the current field names as of 6th May 2025.

To do this with Python [This method uses JupyterLab and Spark and is based on [this article](https://github.com/dnanexus/UKB_RAP/blob/main/proteomics/0_extract_phenotype_protein_data.ipynb) from the UKBRAP's example notebooks and other resources like the DNANexus video.]:

Tools > JupyterLab > New JupyterLab > DNA Nexus > Python3 Kernel
Follow [this resource](https://github.com/ALeeOx/Topiwalalab/blob/main/Extract%20O-link%20field%20names.ipynb) for the code if you need to extract O-link field names again.

To do this with RStudio:
Go to terminal first and download the data dictionary:
`dx download data_dictionary_2025feb.csv`

Go back to the Console and load packages:

`library(data.table)
library(dplyr)`

Read the data dictionary as a data frame:

`df1<-as.data.frame(fread("data_dictionary_2025feb.csv"))`

Pull rows that contain 'olink_instance_0' in the 'entity' column of df2

`df2 <- df1[grep("olink_instance_0", df1$entity), ]`

Write df2$name values into a .txt file, each value on a new line. Keep the eid field.

`writeLines(df2$name, "olinkfields0.txt")`

## Step 2: Table export the O-link data
Tools > Tool library > Table exporter > Run > Rename job name > Select output location > Next > Select appropriate dataset/cohort > Use 'olink_fieldnames.txt' as the 'File containing Field Names' > Options > Rename Output Prefix to your new data.csv file > Entity > Enter olink_instance_0 or olink_instance_2 or olink_instance_3 depending on what you are doing > Start Analysis