# Shannon Health App

## 1: Team Info: 
Team Name: 5-Bit Coders  
Team Members: Mitchell Martin, Riley Arndt, Cody Digby, Clay Chasteen, Nick Diaz De Lope Diaz

## 2: Vision Statement: 
The vision for the Shannon Mobile Application is to allow users to be able to complete necessary tasks
without having to use the website. We want to provide the necessary features as well as add supplementary features for 
users to keep track of their progress.

## 3: Feature List: 
* Diaz:
> > Login Page, Links To My Chart, Credit Card Hand, Security Compliance
* Riley:
> > Widgets(Dashboard, Glance at Data), Telephone Conference, My Chart Links
* Clay:
> > Dietary Tracker, Call To Schedule, Health Progress, Immediate Health History, Physical Therapy Guide
* Cody:
> > Map, Urgent Health Care Wait Times, COVID-Updates, Find My Doctor, Pharmacy Finder
* Mitchell:
> > User-Interface, Chatbot, Prescription Details(e.g. Prescription Cost, Notifications when a prescription Ready) 

## 4: UML Use Case Diagram:
![Untitled Diagram drawio](https://user-images.githubusercontent.com/114004962/196487966-eb930a20-3be5-49fc-b228-8f612f0512ff.png)

Link to Edit: https://drive.google.com/file/d/13Jlt0m8K9XZpRSMLROuds9TxAOhImMYJ/view?usp=sharing
(Thanks to tinyurl.com for shortened URL)
## 5: Key-Use-cases:
| Use Case | Description |
|   :--:   |   :--:   |
| The user logs into his account. | The user will start on the "Login Page". He will need to either create an account or log in with his username and password to gain access to the main page rest of the application's features. 
| The user forgets his password. He selects the "Forgot Password" Button. | Within the application, there will be a page, "Forgot Password", provided for the user to reset their password by entering their email and confirming a passcode which was sent to that specified email. 
| The user creates an account. | Within the application, the user will provide a valid email, username, and password. The information will be added to the database and the user will be transferred to the login page.
| The user presses the "Help" icon to understand the website. (Chatbot) | If a user doesn't understand how to use the application, we are implementing a chatbot, which will direct the user to where he is trying to search for within the application by working with keywords.
| The user clicks the "Pay Bill" icon to pay their bill on Shannon's Website. | When a user wants to pay his bill, there will be a link that will send the user immediately to Shannon's website to pay their bills to avoid us from manipulating personal information from the hospital's database.
| The user clicks the "Links to MyChart" icon to check their MyChart on Shannon's Website | Similar to the "Pay Bill" function, a link will be provided that will send the user to their MyChart without us manipulating personal information. |
| The user clicks the "Prescriptions" icon to check for available medication he needs. | If a user wants to check if he needs refills on his medication or even check if he could request other prescriptions. |


## 6. Sequence Diagrams:
### ChatBot Sequence Diagram
![](https://raw.githubusercontent.com/rileyArndt/ShannonHealthApp/main/Chatbot.drawio.png)


### Login Sequence Diagram
![](https://i.postimg.cc/VkwBc6d9/Login-Sequence-Diagram.png)


### Payment Sequence Diagram
![Untitled Diagram (3)](https://user-images.githubusercontent.com/114005617/195723486-1b642e8b-6013-46b1-93d7-93ec34de0ff4.jpg)



Link to Edit: https://lucid.app/lucidchart/1d2e6845-daf3-4e81-92f8-9258cf07f524/edit?viewport_loc=-284%2C305%2C2119%2C1428%2C0_0&invitationId=inv_630cb30c-c9fd-4409-bbf3-49d25be46c2f#

### Map Sequence Diagram
![](https://i.postimg.cc/YS2xkmTQ/image-1.png)

Links to MyChart Sequence Diagram

![Capture](https://user-images.githubusercontent.com/114168372/196181505-c6e7b2c1-df58-4805-a54c-9c108fdb26ac.PNG)

### Telemedicine Sequence Diagram

![Untitled Diagram](https://user-images.githubusercontent.com/114005617/196202841-499a0fc3-e27c-453e-97bb-d7487485de37.jpg)

![Capture2](https://user-images.githubusercontent.com/114168372/196231419-7e620b8f-d299-42fc-aeff-35ac14cf9366.PNG)

## 7. Architecture

### Summary
The presentation layer is responsible for the user interface functionality for the application,
the Kivy module provides a graphical interface for the user to interact with and the mobile app
is the way for the user to communicate with the system.

The services layer is responsible for providing assistance to other applications and 
conveys the business functionality for the system. The Chatbot is responsible for helping
the user navigate the application as well as providing them direct access to features from
the Shannon Hospital and even redirecting them to their page.

The business logic layer is responsible for the main functionality of the system and shows how
the services work with the system. The Search Providers functionality will be responsible for
collecting data on the user's location as well as forwarding their information to Google Maps
in order to find the nearest locations to a Shannon facility for that user. 

The persistent layer is responsible for the communication between the application and the
database. The Login Screen will use the MySQL connector in order to access the AWS Database
, that way we will be able to obtain, insert, and delete records from our system.

The database layer is where all our records are stored. On the Telemedicine Screen, we will
need to use the user's location stored in our database in order to find the closest
facility that provides mobile communication for the user.


### Architectural Design
Layered Architecture Design Pattern

![](https://i.postimg.cc/7LpGWwS4/Shannon-Architecture-drawio-3.png)


## 8. UML Class Diagram

### Chatbot Class Diagram
![](https://i.postimg.cc/fyNnGSg0/Chatbot-Class-drawio-2.png)

### Map Class Diagram
![](https://i.postimg.cc/9MMwbGrP/UMLClass-Map-drawio-1.png)

### Login Class Diagram
![](https://i.postimg.cc/1389vJH3/UMLLogin-Class-drawio.png)

### Prescription Class Diagram
![](https://i.postimg.cc/XqjbcNnx/Perscription-drawio-1.png)

### Full Diagram (Delete when the class diagrams are finished. 10/18/2022)
https://app.diagrams.net/#Hmmartin46%2Fgithubtest%2Fmain%2FShannon.drawio
![UMLcaseDiagram](https://user-images.githubusercontent.com/114168372/196236884-71220299-2cba-4572-bd6c-3fa7552af8f9.PNG)

## 10. Project Timeline
![](https://i.postimg.cc/xT2tjMHx/Shannon-Task-Timeline-Task-Keys.png)
![Task Timeline](https://user-images.githubusercontent.com/114168372/196577979-40444683-05b5-4dc2-91f7-3ecb53010690.PNG)

https://docs.google.com/spreadsheets/d/17ipawB13M2VNgi1GqFRPLNx-1UGRU7JTkCqnjE5l4Ss/edit#gid=1890408533
