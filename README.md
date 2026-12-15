# Morales_FinalProj
This will be a project based on my grad reasearch which is a continuation of 
fenceless pastures from data sets from February 2026
Project Description

The purpose of this project is to analyze cattle behavior using data collected from Halter collars at the Santa Rita Experimental Range. The analysis focuses on grazing patterns, behavioral activity throughout the day, and differences among individual cattle and herds.

This project applies the skills learned throughout the Data Wrangling course while developing a reproducible workflow that can be applied to future graduate research involving cattle behavior, virtual fencing, and rangeland management.

Research Questions

How does cattle behavior vary throughout the day?

Are there differences in grazing activity among herds?

How does grazing activity vary among individual cattle?

How do behavioral patterns change throughout the monitoring period?

Data

The data were collected using Halter collars between February 19 and March 26, 2026, at the Santa Rita Experimental Range.

The original dataset contains approximately 1.6 million observations from 102 cattle across three herds. The data were previously collected as part of ongoing research and were not collected personally for this project.

The dataset is stored in a compressed CSV format to reduce file size. Access and distribution of the original data are subject to permission from the research team.

Required Software and Packages

R version 4.6.1

RStudio

Quarto

tidyverse

lubridate

The tidyverse package includes dplyr, ggplot2, tidyr, readr, stringr, purrr, tibble, and forcats.

Repository Organization

data/ – Cattle behavior dataset.

FinalProject.qmd – Complete analysis, code, explanations, and results.

README.md – Project description and reproduction instructions.

The analysis also generates figures and summary tables.

Reproducing the Analysis

Clone or download this GitHub repository.

Open the R Project in RStudio.

Obtain authorized access to the cattle behavior dataset.

Place cattle_behavior.csv.gz in the data folder.

Install the required R packages if they are not already installed.

Open FinalProject.qmd.

Render the entire Quarto document to reproduce the analysis, figures, and summary tables.

Required packages can be installed using:

install.packages(c("tidyverse", "lubridate"))

Course Material Applied

This project incorporates several concepts covered throughout the semester, including:

Data tables and pipes

Data cleaning and filtering

Joining datasets

Data visualization

Tidy data

Dates and times

String manipulation

Functions

Iteration

Conditional statements

Reproducible science and version control

Future Applications

The methods developed throughout this project can be applied to future graduate research examining cattle behavior, grazing distribution, animal welfare, and virtual fencing. Additional environmental variables, such as temperature and forage availability, could be incorporated into future analyses to better understand cattle grazing patterns.

Acknowledgments

I would like to acknowledge the research team responsible for collecting the Halter data at the Santa Rita Experimental Range and the instructors of the Data Wrangling course for providing the tools and knowledge necessary to complete this project.
