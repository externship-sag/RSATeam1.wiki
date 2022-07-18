# **1. Introduction**
This High Level Design document provides a comprehensive overview of the Resume Screening Application. The document discusses the Application components at the basic level and the interaction between the components to fulfill the provided feature requirements.

# **2. Feature Requirement considered for this Design**
1. Write a java program that can read resume files (pdf/word).
2. Perform search for the following keywords and check the criteria
a. Qualification :Bachelor / Bachelors / B. Sc. / B.E / B.Tech / B Com / B.A / BCA
b. Key skills: Java
c. Years of experience: Minimum 2 years
Expected Output: “Meets eligibility criteria / Does not meet criteria ” for each screening item along with keyword values.

# **3. Design Overview**
To meet the above mentioned Feature Requirements:
* The Application must be able to access the directory path, where all the resume files are stored for the screening process.
* The Application must be able to read the resume files of PDF or Doc types.
* The Application must be able to fetch the criteria information from the config file that has the keywords and the values to perform search operation.
* The Application must perform a search operation into the file data to check the criteria with the provided keywords and the values.
* The Application must list all the resume file names along with the keyword values that meet the defined criteria into an output file and mark the eligible field as “yes”.
* The Application will work with the data folder, that contains config file and resumes.
* > /ResumeScreeningApp/data
* > /ResumeScreeningApp/data/RSAConfig.xml
* > /ResumeScreeningApp/data/resumes/.
* The Application will generate the output into a files namely “Result.csv” under output folder inside the above mentioned data folder: /ResumeScreeningApp/data/output/Result.csv

### Please check the HLD design document for Component and Class Information for the application.

## [RSA_High Level Design (0.4).pdf](https://github.com/externship-sag/RSATeam1/files/9131291/RSA_High.Level.Design.0.4.pdf)

