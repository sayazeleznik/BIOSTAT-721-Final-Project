# BIOSTAT-721-Final-Project  

## Project's purpose  
The purpose of this project is to compare the performance of the Asymptotic (Wald), Wilson, and Exact binomial (Clopper-Pearson) interval methods by their coverage probability and average interval width, with the goal of applying the selected method to patient mortality data. 

## Data 
| Variable | Definition | Value | Value Label | 
| :--- | :--- | :--- | :--- | 
| `id` | Unique patient ID | NA | NA | 
| `death` | Mortality | 1, 0 | Died, alive | 
| `sex` | Patient sex | M, F | Male, female |

## File structure  
The repository contains the following files:  
- `.gitignore`
- `BIOSTAT-721-Final-Project.Rproj`: R project
- `Final_Project_R_Markdown.Rmd`: RMarkdown document containing the `simulation()` function, summary tables and figures, and `calculate_wilson()` function
- `Final_Project_R_Markdown.docx`: Final knitted Word report (hiding code)  
- `README.md`: Project overview, data sources, file structure, and instructions for reproducing the analysis
- `mortality_data.csv`: raw data

## How to reproduce  
For this project, I used version 1.3.2 of the tidyr package, 1.2.1 of the dplyr package, version 5.3.0 of the Hmisc package, version 1.4.0 of the gt package, and version 4.0.3 of the ggplot2 package.  
  
To access the files, clone or download this repository from GitHub, open the `BIOSTAT-721-Final-Project` project in RStudio, ensure that the `mortality_data.csv` and `Final_Project_R_Markdown.Rmd` are located in the project directory, install/update any packages that are necessary, open `Final_Project_R_Markdown.Rmd` in RStudio, select "Knit" to generate the Word report.  
  
The analysis will require comparing the three interval methods using the `simulation()` function, generating summary tables and figures using the `gt()` and `ggplot()` functions respectively, selecting the most applicable method, and calculating the final confidence intervals using the `calculate_wilson()` function.

## Author & Date  
Saya Zeleznik. December 6th, 2026. 
