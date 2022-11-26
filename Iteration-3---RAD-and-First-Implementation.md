# 1. Introduction
Hello and Welcome to the Shannon Health app, your navigational guide to an enhanced Shannon Experience. 

**i. Purpose of System**

The Purpose of the Shannon Health app is to provide the user with an accessible easy way to use the interface; 
that allows them to manage their Health and time with Shannon Medical. 

**ii. Scope**
The Scope of this project is to have and maintain an easy one-to-one connection with the patient and their Care Provider
- User Health tracking
- Easy interface with user provider
- Map to Shannon Locations 
- Communication between patient and Doctor

**iii. Objectives**
- Create a User Interface
- Create easy navigation
- Create navigable secondary pages within the app
- Combine pages into one fluid system


**iv. Definitions, acronyms, and abbreviations**

* ChatBot -
The chatbot is an acronym for the help feature,
which helps the user navigate through the app.

* Latest Prescription Offers -
Displays all available medicine added to the database
within the last 2 months.

* Ready For Pickup - 
Displays the medication that has 
already been delivered to a pharmacy.

* Search for Medications -
Displays all medications that have
or have not been delivered.

* Create an Account -
Allows the user to insert their email, have it validated,
then give the user access to the page.

* Login -
Allows the user to validate their email and password and if
successful, they gain access to the rest of the application's
features.

* Forgot Account -
Allows the user to send their email to the database and
checks if the user's email is valid.

**v. References**

“Kivy on Android¶.” _Kivy_, https://kivy.org/doc/stable/guide/packaging-android.html

“IOS Prequisites¶.” _Kivy_, https://kivy.org/doc/stable/guide/packaging-ios-prerequisites.html

**vi. Overview**

The application will enable the user to navigate
through different screens based on the user's requirement
needs. If the application doesn't provide a request that
satisfies the user, they will be redirected to the website
or have data extracted from the website to satisfy their
business needs. 

# 2. Current System
Our system is supposed to replace the existing "Shannon On Demand" application. 
The problem with the "Shannon on Demand" application is that the current system
is unable to locate the nearest locations to their facilities, the inability for
utilize a chatbot, search providers, and urgent care wait times. The new system
that is being developed utilizes these missing functions as well as giving
direct links to MyChart and launching telemedicine visits.

# 3. Proposed System

**i. Overview**

Multi-tiered Healthcare Application with multiple sub-uses
- Login
- Main Page
- Prescriptions Overview and Accessibility 
- Locations Page
- Doctor Interface ie. Provider Search, Telemedicine access.
- Basic health improvement pages/trackers Such as Physical Therapy Guide, Dietary Tracker, and Health History.

**ii. Functional Requirements**

     FR 1 - The user should be able to log in to their account.

     FR 2 - The system should utilize a chatbot.

     FR 3 - The system should utilize an AWS Database Services for our record information.

     FR 4 - The user should be redirected to the actual
            Shannon webpage if their request requires
            insecure information.
     
     FR 5 - The system must allow the user to access bill payments regarding purchases
            from Shannon Medical Center.
    
     FR 6 - The system must allow the user to search
            for providers.

     FR 7 - The system must show the earliest times
            a client will be allow to receive help from
            the medical center.

     FR 8 - The system must be able to launch telemedicine
            visits. (Provides minor medical services over a phone call).

**iii. Non functional Requirements**

     a. usability

        Login with a Shannon Account: 
        After their first successful login, the client
        should be able to access the Menu within 2 minutes.
        
        Creating a Shannon Account:
        When sending an email confirmation to check if the new user is authentic,
        the email should be received by the user within 10 minutes.

        Forgot password to a Shannon Account:
        After the user has sent his email address, he should receive
        an email if his account is valid within 10 minutes. 

     b. Reliability

        The user must be able to log in without failure 
        90 percent of each submission.

        The menu page must redirect to a given page
        without failure 90 percent of each request.

        When a user is interrupted due to a failed request, the user should
        be able to exit the program or given a description that their request
        was unable to be found.

     c. Performance

        Startup Time: 40.000 ms
        Event Response Time: 20.000 ms
        Size Limit: 1.5 MB      

     d. Supportability 

        The goal of this application is to be easily understandable and easily maintained. 
        The app should be easy to change and dynamic in nature. The application will be able
        to be supported on Android with an SDK 24 or higher / API 26 or higher / NDK 17c. For
        IOS environments, the hardware will need to support macOS 11.6 or higher and Xcode
        12.2.1 or above.

     e. Implementation
        - Must run on all Android devices with a minimum version of Android 2.2.
        - Must run on IOS devices supporting iOS 16
        - Must run on Windows platforms supporting versions 10 and above.

     f. Interface 

        The interface of this Application will be created using the Python Plug-in Kivy.
        Kivy is an open-source development framework that allows programmers to implement
        a graphical interface for Android, IOS, and desktop applications.

     g. Packaging 

        The packaging and delivery of this software needs to be in the form of a 
        mobile phone application, the goal of this application is to be available in IOS and Android. 
        In order to test and export the deliverables of this application, our application must be packaged
        using Google Collaborate, similar to Jupyter, will allow us to test our application and create
        a .apk(Android) or .ipa file(IOS) for the user to install on their device.

     h. Legal 

        The legal requirements of this system should be to maintain a secure and safe environment that succeeds 
        in maintaining user confidentiality. Involving legality, our goal is to only use modules that 
        have a "non-reciprocal" license or open source licensing (e.g. BSD License) and 
        if possible try to maintain the use of our own code, graphics, etc.

