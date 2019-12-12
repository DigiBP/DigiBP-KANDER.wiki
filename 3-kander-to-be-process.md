![1](https://user-images.githubusercontent.com/55824459/69340700-5925c100-0c68-11ea-8d8f-6624baf15645.PNG)
***
## To Be Process
The HRM will execute the future preboarding process as follows: 
![2_2](https://user-images.githubusercontent.com/55824459/70394186-bb195100-19f2-11ea-8e66-b6f3b488f1de.png) <br/>

As well as in the as is process the different tasks are allocated to different departments/roles. 
The department/roles defined in the as is process stay the same in the to be process, namely:

* Candidate/New Employee 
* HRM
* IT
* Department hiring new employee

The process is divided into four different parts.
In each of these parts there is a short overview of the digital optimizations described in the beginning. After the overview a further detailed explanation of each task is following.  

### Part 1/4
EXPLAIN DIGITAL CHANGES BEFOREHAND!
At the beginning of the process the HRM gets an overview with the data already collected. 
![Bild2](https://user-images.githubusercontent.com/55824459/70394262-c456ed80-19f3-11ea-8c8e-89fabf4ff43a.png)<br/>

![Bild3](https://user-images.githubusercontent.com/55824459/70394269-d3d63680-19f3-11ea-902e-17a64b57a615.png)<br/>
The start-form with its pre-filled (default) values represents the information that was already collected during the application-process. <br/>
Some of these fields are restricted as read-only because we already set up a private mail address of our virtual new employee (ramona.borer89@gmail.com) which is why the example works best if this information is used (The model also works with another name / mail address if you have access to this mail address). The start date is restricted because the calendar for setting up is a mock-up excel containing only bookings for this day.<br/>

New employee dossier before: <br/>
![2_3](https://user-images.githubusercontent.com/55824459/70394276-ed777e00-19f3-11ea-85ce-7f12a066c64f.png) <br/>

1. Store basic candidate info<br/>
![Bild4](https://user-images.githubusercontent.com/55824459/70394286-1435b480-19f4-11ea-9fca-5ffe5bfd8caa.png) <br/>
POST the info of the input form to the webhook and update the second row of the ‘New Employee Dossier’
(Name, Surname, Address, Country of Residence, Phone Number, Mail Address, Position) + Process instance Id (needed to identify process when sending http-messages back to it).

New employee dossier after information is filled in: <br/>
![2_4](https://user-images.githubusercontent.com/55824459/70394298-42b38f80-19f4-11ea-8310-93150e53ccc6.png)<br/>

2. Request Candidate Info <br/>
![Bild5](https://user-images.githubusercontent.com/55824459/70394312-624ab800-19f4-11ea-8685-6ac65f692cbb.png)<br/>
POST the Name, Surname and Mail Address to the webhook, use this information to send a mail to the candidate containing the link to the chatbot. <br/>

Mail to candidate:<br/>
![2_5](https://user-images.githubusercontent.com/55824459/70394326-7e4e5980-19f4-11ea-8887-777cbba9eca0.png)<br/> 

Chatbot<br/>
![chatbotconversation](https://user-images.githubusercontent.com/55528987/70708966-104bb000-1cdc-11ea-9231-b506d5b66d08.gif) <br/>
The chatbot first asks for the Name and Mail Address of the candidate to confirm the identity.
It also asks for date of birth, nationality, gender, marital status, number of kids, social security number (AHV), bank, IBAN.<br/>

3. Save Chatbot data<br/>
![Bild6](https://user-images.githubusercontent.com/55824459/70394345-ad64cb00-19f4-11ea-8834-747ce574d436.png)<br/>
The data collected from the chatbot is posted directly to the webhook. The service first checks if the Name and Mail Address correspond to the ones from the basic candidate info. If this is true, the other columns of the New Employee Dossier are updated in the same row as before with the data collected from the chatbot.<br/>
Then the scenario sends a http-request (message) back to the camunda process (identified by process instance id) containing ‘IdentityConfirmed’=True or ‘IdentityConfirmed’=False  if False: also entered mail&name and core data mail&name is returned (for user task form).

New Employee Dossier <br/>
![2_6](https://user-images.githubusercontent.com/55824459/70394359-c9686c80-19f4-11ea-93aa-b405ea0026d3.png)<br/>

Manual correction of input data <br/>
![2_18](https://user-images.githubusercontent.com/55824459/70394369-dc7b3c80-19f4-11ea-803e-528251d9d7a6.png) <br/>
User has to compare the entered mail address and name to the core data. If they are similar, the user can confirm the identity of the candidate manually by confirming with true.  the process goes on normally (to both decision tables).
If he answers with ‘False’: another user task is called (called restart process) <br/>

Restart Process <br/>
![2-19](https://user-images.githubusercontent.com/55824459/70394384-ee5cdf80-19f4-11ea-9e32-087242e3d901.png) <br/>
If completely wrong mail address: identity cannot be confirmed  process needs to be restarted (by confirming this task, the process will be discarded, and to collect new input data a new instance needs to be started). <br/>

### Part 2/4
![Bild9](https://user-images.githubusercontent.com/55824459/70394421-4f84b300-19f5-11ea-80e6-f5c9aa4da237.png) <br/>
<br/>
Decision Table: <br/>
![Bild10](https://user-images.githubusercontent.com/55824459/70394434-793dda00-19f5-11ea-980d-b2f47f7f7c43.png) <br/>

4. Set-up logins <br/>
![Bild11](https://user-images.githubusercontent.com/55824459/70394441-8ce94080-19f5-11ea-8dc0-b151c3e759a3.png) <br/>
The Name, Surname of the New Employee and the results of the decision table are posted to the service (if CRM, ERP, Mail, Server, CAD Software, Microsoft Office, Adobe Acrobat are True or False respectively). The service adds this information to the 2nd row of file Software and Tools. <br/> Afterwards a new company mail-address is generated for the new employee (name.surname@kander.com). Then for every needed software or tool (marked by true) the mail address is added as login to row 3rd row and a password is generated and added to the 4th row.
The data of this file represents generated logins and preset passwords for every service / software for the new employee. <br/>

Software and tools <br/>
* before
![2_7](https://user-images.githubusercontent.com/55824459/70394463-b2764a00-19f5-11ea-88a4-53612f4ab777.png) <br/>
* after
![2_8](https://user-images.githubusercontent.com/55824459/70394472-c326c000-19f5-11ea-97ef-e4b85d870d53.png) <br/>

Set up Key Card <br/>
![Bild12](https://user-images.githubusercontent.com/55824459/70394481-d5a0f980-19f5-11ea-8e68-20b5a1562baa.png) <br/>
In the User Task ‘Set up Key Card’ the user gets read-only information needed to create the key card. <br/>

Allocate Equipment <br/>
![Bild13](https://user-images.githubusercontent.com/55824459/70394500-fa956c80-19f5-11ea-9479-c4ed200aa63f.png) <br/>
In the User Task ‘Allocate equipment’ the user gets readonly information needed to allocate the correct equipment. <br/>

Set up Hardware and Software  <br/>
![Bild14](https://user-images.githubusercontent.com/55824459/70394504-0f720000-19f6-11ea-8e5c-e95580cad8b8.png) <br/>

In the User Task ‘Set up Hardware and Software’ the user gets read-only information needed to know which software he needs to install on the new employee’s hardware. <br/>

### Part 3/4
![Bild16](https://user-images.githubusercontent.com/55824459/70394513-27498400-19f6-11ea-9857-1d4bf56479cf.png)

Decision Table <br/>
![Bild17](https://user-images.githubusercontent.com/55824459/70394518-3af4ea80-19f6-11ea-9985-f020902baa03.png) <br/>

5. Schedule Onboarding Modules <br/>
![Bild18](https://user-images.githubusercontent.com/55824459/70394530-49db9d00-19f6-11ea-9983-cb8513d4ab6c.png) <br/>
The results of the decision table are posted to the service (if Welcome, Company Tour and Workplace Obtainment, Security Training or IT Introduction True respectively). The service adds this information to the 2nd row of file Onboarding Schedule (sheet = events to set). Then a loop is started. This loop iterates over previously stored schedules of the persons responsible for the different onboarding modules (sheets = CEO, Head of HR, Security Manager, Head of IT). <br/> If a module needs to be scheduled it will check if the responsible person has time (is ‘free’ in its schedule) and if so add the module in the responsible persons sheet and add the date and time of this meeting in the sheet ‘Scheduled Events’ and in the sheet ‘events to set’ the module is set to False. <br/>

Onboarding Schedule before: <br/>
Sheet: Scheduled Events: <br/>
![2_9](https://user-images.githubusercontent.com/55824459/70394573-a2129f00-19f6-11ea-9f18-4116ce2478a5.png) <br/>
Sheet: Events to set: <br/>
![2_10](https://user-images.githubusercontent.com/55824459/70394574-a939ad00-19f6-11ea-9e54-4b159e4fef39.png) <br/>
Sheet: Calendar <br/>
![2_11](https://user-images.githubusercontent.com/55824459/70394590-d7b78800-19f6-11ea-8d1a-781dbd99312b.png) <br/>
Sheet: Events to set: <br/>
![2_12](https://user-images.githubusercontent.com/55824459/70394597-eb62ee80-19f6-11ea-9a89-ff0d68cd8f61.png) <br/>

Onboarding Schedule after:
Sheet: Scheduled events: <br/>
![2_13](https://user-images.githubusercontent.com/55824459/70394655-5dd3ce80-19f7-11ea-8240-ce1bf8129710.png) <br/>
Sheet: Events to set: <br/>
![2_14](https://user-images.githubusercontent.com/55824459/70394656-5f9d9200-19f7-11ea-805b-e5c4628d1dee.png) <br/>
Sheet: Calendar: <br/>
![2_15](https://user-images.githubusercontent.com/55824459/70394657-61675580-19f7-11ea-82a0-1b002ee119b1.png) <br/>

6. Get Onboarding Schedule <br/>
![Bild19](https://user-images.githubusercontent.com/55528987/70710156-e21b9f80-1cde-11ea-97cd-029b4baf9974.png) <br/>
This service outputs the dates and times of the scheduled onboarding modules from the excel file Onboarding Schedule (sheet = scheduled events). In the beginning it waits a few seconds to make sure that the excel file is already updated. <br/>

7. Send Onboarding Schedule <br/>
![Bild20](https://user-images.githubusercontent.com/55824459/70394699-b3a87680-19f7-11ea-86ec-d5742c7ac409.png) <br/>
The Name, Surname, Mail Address as well as the dates and times of the scheduled onboarding modules are posted to the service. The service then constructs a mail to send to the new employee containing the onboarding schedule. This is done by composing strings of the date, time of a module and additional information (who is responsible for the meeting) depending on if the module is happening or not. Finally, one single mail containing the dates of all modules will be sent to the candidate and copies will be sent to the responsible employees.<br/>

Mail Onboarding Schedule to Candidate: <br/>
![2_16](https://user-images.githubusercontent.com/55528987/70710447-80a80080-1cdf-11ea-8f91-1bcf56ad02a0.png) <br/>

8. Send Validation Documents <br/>
![Bild21](https://user-images.githubusercontent.com/55824459/70394718-e2bee800-19f7-11ea-8103-07fb58e14b15.png) <br/>
The Name and Surname of the New Employee are posted to the service. The service then sends a mail to the department head (kander.HeadDep@gmail.com) containing the name of the new employee and all needed files for the candidate to get started (Kander General Information, Kander NDA, Software and Tools=all logins for the employee to get started, New Employee Dossier=Info for department head) <br/>

Mail validation Documents to Head of the Department: <br/>
![2_17](https://user-images.githubusercontent.com/55824459/70394732-fff3b680-19f7-11ea-9491-03147ae35f2f.png) <br/>

**Validation Documents**
* [kander general information.pdf](https://github.com/DigiBP/DigiBP-KANDER/files/3937120/kander.general.information.pdf)
* [kander NDA.pdf](https://github.com/DigiBP/DigiBP-KANDER/files/3937128/kander.NDA.pdf)

### Part 4/4
![Bild23](https://user-images.githubusercontent.com/55824459/70394746-1e59b200-19f8-11ea-813e-65a677694bb4.png) <br/>

Set-up Workplace <br/>
![Bild24](https://user-images.githubusercontent.com/55824459/70394751-2e719180-19f8-11ea-961b-4e88971af458.png) <br/>
In the User Task ‘Set up Workplace’ the user gets read-only instructions needed to set up the workplace correctly (what to do with the equipment and validation documents).

