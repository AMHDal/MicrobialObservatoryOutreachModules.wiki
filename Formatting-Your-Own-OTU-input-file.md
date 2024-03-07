Formatting Your Own OTU input file

## File Type:
 The OTU input file (mosom_ex_otu_input.csv) is a Comma-Separated Values (CSV) file. For the purposes of NGS analysis, the csv file should contain numerical data representing the presence, absence, or count of various OTUs in each sample. 

## Entering data: 
For each sample row, input the numeric data corresponding to each OTU. This data could represent counts, presence (1), or absence (0) of the OTUs.
Ensure all entries in the OTU columns are numerical. Do not input text or characters in these fields.
# Formatting Your Own OTU input file


## First Column - Sample ID:
 This should be a unique identifier for each sample. Label this column as Sample ID or a similar term.
Example: Sample_1, Sample_2, etc.
![image](https://github.com/AMHDal/MicrobialObservatoryOutreachModules/assets/156544423/9a5c2150-ebaf-439e-a13a-d173e1a90280)

## Subsequent Columns - OTUs:
 Label each of the following columns with a unique OTU identifier. These should be numerical and can be formatted as OTU_1, OTU_2, OTU_3, and so on, up to the number of OTUs in your study.
Example: If your dataset has 1042 OTUs, you will label these from OTU_1 to OTU_1042.

## Saving the File:
* Once you have entered all the data, save the file in a .csv format.
* Naming convention can be [YourStudyName]_OTU_Input.csv.
* Note that this file can also be saved in the .txt format
![Screen Recording 2024-03-07 at 9 25 51 AM](https://github.com/AMHDal/MicrobialObservatoryOutreachModules/assets/156544423/180bf24d-96ca-4940-8e8f-da6485324539)

