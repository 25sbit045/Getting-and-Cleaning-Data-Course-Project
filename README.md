# Getting and Cleaning Data Course Project

This project uses the UCI HAR Dataset.

## Files
- run_analysis.R: R script that downloads, cleans, and tidies the data
- CodeBook.md: Description of variables and transformations
- tidy_data.txt: Tidy data set created by the script

## How run_analysis.R works
1. Downloads and unzips the UCI HAR Dataset
2. Merges the training and test data sets
3. Extracts only mean() and std() measurements
4. Replaces activity codes with descriptive activity names
5. Cleans variable names to be descriptive
6. Groups data by subject and activity and calculates the average of each variable
7. Writes the result to tidy_data.txt
