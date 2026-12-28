# CodeBook

## Variables
- subject: ID of the subject, 1 to 30
- activity: WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING
- Other variables: Mean and standard deviation measurements from accelerometer and gyroscope signals, averaged for each subject and activity.

## Data
The data comes from the UCI HAR Dataset, collected from accelerometers and gyroscopes in smartphones worn by 30 subjects performing six activities.

## Transformations
Training and test data were merged. Only mean() and std() measurements were kept. Activity codes were replaced with descriptive names. Variable names were cleaned to be descriptive. Data was grouped by subject and activity and the average of each variable was calculated to create the tidy data set.
