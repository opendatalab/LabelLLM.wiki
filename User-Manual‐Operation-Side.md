# Access to the Platform


## 1.1 Login and Register
Enter your username + password to login or register.


<img width="800" alt="007c8e1daac86e140d2a717a8c6b5af" src="https://github.com/opendatalab/LabelLLM/assets/154008929/74fa0eda-92e3-430e-a7d3-6c22b2f47c61">

# Task Management

## 2.1 Labeling task
### 2.1.1 Creating task
#### Step1.Fill in basic information
1. Fill in the task name and description.
2. configure labeling rules: configure how many rounds a question needs to be answered (note: if the same question requires multiple labeling, the same person will be drawn at most once)

<img width="800" alt="35a6967a5f3f8fd62bca08f28aa6aaa" src="https://github.com/opendatalab/LabelLLM/assets/154008929/fbcbb719-4580-481d-894b-943d3aff7a81">

#### Step2. Configure the annotation tool
#### Labeling Configuration
1. You can configure the questions from 3 dimensions, each dimension can be configured as follows:

Dimension | Configurable Question Types | Diagram after Configuration
-- | -- | --
For the whole paragraph / dialog | multiple choice, text questions (input box)<br>multiple choice / text questions configuration instructions:<br>each question can be configured to display the conditions, after the conditions are met the question will appear.<br>Explanation: The question should be filled in completely before configuring the "Condition Settings".<br>Multiple choice questions can be configured as follows:<br>a. Multiple choice/single choice<br>b. Required/optional<br>c. Display conditions<br>Text questions (input box) can be configured as follows:<br>a. Required/optional<br>b. Display conditions<br>c. Whether to expand the preview by default<br>d. Whether to support the upload of attachments (Upload format support as follows: image-png/jpg/jpeg/gif, video-mp4/mov, audio-mp3; single file size not more than 50M)<br>e. Maximum word limit<br>f. Default prompt text | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/64cca2a7-7f24-4552-bc54-8ec278e62cce)
For each reply in the dialog | Sort multiple-choice, text questions (input box) (supports configuring whether the same serial number can be selected repeatedly) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/e7df5a7b-4fcb-4bfe-be99-917f0e64fe54)
For each question in a dialog | multiple choice, text questions (input box) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/bd8e2876-39e7-4485-947c-475bd059fe21)

