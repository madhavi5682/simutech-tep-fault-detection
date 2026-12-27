# Week 4 Final Task: The AI Control Room

You are the engineer on duty at the Tennessee Eastman plant. Build a fault detector with what you learnt in Weeks 1 to 4, launch it in the control room, watch it run live, and make it better.

## How to start
Open [Final_Task_AI_Control_Room.ipynb](Final_Task_AI_Control_Room.ipynb) and click the Open in Colab button at the top. Then select File > Save a copy in Drive. The control room is built into the notebook, so there is nothing to install.

| Section | What you do |
|---|---|
| 0. Open the control room | given, just run it |
| 1. Your first detector | see how a function becomes a detector |
| 2. Version 1 | a control chart detector |
| 3. Version 2 | a PCA detector with T² and SPE |
| 4. Version 3 | your own trained ML model |
| 5. Your champion | your best detector on levels 2 and 3 |
| 6. Explain your detector | three short written answers |
| Bonus | kNN by hand |
| Final level | the mystery plant, on demo day |

## Score
Faults caught % − false alarms % − 1 point for every 15 minutes of delay (10 points at most), never below 0. Bronze from 40, Silver from 60, Gold from 80.

## Rules
- Work individually. You may discuss ideas, but write your own code.
- Train only on the data from `load_normal()`, `load_more_normal()` and `load_fault(n)`.
- Do not use row numbers in your detector.

**Deadline:** 5 January 2027

### Submission
Restart and run all, download the notebook, name it `FinalTask_YourName.ipynb`, and submit it at [https://forms.gle/ANeujg5Fk3vJMxMu7](https://forms.gle/ANeujg5Fk3vJMxMu7)
