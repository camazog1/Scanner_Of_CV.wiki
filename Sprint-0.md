# 1. Product Defintion 
## 1.1. Section 1: Project Overview
## 1.2. Section 2: Needs Assessment 
### 1.2.1 Functional requirements
#### 1.2.1.1 Method of requirement prioritization
For requirement prioritization, we decided to implement the SCRUM Planning Poker methodology. This approach involves listing user stories and assigning each one a Business Value and Story Points.
* Business Value represents how much a given functionality is expected to contribute to the business model.
* Story Points indicate the estimated difficulty of implementing the functionality and the level of uncertainty associated with it.
Additionally, the assigned values must be Fibonacci numbers between 1 and 13. We chose to cap the values at 13, considering the project's size and complexity, which are not very high.
#### 1.2.1.2 Method of requirement prioritization
To implement Planning Poker, we decided not to follow the traditional approach of meeting and collectively agreeing on a single Business Value and Story Point for each user story. Instead, each team member assigned their own values independently.
This approach offers several advantages:
1. Unbiased Individual Perception – Each team member can express their own assessment without being influenced by others' opinions.
2. Increased Engagement – Team members feel that their input is valued, fostering a sense of participation.
3. Personalized Complexity Perception – The perceived complexity of each user story varies based on individual skill levels, which helps in better requirement distribution.
#### 1.2.1.3 How we implemented this approach
We used an Excel table to collect the values assigned by all team members. Instead of using the traditional Business Value / Story Points ratio, the system automatically calculated: Quotient = Average of all Business Values​/Median of story points.

We chose to use the median for Story Points because these tend to be more skewed, and the median is less affected by extreme values than the average. On the other hand, for Business Values, an average was sufficient since the business impact tends to be more uniformly understood within the team.

Lastly, based on the given results and our own criteria, we assigned each user story to the epic in which it will be developed.

The implementation of Planning Poker can be seen in this Excel file:[Requirements prioritisation p2.xlsx](https://eafit-my.sharepoint.com/:x:/g/personal/dloperal2_eafit_edu_co/EVnRRKhoTidNiRk30d_s4msBUrDx5EvlBNWEFJkQCnCbXg?e=BAgHvx)

###1.2.2 Background exploration
CamScanner allows the digitization of physical documents by converting them into PDF or JPEG using the camera. Within the app, you can find the scanning interface, enhancement and editing options, as well as document management and organization. The main difference between this application and ours is that CamScanner focuses on scanning already legible and structured documents and is not designed for the transcription of handwritten text by individuals.
![image](https://github.com/user-attachments/assets/f77486cf-d038-43e3-b490-f12938357945)



## 1.3. Section 3: User Story Mapping & Product Backlog 
# 2. Architecture Design 
## 2.1 Scope
This document defines the scope of the architectural design for the development of the Magneto CVScanner MVP. It details the key components, constraints, technologies, and objectives of the minimum viable product in relation to the final solution.
### 2.1.1 Objectives:
Establish a scalable and efficient architecture that facilitates iterative development and continuous deployment of the MVP, ensuring a solid foundation for future product expansions.
Integrate technologies and best practices to optimize availability and strengthen service security, minimizing risks in the initial MVP phase.
Incorporate artificial intelligence tools to streamline data processing and analysis.
### 2.1.2 Functionalities included in the MVP:
Convert handwritten resumes into a digital format based on a predefined template.
Store data to allow clients easy access to it.
Enable clients to manage the information stored in the database, allowing them to process, edit, or delete records.
Allow clients to correct and/or edit the output provided by the application after analyzing a resume.
Provide a graphical interface for service utilization.
Provide an API for service integration.
### 2.1.3 Functionalities excluded from the MVP:
The scope of this project is limited to providing an API with the previously described functions and does not include integration with external projects. The end client is responsible for using it as a service.
An authentication service will not be built; instead, an external authentication service will be consumed to fulfill this role.
### 2.1.4 Architectural Style:
The MVP will adopt an approach based on:
Client-server architecture with a clear separation between frontend and backend.
Component-based architecture for the frontend using React.
RESTful API pattern for communication between the frontend and backend.
### 2.1.5 Technologies and Tools:
The selected technologies for development include:
Frontend: React
Backend: FastAPI
Database: Connection to an external backend via API
Infrastructure: AWS
Constraints and Assumptions:
The MVP will be developed in 3 months.
The system must handle up to 50-200 concurrent users, with the possibility of scaling.
Integration with external services will be limited to:
Google OAuth
OpenAI API and/or Google Vision
Magneto APIs
### 2.1.6 Acceptance Criteria:
The MVP will be considered complete when:
All functionalities defined in the scope are implemented.
Unit and integration tests are validated with at least 80% test coverage.
A standard and stable version is deployed to the beta users.
