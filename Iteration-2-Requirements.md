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
![](https://i.postimg.cc/fTp5Y1nr/Second-Attempt-Shannon-drawio.png)

Link to Edit: https://tinyurl.com/2p984k68 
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

## 7. Architecture

The fundamental part of our system is the MainApp class, which is responsible for building and running the app as a whole and manages settings that will be displayed throughout the entire system. Under the MainApp is our Screen Manager. This component is responsible for containing all of the screens of our system and allows the user to switch through multiple screens with a button/swipe. Following, each screen will be responsible for providing the services needed for the user to perform the tasks needed by the user. While each screen inherits from the Screen Class, every screen will use different functions necessary for what the user needs. 

The Login Page will be responsible for making sure the user can be authenticated through our database as well 
as well as creating their account.

The Main Screen will be responsible for displaying accessibility to all the other functions/screens
of the system.

The Location Screen will be responsible for displaying the user's nearest facilities to
the Shannon Hospital.

The Payment Screen will be responsible for allowing the user to pay bills and access billing
information on their purchases with the Shannon Hospital.

#### **Add other functions here!**




## 8. UML Class Diagram
**Please add the Telemedicine and Search Diagrams to this diagram!**
https://app.diagrams.net/#Hmmartin46%2Fgithubtest%2Fmain%2FShannon.drawio
![](https://i.postimg.cc/Vvy0RD09/Shannon-drawio.png)