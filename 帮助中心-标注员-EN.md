# 1. Access Platform
Enter URL：【】
## 1.1 Login and Register
Enter your cell phone number + verification code to login or register

![image](https://github.com/opendatalab/LabelLLM/assets/154008929/1950490d-217a-4802-8092-5a440a59daef)

# 2. Operate
## 2.1 Task of Labeling
#### 1. Select a task:
Select a task with >0 questions left to answer; closed tasks (labeled "Closed") do not support answering; you can see the number of questions you have answered for this task on the task card.
#### 2. Labeled tasks:
Answer according to the requirements of the task

Field | Description
-- | --
Check the box "This question has problems and cannot be answered" | If you find that this question has problems and cannot be answered, you can check the box "This question has problems and cannot be answered" and click "Submit". If you find a question that you cannot answer, you can check the box that says "This question has a question that cannot be answered" and then click "Submit".
Countdown | Each question has a maximum time to answer, if you have not finished submitting the answer when the time is up, the current question will be automatically recalled and the entered content will not be saved.
Button "Exit" | If you need to stop answering, you can click "Exit" to exit the marking page, the current question will be automatically recalled, and the entered content will not be saved.
Button "Skip" | If you don't know how to answer this question, you can click "Skip" to skip this question and go to the next one.
Button "Submit" | Only click if you have filled in all the required fields or checked the "This question has problems and cannot be answered" box.

1 | 2
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/3fcfc098-20a4-48f9-b725-41b3b9c7a887) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/53c89433-1c73-443e-b4c8-fb375ab35df3)

# 3. Personnel Management
This module is only visible to super admins + administrators (the super admins of the team are configured by the operation in the background), ordinary members are not visible
#### Team Management:
- View members: support to view all team members
- Modify Role: Support to modify member's role, can change administrator to ordinary member/ordinary member to administrator.
- Remove members: after removal, this user will not be able to see the tasks assigned to this team.
- Invite members: send a link to the user, the user can click to join the team. Note: A user can only be in one team at the same time.

![image](https://github.com/opendatalab/LabelLLM/assets/154008929/8582b323-7137-4253-8fee-2dc06c54ca6a)