**iv. System Models**
### a. Scenarios
![](https://i.postimg.cc/GtCgjY4y/scen-drawio.png)

### b. UML Case Diagram
![Untitled Diagram](https://user-images.githubusercontent.com/114005617/200078076-c4636844-4e27-4e28-a9d6-0af2536bca2f.jpg)
https://app.diagrams.net/#G13Jlt0m8K9XZpRSMLROuds9TxAOhImMYJ

### c. Dynamic Model
![StateDiagram drawio](https://user-images.githubusercontent.com/114004962/200001318-1835f7df-a7bd-48f6-acdf-0db27ff2150d.png)
https://app.diagrams.net/#G15hcNMMFmxmiKrxNbo3eoNkSLVPB2kDRa

### d. Object Model
![](https://i.postimg.cc/1zpsFCY3/68747470733a2f2f692e706f7374696d672e63632f7a42583630664b352f7965732d64726177696f2e706e67-drawio.png)

### e. User interface—navigational paths and screen mock-ups
![](https://i.postimg.cc/SRH0675v/userflow-drawio-2.png)

# 4. Glossary

* ChatBot -
The chatbot is an acronym for the help feature,
which helps the user navigate through the app.

* Latest Prescription Offers -
Displays all available medicine added to the database
within the last 2 months.

* Ready For Pickup - 
Displays the medication that has 
already been delivered to a pharmacy.

* Search for Medications -
Displays all medications that have
or have not been delivered.

* Create Account -
Allows the user to insert their email, have it validated,
then give the user access to the page.

* Search For Providers -
Allows the user to check the map application for 
companies that have available providers.

* Patient Info -
Shows information about the patient.

* Immediate Health History -
Shows information regarding their
previous health relations with Shannon.

* Health Progress -
Shows the progress of a patient's health
on a timeline.

* Login -
Allows the user to validate their email and password and if
successful, they gain access to the rest of the application's
features.

* Forgot Account -
Allows the user to send their email to the database and
checks if the user's email is valid.

## First Implementation -
The code of each functional screen is developed in separate folders, once a screen has been properly developed, each screen and its folder will be will be integrated with the "ScreenManager()" class, which has the highest architectural rank, within the "Menu" folder. 

#### Menu -
The Menu folder contains three files. The "main.py" holds the **main connector to "ScreenManager()"** in order to navigate through
different screens once every screen has been integrated. The "mods.py" file, involves reuse at an object level by using the modules
needed for the UI, database connections, data extractions, etc. The "str_builder.py" holds much of the user interface of each screen.

https://github.com/rileyArndt/ShannonHealthApp/tree/main/Menu

#### ChatBot -
The ChatBot folder contains three python files. The "chatresponses.py" processes the user input and composes a reply that matches the user
request by counting the number of keywords. If there is a request by the user that is only found on the Shannon webpage, there will be two
cases, the "dataextraction.py" file will extract & format data from the Shannon website and then will be used as a reply in the "chatresponses.py"
file. The second case involves the "chatai.py" file, the UI with the chatbot", if the request of the user involves security issues or metadata
of resources only used on the website, the user will receive a redirection to that page on the website.

https://github.com/rileyArndt/ShannonHealthApp/tree/main/Menu/Chatbot

#### Prescription -
The Prescription folder contains two files, The "__init__.py" and "perscreen.py". The "__init__.py" file allows the Prescription folder to be 
a required subsystem of the Menu folder, allowing the Menu folder to utilize all functionality of the current folder. The "perscreen.py" file
holds the UI for the "Ready For Pickup" screen, which connects to a mockup database for the recent deliveries of the medications requested, and
a "Search for Medications" screen, which connects to a mockup database to list all the available medications, delivered or undelivered.

https://github.com/rileyArndt/ShannonHealthApp/tree/main/Menu/Perscription

#### Login -
The login contains one .py and one .kv file. Where the .kv file handles the UI of the application and the .py file handles the function of the entities on the screen. The .py file has the ability to connect to a database to log information needed for future logins. It also stores audit data on the user in a separate table. It can also send a code to the user's email if they forget their password. This is to verify that the person requesting the new password is the owner of the account.

### Map -
The map contains one .py file. The Map file represents a screen that can be used to allow the user to gain access to an open-source map that will
locate different Shannon facilities as well as the providers that are available at each pharmacy. In the future, a database is planned to keep track of each of the facilities as well as all the providers of each facility using MYSQL, instead of inputting each of the facilities in the python file manually. 