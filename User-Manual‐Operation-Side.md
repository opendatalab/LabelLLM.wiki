# 1. Access to the Platform
Enter the URL: [ ]
## 1.1 Login and Register
Enter your cell phone number + verification code to login or register.

1 | 2
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/84201450-046e-46b0-9469-0b9db858cac4) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/31d76684-60bb-408d-829b-e9648a2fc82d)

Note: Operation administrator can see all tasks; ordinary operation members can only see tasks they created.
## 2.1 Labeling tasks
## 2.1.1 Creating Tasks
#### Step1.Fill in basic information
1. Fill in the task name and description.
2. Configure labeling rules: configure how many rounds a question needs to be answered (Note: if the same question is required to be labeled multiple times, the same person will be drawn at most once)

![image](https://github.com/opendatalab/LabelLLM/assets/154008929/ffe21bf0-9cab-4846-a300-bdd74bc119b3)

#### Step2.Configure the annotation tool
#### Labeling Configuration
1. You can configure questions from 3 dimensions, and the question types that can be configured in each dimension are as follows:

Dimension | Configurable Question Types | Diagram after Configuration
-- | -- | --
For the whole paragraph / dialog | multiple choice text questions (input box) multiple choice / text questions configuration instructions: each question can be configured to display the conditions, after the conditions are met the question will appear. Explanation: The question should be filled in completely before configuring the "Condition Settings". Multiple choice questions can be configured as follows: a. Multiple choice/single choice; b. Required/optional; c. Display conditions. Text questions (input box) can be configured as follows: a. Required/optional; b. Display conditions; c. Whether to expand the preview by default; d. Whether to support the upload of attachments. Upload format support as follows: image-png/jpg/jpeg/gif, video-mp4/mov, audio-mp3; single file size not more than 50M); e. Maximum word limit; f. Default prompt text | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/64cca2a7-7f24-4552-bc54-8ec278e62cce)
For each reply in the dialog | Sort multiple-choice text questions (input box) (supports configuring whether the same serial number can be selected repeatedly) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/e7df5a7b-4fcb-4bfe-be99-917f0e64fe54)
for each question in a dialog | multiple choice text questions (input box) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/bd8e2876-39e7-4485-947c-475bd059fe21)

2. Upload JSON configuration: The custom dimension supports uploading JSON, please refer to [Task Configuration Format](https://aicarrier.feishu.cn/wiki/V5HCwpnmZiu2gskSmjRc6bXznad?from=from_copylink), and after the task is configured, it also supports downloading the configuration JSON of this task on the task details page. After the task is configured, you can also download the configuration JSON of the task from the task details page.


1 | 2
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/10ea52bb-2740-4401-934d-60502c085f91) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/8c9d079b-baba-4dd1-add7-fa1a08f551ba)

#### Title Plugin Configuration
___ Description: plugin form, support for start-stop, default is off state_.

Dimension | Configurable Plugins | Diagram of the labeled page after configuration
-- | -- | --
For questions in a dialog (message-type: send) | Content Compare (support expanding and putting away the popup box for content compare via shortcut Alt+3) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/b4cfbaf7-f05e-4547-864e-64f30fe661bf)

![image](https://github.com/opendatalab/LabelLLM/assets/154008929/bb03302f-5ce6-468b-aaa0-910446c4b9b8)

#### Layout Configuration
_Description: Layout configurations can be made for conversations (messages), affecting the layout of the annotation page as seen by the annotator. _
Default is 1 column, you can choose to configure it as 2, 3 or 4 columns.
_ Description: Multi-column layout logic - one column for each question or reply, layout horizontally according to the order of uploading, and line feed after exceeding the configured number of columns.
Example
<!--StartFragment--><div data-page-id="LmLPda8tjomVzlxZA6Mchexzn1b" data-docx-has-block-data="true"><div>
1-column | 2-column
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/f04ffee7-a5a3-4ea8-8f51-b6bb2c960f35) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/5b020d18-6306-4d8b-9992-003c9fa00362)
3-column | 4-column
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/a6a29b88-5dcb-4747-ae03-f3544182737a) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/fcfaf73f-dd7e-4069-b600-93d063b61572)

### 2.1.2 Dispatching tasks
#### 1. Preview configuration:
You can preview the task after uploading data, if the configured tools or uploaded data do not meet the requirements please modify them before the task starts. Note: The labeling tools configured after the start of the task do not support modification.
#### 2. Export configuration:
Support to download the configuration JSON of this task
#### 3. Data upload:
Support uploading .jsonl file, single file within 15M. If you don't start the task after uploading, you can clear the data, once you start the task, the data can only be added but not deleted. Please preview the configuration after uploading the data to check whether the uploaded data meets the requirements.Jsonl format requirements see [Data Upload Format](https://aicarrier.feishu.cn/wiki/CuY5w1uzOim8WlkLuX5crFhVnse) , support uploading pre-labeling.
Note: If the uploaded data contains pre-labeling, the system will load it automatically, and the annotator can check the pre-labeling result and modify it.
#### 4. Task distribution:
  - Countdown time for answering questions: the longest time each question stays in the user's hand, and it will be automatically recalled if it is not submitted after the time limit.
  - Execution team: specify which team to audit, only the specified team can see this task, support assigning multiple teams at the same time.
