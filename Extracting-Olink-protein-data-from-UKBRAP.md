# Extracting O-link protein data from the UKBRAP

You may be using bulk data such as proteins measured using the O-link method in the UKBRAP. The extraction for this set is not the same as the Phenotypic data in earlier wikis. 

This is a beginners version for extracting O-link protein data from the UKBRAP. It uses JupyterLab and Spark and is based on [this article](https://github.com/dnanexus/UKB_RAP/blob/main/proteomics/0_extract_phenotype_protein_data.ipynb) from the UKBRAP's example notebooks and other resources like the DNANexus video.

## Step 1: Extract the field names
The field names are currently extracted on Angie's folder on the main page and called olink_fieldnames.txt, olinkfields2.txt and olinkfields3.txt for each of the instances that Olink was measured, and this contains the current field names as of 6th May 2025. More will come with updating UKB datasets, but if you are using the data from the releases before Feb 07 2025 then you can just skip Step 1 and go to Step 2.

Tools > JupyterLab > New JupyterLab > DNA Nexus > Python3 Kernel
Follow [this resource](https://github.com/ALeeOx/Topiwalalab/blob/main/Extract%20O-link%20field%20names.ipynb) for the code if you need to extract O-link field names again.



## Step 2: Table export the O-link data
Tools > Tool library > Table exporter > Run > Rename job name > Select output location > Next > Select appropriate dataset/cohort > Use 'olink_fieldnames.txt' as the 'File containing Field Names' > Options > Rename Output Prefix to your new data.csv file > Start Analysis
