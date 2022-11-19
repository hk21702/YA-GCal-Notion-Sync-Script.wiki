## _____ is expected to be _____

![Example of error type. Calendar ID is expected to be Rich Text](https://user-images.githubusercontent.com/74798798/202646373-bcb0ce11-c58b-410a-9467-7f3851490c40.png)

This error is most commonly caused by the database being setup incorrectly. The name of your column is correct, but the data type for that column was incorrectly set. Pay attention to the error message for information about what column is causing issues, and the data type that is expected for that column.

An alternative/confounding cause for this error is caused by improper modification of the expected column names in main.js. Make sure that if you modify the names associated with the columns, that the column still has the correct data type as indicated by the setup instructions. Match the name of the constant in the script, to the data type of the [instructions](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/wiki/Setup-Instructions#database). Then make sure that the assigned value to that constant in the script is the name of a column with a matching data type!