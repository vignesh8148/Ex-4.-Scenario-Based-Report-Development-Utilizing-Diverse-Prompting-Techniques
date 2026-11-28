# Ex-4.-Scenario-Based-Report-Development-Utilizing-Diverse-Prompting-Techniques
Objective: The goal of this experiment is to design and develop an AI-powered chatbot that can handle customer inquiries, provide support, and improve customer experience in a retail environment. Create prompts using various AI prompting techniques to guide your experiment, data collection, analysis, and report creation.

## Aim: 

To design and develop an AI-powered student assistance chatbot using different prompt engineering techniques. The experiment aims to improve student support by providing accurate information, clear communication, and quick responses to academic enquiries.

## Algorithm: 
 1.Identify the student assistance scenario and common student queries.
 
 
 2.Define the chatbot's role, responsibilities, and communication style.
 
 3.Prepare sample questions related to courses, exams, attendance, and assignments.
 
 4.Create prompts using role-based, zero-shot, few-shot, contextual, tabular, and step-by-step techniques.
 
 5.Submit each prompt to an AI model.
 
 6.Collect and review the generated responses.
 
 7.Check the accuracy, clarity, and relevance of the answers.
 
 8.Identify questions that require additional information.
 
 9.Refer complex issues to college staff.
 
 10.Record the output and result.
 
## Prompt:
 ### 1. Role-Based Prompting

**Prompt:** Act as a friendly college student assistance chatbot. Help students with course details, exam schedules, attendance, assignments, and general academic questions. Give simple and polite answers. Ask for clarification when information is missing. Do not provide unverified information. Refer complicated issues to college staff.

**Purpose:** Defines the chatbot's role and responsibilities.

### 2. Straightforward (Zero-Shot) Prompting

**Prompt:** A student asks, "How can I prepare for my semester examination?" Provide five simple study tips.

**Purpose:** Gives a direct instruction without examples.

### 3. Few-Shot Prompting

**Prompt:** Respond to student questions by following these examples

**Example 1**

 Student: "How can I improve my attendance?"
 
 Chatbot: "Attend classes regularly and keep track of your attendance percentage." 
 
 **Example 2**
 
 Student: "How can I submit my assignment?"
 
 Chatbot: "Complete your assignment and upload it through the college's authorised submission portal before the deadline."
 
 **Now respond to this query:**
 
**Purpose:** Provides examples to guide the chatbot's response style.

### 4. Contextual / Preceding-Question Prompting

**Prompt:** What details should a student know before registering for a course? A student wants to select a new subject. Explain what information the chatbot should ask before guiding the student.

**Purpose:** Provides background information before the main question.

### 5. Tabular Format Prompting

**Prompt:** Prepare a table showing common student problems, required information, suggested chatbot responses, and when the issue should be referred to college staff.

**Purpose:** Organises student information in a clear table.

### 6. Step-by-Step Task Prompting

**Prompt:** A student asks about an upcoming examination. Organise the chatbot's response into these steps: 

(1) Greet the student politely

(2)Ask for the subject name

(3) Ask for the semester details

(4)Explain how to check the official exam timetable

(5)Refer the student to the examination department if further clarification is needed.Use simple language and do not invent examination dates.

**Purpose:** Divides the response into simple steps.

## Output

The following sample outputs illustrate the expected behaviour of the
retail chatbot.

### Output 1: Examination Preparation

**Student:** How can I prepare for my semester examination?

**Chatbot:** "You can prepare for your semester examination by following these tips:

 1. Prepare a daily study timetable.

 2. Revise important topics.

 3. Practise previous question papers.

### Output 2 : Practical Examination

**Student:** How can I prepare for my practical examination?

**Chatbot:** To prepare for your practical examination, follow these steps:Practise all important experiments.

1.Understand the procedure.

2.Learn the required programs or calculations.

3.Revise the practical record.

4.Practise explaining the results."

### Output 3: Attendance Enquiry

**Student:** How can I check my attendance?

**Chatbot:** "You can check your attendance through the college student portal. Log in using your authorised account and open the attendance section. If the details are incorrect or unavailable, contact your class tutor."

### Output 4: Student Support Table

| Student Issue | Information Required | Chatbot Response | Escalation |
|---|---|---|---|
| Attendance | Student details | Guide to attendance portal | Incorrect records |
| Exam schedule | Subject and semester | Guide to exam timetable | Missing details |
| Assignment | Subject name | Explain submission process | Submission problems |
| Course selection | Course details | Explain course options | Approval required |
| Fee payment | Payment reference | Guide to payment status | Payment failure |

### Output 5:Handling an Unclear Query

**Student:** I have a problem with my studies.

**Chatbot:** "I'm happy to help you. Could you please explain your problem? Is it related to assignments, examinations, attendance, or subjects? I will guide you accordingly."

## Analysis

| Student Issue | Information Required | Chatbot Response | Escalation |
|---|---|---|---|
| Attendance | Student details | Guide to attendance portal | Incorrect records |
| Exam schedule | Subject and semester | Guide to exam timetable | Missing details |
| Assignment | Subject name | Explain submission process | Submission problems |
| Course selection | Course details | Explain course options | Approval required |
| Fee payment | Payment reference | Guide to payment status | Payment failure |

Different prompting techniques help the student assistance chatbot perform different tasks. Role-based prompting defines its behaviour, zero-shot prompting answers direct questions, few-shot prompting follows examples, contextual prompting improves understanding, tabular prompting organises information, and step-by-step prompting provides systematic guidance.

## Result
Thus, an AI-powered Student Assistance Chatbot was designed using diverse prompt engineering techniques. It successfully demonstrated how to handle student enquiries related to examinations, attendance, assignments, and courses. The experiment shows that effective prompting improves response accuracy, clarity, and student satisfaction while providing reliable academic support.

