## System Design Document (SDD)
### 1. Introduction
    i. Purpose of the system
        
        The purpose for our system is to provide clients
        a mobile application with the same functionality and ease
        of use as they would be able to utilize on a larger interface.
        (e.g. Laptop, Personal Computer)

     ii. Design goals

        The design goals for the system is to not only provide access
        to developed features (e.g. MyChart Links, Telemedicine Launch),
        but also provide access to new features to maintain the ease
        of use such as:

        - Chatbot/Help Feature
        - Provider Search
        - Perscription Costs
        - Perscription Notifications
        - Telemedicine Launch
        - MyChart Links

     iii. Definitions, acronyms, and abbreviations 
 
        - Telemedicine Launch
            A link that sends the client directly to
            Shannon's Telemedicine service within their
            website. The service involves a phone number
            a client can call to get quick treatment
            on minor injuries.

        - MyChart Links
            A medical service used to access appointment information,
            prescription refills, bill payments, and communication with
            the doctor's office


        - Chatbot/Help Feature

            The Chatbot Feature is primarily of use when the client
            may have trouble navigating the application and if they
            are unfamiliar with certain Shannon terminology.

        - Provider Search

            The Provider Search feature gives the client access to all
            available Shannon Hospital locations.

        - Perscription Costs

            The Prescription Costs terminology refers to the total
            amount of money needed to purchase an available prescription drug.

        - Perscription Ready
            The Prescription Costs terminology refers to visual provided
            that gives notice to the client that their medication has been delivered to 
            a local pharmacy. 

    iv. References

            “Shannon.” Shannon Medical Center, www.shannonhealth.com. Accessed 11 Nov. 2022.
            Short, Steven. “Shannon App.” Shannon Medical Center, 30 Aug. 2022, shorturl.at/cglQW.

    v. Overview

            The Shannon Mobile Application should reuse features from previous software
            developed by Shannon to give clients familiarity with the proposed system but
            also provide new features to make reused features easier to access for clients
            who are unfamiliar with the previous Shannon Medical software.

### 2. Current software architecture
    
Our current software architecture designed using the **"layered architecture format"**.
The architecture is divided into five layers. 

#### Presentation Layer
    The presentation layer is responsible for the user interface of our application 
    by providing a graphical interface that the client utilizes to communicate with the system. 
#### Services Layer
    The services layer handles the available features of the system which is directly 
    accessed by the presentation layer.
#### Business Logic Layer
    The business logic layer is responsible for how the features function with the system by
    collecting a client's data based on which feature was used within the services layer.
#### Persistent Layer
    The persistent layer maintains responsibility for the communication between the system 
    and the database.
#### Database Layer
    The database layer is responsible for keeping the client's data stored for ease of use of the
    system without typing in the same information.

### 3. Proposed software architecture

i. Overview

   The system architecture that our system is shifting towards is a "Repository Architecture".
   The Repository Architecture states that "All system data is managed through a central repository"
   which is able to be accessed by all of the system components. While most of our system components
   are able to run independently (e.g. Login, Menu) , once the components of our system have
   been connected, a fault in one component can affect the system as a whole (e.g. If the Perscription
   Folder has a fault the Menu will not be able to run properly.)