2. Upload JSON Configuration: The custom dimension supports uploading JSON, refer to [Task Configuration Format](https://github.com/opendatalab/LabelLLM/wiki/%E4%BB%BB%E5%8A%A1%E9%85%8D%E7%BD%AE%E6%A0%BC%) , after the task is configured, we also support downloading the configuration JSON of the task in the task details page.

1 | 2
-- | --
<img width="600" alt="e1a1a6a2da001cec203d22ede855c44" src="https://github.com/opendatalab/LabelLLM/assets/154008929/ff5db596-8e58-4c21-9fcc-9838ef86bd6c"> | <img width="600" alt="5754bc378118a67dff0c30e33bc5245" src="https://github.com/opendatalab/LabelLLM/assets/154008929/905e9907-0ddf-4a0a-8d38-b8d4fb6ce326">

#### Plugin Configuration
_Description: plugin form, support for start-stop, default is off state_.

Dimension | Configurable Plugins | Diagram of the labeled page after configuration
-- | -- | --
For questions in the dialog (message-type: send) | Content Compare (support expanding and putting away the popup box for content compare by shortcut key Alt+3)<img width="600" alt="cc09badbf268b7315ac7d15056d7411" src="https://github.com/opendatalab/LabelLLM/assets/154008929/3b38c103-f348-448f-b7e9-0a502d731d43"> |  <img width="865" alt="ca32b0dd16d86e93b70c28cf78a217d" src="https://github.com/opendatalab/LabelLLM/assets/154008929/763d3061-2b1f-42ad-a175-060b78bf96d5">


#### Layout Configuration

- Description: Layout configurations can be made for conversations (messages), affecting the layout of the annotation page as seen by the annotator. _
Default is 1 column, you can choose to configure it as 2, 3 or 4 columns.

- Description: Multi-column layout logic - one column for each question or reply, arranged horizontally according to the order of uploading, and line feed after exceeding the configured number of columns.

**Example**

<!--StartFragment--><div data-page-id="LmLPda8tjomVzlxZA6Mchexzn1b" data-docx-has-block-data="true"><div>
1-column | 2-column
-- | --
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/f04ffee7-a5a3-4ea8-8f51-b6bb2c960f35) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/5b020d18-6306-4d8b-9992-003c9fa00362)
3 columns | 4 columns
![image](https://github.com/opendatalab/LabelLLM/assets/154008929/a6a29b88-5dcb-4747-ae03-f3544182737a) | ![image](https://github.com/opendatalab/LabelLLM/assets/154008929/fcfaf73f-dd7e-4069-b600-93d063b61572)

### 2.1.2 Assigning task
#### 1. Preview configuration
You can preview the task after uploading data. If the configured tools or uploaded data do not meet the requirements, please modify them before the task starts. Note: The labeling tools configured after the start of the task do not support modification.
#### 2. Export configuration
Support to download the configuration JSON of this task
#### 3. Data upload
Support uploading .jsonl file, single file within 15M. If you don't start the task after uploading, you can clear the data, once you start the task, the data can only be added but not deleted. Please preview the configuration after uploading the data to see if the uploaded data meets the requirements.Jsonl format requirements see [data upload format](https://github.com/opendatalab/LabelLLM/wiki/%E6%95%B0%E6%8D%AE%E4%B8%8A%E4%BC%A0%) E6%A0%BC%E5%BC%8F), support upload pre-labeling.
Note: If the uploaded data contains pre-labeling, the system will load it automatically, and the annotator can check the pre-labeling result and modify it.
#### 4. Task distribution
  - Countdown time for answering questions: the longest time each question stays in the user's hand, and it will be automatically recalled if it is not submitted after the time limit.
  - Execution team: specify which team to audit, only the specified team can see this task, support assigning multiple teams at the same time.
#### 5. Start task
Once the task is started, the assigned execution team can see the labeled task, otherwise it is not visible;
Note: The tool configuration in the task information cannot be modified after the task is started; the "Countdown" in the task distribution cannot be modified after the task is started; if you need to modify the above modules, please update them before the task is started.

1 | 2
-- | --
<img width="600" alt="c5198198bf96fa626237ca427c380a0" src="https://github.com/opendatalab/LabelLLM/assets/154008929/c12fe9d0-73ff-4f68-9bdf-4a44b3dca5b0"> |<img width="600" alt="535d9aaa3b18e32d4ad9dbc6a5b484a" src="https://github.com/opendatalab/LabelLLM/assets/154008929/5b435ae5-35ac-4297-af75-7e49becb8284">

### 2.1.3 Viewing Progress
#### 1. Data upload
Support continuously uploading new data until the end of the task
#### 2. Total questions
The number of questions uploaded * the number of rounds required to be labeled.
#### 3. Number of completed questions
The number of completed questions - the number of unmet questions.
#### 4. Marking Progress
Number of questions to be marked, number of questions in the process of marking, number of questions marked completed, number of questions not meeting the standard (refers to the number of questions manually called back by the operator)
#### 5. Marking details
  1. You can view the number of questions answered, the number of unmet questions, and the rate of unmet questions for users who have actually participated in labeling.
    - The number of unmet questions refers to the number of questions manually called back by the operator.
  2. button "View": view all the results of this person's answers.
  3. button "Call back": you can specify the annotator to call back the questions marked by this annotator, the call back scope: except for the remaining questions that have been judged as "unattained".
  4. button "Create New Task from This": Allows filtering topics annotated by a specific annotator to quickly create a new annotation task, while supporting loading previous annotation results as pre-annotations into the new task.
#### 6. Download
Support downloading annotation results + annotation records (see who annotated each question, when it was annotated, etc.)
#### 7. View questions
2 viewing modes, divided into single-question display mode + source question combination display mode (applicable to a question multiple answers, multiple answers combination view); into the viewing mode, you can view all the questions, you can also specify the scope of the question batch view or only view the questions labeled as problematic questions
#### 8. Statistical analysis
  1. data distribution: support the statistical analysis of multiple-choice questions to see the percentage of each option;
  Note: text questions, sorting questions are not supported; not up to standard (operation hit back to redo) questions are not within the scope of statistics.
  2. Data Screening: 1. single-question labeled results screening: screen out the results of the answer to the question to select a list of options; 2. source multiple results comparison: such as the existence of a question answered multiple times, support for the screening out of multiple answers are the same or there are inconsistencies in the question
  Note: The questions that do not meet the standard (operation back to redo) are not included in the statistics. _

1 | 2
-- | --
<img width="600" alt="1234754efad48f3f6f8e344fb36dd09" src="https://github.com/opendatalab/LabelLLM/assets/154008929/196d4911-fab3-4181-a705-bfcb83e43c40"> | <img width="600" alt="61491ca503c64dcbe94c3543520bfdd" src="https://github.com/opendatalab/LabelLLM/assets/154008929/0d053d08-418c-4075-ae1c-583611dfe058">

# User Management
This module is only visible to Operations Administrators
## 3.1 Execution Team
Description：Management of labeled team, can add new execution team, after adding new team, you can assign tasks (tasks assigned to which team, which team can see the tasks); the system has built-in "Default Team", new registered users join "Default Team" by default, and automatically exit "Default Team" after joining other teams. The system has a built-in "default team", new users will join the "default team" by default, and the "default team" will be exited automatically after joining other teams. _
### Perform team management
#### 1. Add new team
Support to add new executive team.
#### 2. Team member management
  1. View Members: Support to view all team members. 
  2. Remove Member: After removed, this user will not be able to see the tasks assigned to this team, and this user will be added to the "Default Team" automatically.

1 | 2
-- | --
<img width="600" alt="c7f7b4f882bb584eb11f42bb9755a68" src="https://github.com/opendatalab/LabelLLM/assets/154008929/52a9cc36-c1e0-4cfa-bca9-c28b207c0e5d">| <img width="600" alt="7580043acdde35a300a6db8ed5a1845" src="https://github.com/opendatalab/LabelLLM/assets/154008929/91a11fa8-a2c5-45bf-bed5-d98389b5ebcb">

## 3.2 Operations Staff
Description: The management of the background operation members, after adding this user has the right to access the background.
#### operation personnel management:
- View members: support to view all operation members
- Remove members: this user will not be able to log in the background after removal.
- Add member: input user name (premise: this user must have logged in LabelLLM) to add.

1 | 2
-- | --
<img width="600" alt="76fb44ae3d59703b042f93e2a86dd6d" src="https://github.com/opendatalab/LabelLLM/assets/154008929/3f8ae9d4-55ba-4e7f-8eb3-f0e6153f9cca"> | <img width="600" alt="85ebf3427b89fbea813ac7608f59d33" src="https://github.com/opendatalab/LabelLLM/assets/154008929/2272c435-e079-44d0-887f-49671b6ec8bf">
