# Data Description
The [file] csv contains a list of secondary and post-secondary schools along with their identifying code. The following columns are included.

- Secondary School Code	(CEEB, need to add this field under Account)
- School Name	
- Address Line #1	
- Address Line #2	
- Domestic Address #3	
- City	
- State	
- ZIP	
- Foreign Address #3	
- Country Name	
- Website (currently empty)
- Phone (currently empty)

_Future_: add other fields that are on institution's data wish list

# Import Process
1. Download the csv file by using the download button [here](https://github.com/SFDO-Community-Sprints/education-summit-projects-2022/blob/main/WordwideEducationInstitutionAddresses.csv). Refer to the upload date for a rough estimate of the data's age.
2. Educational Institution data in EDA is stored in the Account object in the "Educational Institution" record type. As the list is currently below 50k, following the data import process described on Trailhead should work to import the data: [Trailhead - Importing Data](https://trailhead.salesforce.com/en/content/learn/modules/lex_implementation_data_management/lex_implementation_data_import)