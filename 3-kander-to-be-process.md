![1](https://user-images.githubusercontent.com/55824459/69340700-5925c100-0c68-11ea-8d8f-6624baf15645.PNG)
***
## To Be Process
The to be process is as follows: 
![2_2](https://user-images.githubusercontent.com/55824459/70394186-bb195100-19f2-11ea-8e66-b6f3b488f1de.png)

![Bild2](https://user-images.githubusercontent.com/55824459/70394262-c456ed80-19f3-11ea-8c8e-89fabf4ff43a.png)

![Bild3](https://user-images.githubusercontent.com/55824459/70394269-d3d63680-19f3-11ea-902e-17a64b57a615.png)
The start-form with its pre-filled (default) values represents the information that was already collected during the application-process.
Some of these fields are restricted as read-only because we already set up a private mail address of our virtual new employee (ramona.borer89@gmail.com) which is why the example works best if this information is used (The model also works with another name / mail address if you have access to this mail address). The start date is restricted because the calendar for setting up is a mock-up excel containing only bookings for this day.

New employee dossier before:
![2_3](https://user-images.githubusercontent.com/55824459/70394276-ed777e00-19f3-11ea-85ce-7f12a066c64f.png)

1. Store basic candidate info
![Bild4](https://user-images.githubusercontent.com/55824459/70394286-1435b480-19f4-11ea-9fca-5ffe5bfd8caa.png)
POST the info of the input form to the webhook and update the second row of the ‘New Employee Dossier’
(Name, Surname, Address, Country of Residence, Phone Number, Mail Address, Position) + Process instance Id (needed to identify process when sending http-messages back to it).

New employee dossier after information is filled in: 
![2_4](https://user-images.githubusercontent.com/55824459/70394298-42b38f80-19f4-11ea-8310-93150e53ccc6.png)

2. Request Candidate Info 
![Bild5](https://user-images.githubusercontent.com/55824459/70394312-624ab800-19f4-11ea-8685-6ac65f692cbb.png)
POST the Name, Surname and Mail Address to the webhook, use this information to send a mail to the candidate containing the link to the chatbot

Mail to candidate:
![2_5](https://user-images.githubusercontent.com/55824459/70394326-7e4e5980-19f4-11ea-8887-777cbba9eca0.png)

Chatbot
INSERT CHATBOT MOVIE - FILM AB <<<
The chatbot first asks for the Name and Mail Address of the candidate to confirm the identity.
It also asks for date of birth, nationality, gender, marital status, number of kids, social security number (AHV), bank, IBAN.

3. Save Chatbot data
![Bild6](https://user-images.githubusercontent.com/55824459/70394345-ad64cb00-19f4-11ea-8834-747ce574d436.png)
The data collected from the chatbot is posted directly to the webhook. The service first checks if the Name and Mail Address correspond to the ones from the basic candidate info. If this is true, the other columns of the New Employee Dossier are updated in the same row as before with the data collected from the chatbot.
Then the scenario sends a http-request (message) back to the camunda process (identified by process instance id) containing ‘IdentityConfirmed’=True or ‘IdentityConfirmed’=False  if False: also entered mail&name and core data mail&name is returned (for user task form).

New Employee Dossier
![2_6](https://user-images.githubusercontent.com/55824459/70394359-c9686c80-19f4-11ea-93aa-b405ea0026d3.png)

Manual correction of input data
![2_18](https://user-images.githubusercontent.com/55824459/70394369-dc7b3c80-19f4-11ea-803e-528251d9d7a6.png)
User has to compare the entered mail address and name to the core data. If they are similar, the user can confirm the identity of the candidate manually by confirming with true.  the process goes on normally (to both decision tables).

If he answers with ‘False’: another user task is called (called restart process)

Restart Process
![2-19](https://user-images.githubusercontent.com/55824459/70394384-ee5cdf80-19f4-11ea-9e32-087242e3d901.png)
If completely wrong mail address: identity cannot be confirmed  process needs to be restarted (by confirming this task, the process will be discarded, and to collect new input data a new instance needs to be started).





