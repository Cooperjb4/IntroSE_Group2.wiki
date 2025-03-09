# Diagrams
## Architectural Design Diagram
This diagram shows how the browser interacts with the controller, view, and service. It also shows how these components interact with the database and each other. The controller handles all user requests and determines how to navigate the web app. The Service component manages data between the database and view showing what data needs to be seen. The View component prepares everything to be seen by the client. This is a Simple MVC architecture pattern. 
![Architecture development view diagram](https://github.com/user-attachments/assets/ddedabb7-aa4b-4112-bc0c-7cb22236b329)

## Component Diagrams
This diagram shows all of the possible page views our user will see. This also shows chains of how the pages will get reached. This dealt with the view component of our architecture diagram. 
![View Component Diagram](https://github.com/user-attachments/assets/b4547acb-498b-41ad-ba43-8c02c07f6d06)
The service component diagram shows how the database will connect all the information to the rest of the web application. It represents the backend side of our program. 
![Service Component Diagram](https://github.com/user-attachments/assets/4139138e-8b57-48b2-95bf-53a0e9f3f17b)
This component handles all of our methods. It shows what users will be able to do and what requests they will be able to make. 
![Controller Component](https://github.com/user-attachments/assets/f2659f87-1aa0-4a30-8082-dc56ee92e11a)

## Use Case Diagram
These diagrams show the permissions and capabilities of different types of users within the web app. It displays the how only admin will be able to monitor users and how sellers can post products. 
![Use case diagram](https://github.com/user-attachments/assets/e0097388-c553-4d36-8228-ea14dc8684b0)

## Class Diagram 
This diagram shows the inheritance of classes and what those classes will be capable of. It shows how our classes will be linked to each other and what classes will be used in our web application. 
![UML Class Diagrams E-Commerce](https://github.com/user-attachments/assets/7a2ee788-5c34-40bd-b831-52ced1708156)

## Activity Diagram
This diagram shows the potential outcomes of logging in to our web application. If it is successful, the user's status is saved and can log out. If it fails it displays an error message and it taken back to the login page.  
![Activity diagram example](https://github.com/user-attachments/assets/f3afbe70-7410-494f-8a1d-d3d9f6013c92)
![Browsing UML Activity Diagram](https://github.com/user-attachments/assets/2d76e581-6aa0-4c03-8e79-7929cb6c7372)
![3 1_Activity](https://github.com/user-attachments/assets/90c0276c-7f74-43ef-b225-1371c27e03b4)
![Search Activity Diagram](https://github.com/user-attachments/assets/15c2fd2c-2b19-4d02-9e99-ece851acbc48)
![Activity diagram 4 3](https://github.com/user-attachments/assets/f1fe2cc3-e122-414b-ad97-8f5ecc2c521e)

## Sequence Diagram
This shows the sequence of a user logging in. The user puts in information that is read by the web app and sent to the backend and checked with the database. The status is then returned after it is checked. If it is correct grant the user access. If it is incorrect display an error message and loop back to login page. 
![Login Sequence diagram](https://github.com/user-attachments/assets/d18403aa-9cc9-4edd-b67f-0ace1e4fffb1)
![Browsing UML Sequence diagram](https://github.com/user-attachments/assets/616f0080-29e5-44fa-a7ba-9c99acf35987)
![3_1Sequence](https://github.com/user-attachments/assets/8da5b691-a116-4cb6-8a11-1b2a0af6e3d1)
![Search Sequence Diagram](https://github.com/user-attachments/assets/50c94102-a94b-4ac6-a895-3244c7d9a660)
![Sequence diagram-2](https://github.com/user-attachments/assets/aed9702b-d75d-483b-a582-85e8ad59f545)

## State Machine
This State machine diagram shows the same as the others in states. If the information matches the database. If it returns true the user is granted access. If it returns false it takes the user back to the login page. 
![Login State Machine Diagram](https://github.com/user-attachments/assets/0ec04863-01ad-48d7-9a81-8f8a646614f7)
![Browsing UML State Diagram](https://github.com/user-attachments/assets/51851d64-ad23-4804-ac7c-757f98c744d0)
![3 1_State](https://github.com/user-attachments/assets/40d01193-884c-420c-b4d6-f7064438b777)
![Search State Diagram](https://github.com/user-attachments/assets/93556cd4-7419-42ab-be3c-abcce496ccab)
![state machine diagram](https://github.com/user-attachments/assets/f6feb360-ccee-4fe9-b70c-3210e906c0ea)
