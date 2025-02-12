# Welcome to the AI-CourseEvaluations wiki

This wiki shows how to use the SharePoint list with the Logic app to analyze text.  
The list is scanned every 5 minutes by the logic app and is looking for rows with **Status = New**.

## Input data

After importing the lists from the template files, you will have two SharePoint lists: one for Settings and one for inputting data. There are some example data which you may delete if desired.

1. Enter data in the **"Rubrik"** and the **"Free Text - Incomming"** columns.  
    ![Input1](https://github.com/user-attachments/assets/7449eef3-b8f9-4121-a5d3-2366cff5cee3)

1. Set **"Status"** to **"New"**.  
    ![Input2](https://github.com/user-attachments/assets/6e43fb79-4fcf-48c8-8721-da40958ac577)

1. Wait for the result, which should take at most 5 minutes. The page may need to be refreshed manually.  
    ![Result](https://github.com/user-attachments/assets/2c9bea9d-6877-47f2-95ae-4620772fd623)

## Analyze the data

For easier reflection of the data, a View can be created to only show the relevant data and set a filter to show only **Status = Done**.  
![ResultView](https://github.com/user-attachments/assets/6893e3c3-0433-47ba-aa57-26366d848c26)

Here we can see that the first text has a overall sentiment of _**negative**_, and the sentiment score is Positive: 0, Neutral: 0, Negative 1.  
The second text has a overall sentiment of _**positive**_, and the sentiment score is Positive: 0.55, Neutral: 0.43, Negative 0.02.

## Flowchart 

The basic flow is as seen below, if the setting **UseContentSafety** is **Block**:
![image](https://github.com/user-attachments/assets/eceba376-3279-4a56-9098-5d99265b4fba)