#### 5. Start task:
Once the task is started, the assigned execution team can see this labeled task, otherwise it is not visible;
Note: The tool configuration in the task information cannot be modified after the task is started; the "Countdown" in the task distribution cannot be modified after the task is started; if you need to modify the above modules, please update them before the task is started_.

1 | 2
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/66ca0e52-d981-452b-87e4-5cf84ab0e40f) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/bfea280e-2308-407f-86cf-c63559d987d3)

### 2.1.3 Viewing Progress
#### 1. Data upload:
Continuous uploading of new data is supported until the end of the task
#### 2. Total number of questions:
The number of questions uploaded * the number of rounds required to be labeled.
#### 3. Number of completed questions:
The number of completed questions - the number of unmet questions.
#### 4. Marking Progress:
Number of questions to be marked, number of questions in the process of marking, number of questions marked completed, number of questions not meeting the standard (refers to the number of questions manually called back by the operator)
#### 5. Marking details:
  1. You can view the number of questions answered, the number of unmet questions, and the rate of unmet questions for users who have actually participated in labeling.
    - The number of unmet questions refers to the number of questions manually called back by the operator.
  2. button "View": view all the results of this person's answers
  3. button "Call back": you can specify the annotator to call back the questions marked by this annotator, the call back scope: except for the remaining questions that have been judged as "unattained".
#### 6. Download:
Support downloading annotation results + annotation records (see who annotated each question, when it was annotated, etc.)
#### 7. View questions:
2 viewing modes, divided into single-question display mode + source question combination display mode (applicable to a question multiple answers, multiple answers combination view); into the viewing mode, you can view all the questions, you can also specify the scope of the question batch view or only view the questions labeled as problematic questions
#### 8. Statistical analysis:
  1. data distribution: support the statistical analysis of multiple-choice questions to see the percentage of each option;
  Note: text questions, sorting questions are not supported; not up to standard (operation hit back to redo) questions are not within the scope of statistics.
  2. Data Screening: 1. single-question labeled results screening: screening out the results of the answer to the question to select a list of options; 2. source multiple results comparison: if there is a question answered multiple times, support for the screening out of multiple answers are the same or there is an inconsistency in the question
  Note: The questions that do not meet the standard (operation back to redo) are not included in the statistics. _
*** Translated with www.DeepL.com/Translator (free version) ***

1 | 2
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/fe3fd1bd-e06d-4dd0-9aca-341ca7d20f6f) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/f77e5d4f-68cd-480d-8281-93e597da0ee2)

# 3. User management
This module is only visible to operations administrators
## 3.1 Executive Team
Description：Management of the labeled team, you can add a new executive team, after adding a new team, you can assign tasks (which team can see the tasks if the tasks are assigned to which team); the system has a built-in "Default Team", the default team is added to the newly registered user, and the user will be automatically exited from the "Default Team" after joining other teams. The system has a built-in "default team", new users will join the "default team" by default, and the "default team" will be exited automatically after joining other teams. _
### Perform team management.  1:
#### 1. Add new team:
Support to add new executive team.
#### 2. Team member management. 1:
  1. View Members: Support to view all team members. 2. Modify Role: Support to modify member's role.
  2. Modify Role: Support to modify member's role, super administrator, administrator, and general member.
  3. Remove members: after removal, this user will no longer be able to see the tasks assigned to this team, and this user will be automatically added to the "Default Team".
  4. Invite members: send a link to the user, and the user clicks to join the team. Note: A user can only be on one team at a time.

1 | 2
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/328df5cd-6b43-4feb-a6e0-165dbd223a6d) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/a69105de-4ea0-4a07-a022-42a1235bf25d)

## 3.2 Operation members
__ Description: Management of background operation members, add this user to have access to the background_.
#### operation personnel management:
- View members: support to view all operation members
- Remove members: this user will not be able to log in the background after removal.
- Modify Role: Modify the role of this user, there are 2 kinds: administrator, ordinary member.
- Add member: input user name (premise: this user must have logged in LLM labeling platform) can be added.

1 | 2
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/e8d93747-5bc2-4eac-adb4-e883fede0da1) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/8edeb003-dd39-4e2f-987d-96f44a6832de)