ii. Subsystem Decomposition
![](https://i.postimg.cc/JhRq7n3W/68747470733a2f2f692e706f7374696d672e63632f31747674447243422f6f6f6f6f2d312e706e67-Page-1-drawio.png)

iii. Hardware/software mapping

![](https://i.postimg.cc/J0qK1Ktn/attempttry-drawio.png)

iv. Persistent data management

![](https://i.postimg.cc/Pr5scrMS/Untitled-Diagram-drawio-21.png)

v. Access control and security

![](https://i.postimg.cc/V6nnjPWF/68747470733a2f2f692e706f7374696d672e63632f52463230505a6d4a2f3638373437343730373333613266326636393265.png)

vi. Global software control

    Once every component has been completed and tested, each component 
    will be integrated into one folder.
    
    Within the folder, there will be a file that will hold the screen manager and the application builder 
    which allows a client to be able to access each screen starting with the Login Screen. For example, 
    if the client left-clicks the Chatbot Page from the Menu Page, the screen manager will notice the client's 
    request to change from one screen/folder to another and thus shows how the subsystems synchronize). 
    When the client accesses a different page, the widgets in each subsystem will be restarted unless their
    held data is being saved to our database manager.

vii. Boundary conditions

    Startup Condition -

        When the client starts up the application, the application builder will run by running the screen
        manager and the kivy file. The kivy file is the GUI that the client will see once the system
        has booted. The client will only have access to the Login subsystem until they are able to authenticate
        their email and password until their information has become recognized within the database.
        (e.g. Creating an Account, Logging in with correct account information.)

    Shutdown Condition -
    
        The client will be able to shutdown the software by closing the application forcefully using their typical
        Android/IOS behavior or they can click the logout button by clicking the 3 lines in the menu page, press logout,
        and the system will shutdown properly. This feature is planned to be available within the "Menu" subsystem.

    Error Behavior -

        If the client experiences an error within the system, we want to present an exception to the user or perhaps 
        referring them to a different subsystem without the system automatically shutting down. The functionality of this 
        error behavior may allow our application to be user friendly. This feature is planned to be implemented within
        the "Perscription", "Chatbot", and "Menu" subsystems which directly interact with the client.

### 4. Subsystem services

ChatBot Subsystem

![](https://i.postimg.cc/MHWDPT8N/chatbotclassssssss-drawio.png)

Perscription Subsystem

![](https://i.postimg.cc/Gmq1q8nw/chatbot-class-drawio-2-drawio-2-drawio.png)

Menu Subsystem

![](https://i.postimg.cc/5y6H2d5j/68747470733a2f2f692e706f7374696d672e63632f507846377759444b2f6e6578747468696e672d64726177696f2e706e67.png)

Icons Subsystem

![](https://i.postimg.cc/nL2Ysxm1/fgh-drawio-2.png)

Telemedicine Subsystem

![Untitled Diagram (1)](https://user-images.githubusercontent.com/114005617/202494720-1d7add74-4c33-4124-aba1-38b71b740f76.jpg)

Widgets/Data At A Glance Subsystem

![Widgets_DataAtAGlance](https://user-images.githubusercontent.com/114005617/202494875-25afcde4-702c-41db-873d-ba7b840f7431.jpg)



### * Glossary

        Telemedicine Launch:
            
            The Telemedicine Launch allows the client to speak to
            an active healthcare provider without any appointment,
            if their medical needs are minor.

        Chatbot/Help Feature:

            The Chatbot Feature is primarily of use when the client
            may have trouble navigating the application and if they
            are unfamiliar with certain Shannon terminology.

        Provider Search:

            The Provider Search feature gives the client access to all
            available Shannon Hospital locations and the available
            providers for the client's needs within each facility.
 
        Urgent Care Wait Times:
            
            The client will be able to access the waiting time to receive
            help for their needs for each local Shannon facility.

        Perscription Costs:

            The Prescription Costs terminology refers to the total
            amount of money needed to purchase an available prescription drug.

        Perscription Ready:
            The Prescription Costs terminology refers to visual provided
            that gives notice to the client that their medication has been delivered to 
            a local pharmacy.

         Search for Medications:
             The Search for Medication feature displays all prescription
             drugs that are offered to be delivered at a local pharmacy.

         Create an Account:
            The Search for Medication feature allows the client to insert their email, 
            have it validated, then give the client access 
            to other application features.

         Login:
            The Login feature allows the client to validate their email and password 
            and if successful, they gain access to the rest of the application's features.

         Forgot Account: 
            The Forgot Account feature allows the client to send their email to our database and 
            checks if their email is valid. If the client's login is successful, they gain
            access to the page. 

         Menu:
            The Menu subsystem allows the user access any of the screens within one page.
   
         Map/Provider:
            The Provider subsystem allows the user to find Shannon healthcare facilities
            using a map service.

         MyChartLinks:
            The MyChartLinks subsystem allows the user to access their Shannon MyChart links.

### Appendix. Project Plan
![image](https://user-images.githubusercontent.com/114168372/201458668-5c3e03e0-8fac-44cc-8a4d-34cc3823bd23.png)
