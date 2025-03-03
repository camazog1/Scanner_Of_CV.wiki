# 1. Product Defintion 
## 1.1. Section 1: Project Overview

### 1.1.1 Description of the Problem and Its Software Solution

The main problem we seek to solve is the difficulty that many people face when digitizing their resumes that are in physical format, either handwritten or printed. This is a common challenge, especially for people who are not familiar with the technology or who prefer to work with physical formats. Currently, these people must go to offices or entities where these documents are received but usually, they only scan the resume and save it but at no time is it structured in a database.

#### Software Solution
To address this problem, we propose to develop an application that will allow users to scan or take pictures of their resumes and automatically convert them into a structured digital format, such as a JSON file. The solution will include the following key features:

1. **Text Recognition:** we will use languages such as Python which have a large number of libraries for data handling or Google Cloud Vision API to extract text from resume images.
2. **Data Structuring:** The extracted information will be organized in a JSON format, which will allow for more efficient data management and facilitate its integration with other systems.
3. **API for Integration:** The solution will be an API (possibly developed with Fast API) that will allow integration with other platforms or systems such as those mentioned in the project presentation (Web Application, Mobile Application, Physical Machine, among others).
4. **Error Correction:** A basic correction system will be implemented to allow users to identify and correct errors in the automatic transcription of data.

**Solution Summary**
In summary, our software seeks to simplify the resume digitization process, allowing users to convert their physical resumes into digital data quickly and efficiently. This will not only improve the user experience but will also optimize the processing of information in entities that receive these documents, reducing time and costs associated with the handling of physical formats.

### 1.1.2 Project People and Roles

**Name** | **Institutional Email** | **Role**
--- | --- | ---
Carlos A. Mazo Gil | camazog1@eafit.edu.co | SCRUM Master / Developer
Juan Diego Acuña | jdacunag@eafit.edu.co | UI/UX / Architect / Developer
David Lopera Londoño | dloperal2@eafit.edu.co | Tester / Developer
Camilo Monsalve Montes | cmonsalvem@eafit.edu.co | Designer / Developer
Jose Alejandro Tordecilla | jatordeciz@eafit.edu.co | Designer / Architect / Developer

### 1.1.3 Target Audience and Context

The system is designed to interact with only one type of user: the recruiter.

* **Recruiter:** This is a human resources or personnel selection professional in charge of receiving and processing candidates' resumes. He/she needs efficient tools to manage and organize the applicants' information in a structured and accurate way. The recruiter will use the system to digitize, access, manage and edit resumes, facilitating the hiring process.

**Context: Interaction with systems and hardware**

The system will interact with various software and hardware components to function effectively. 

On the software side, the system will use (Google Cloud Vision API or Python libraries such as OpenCV) to extract text from scanned resumes or photographs. Data persistant will be achieved using Magneto database provided API. The backend will be built in (FastAPI). The Frontend (Using React) will be used to create a user-friendly interface for job seekers and recruiters (the frontend part as mentioned here will only be done for the delivery of the project, we expect that in the end, it will be just an API that can be consumed in various environments and not only in web applications). In addition, Cloud Services (AWS or GPC) will host the application.

On the hardware side, recruiters will use scanners or mobile devices to scan or photograph their physical resumes. Servers will host the application and database. Finally, user devices, such as computers and smartphones, will allow job seekers and recruiters to access the system.

[![C4-Architecture.jpg](https://i.postimg.cc/4yGszB5p/C4-Architecture.jpg)](https://postimg.cc/Q9f2DgvM)

### 1.1.4 Description of the Interaction Process

**Access to the system:**
Job seekers or recruiters will access the system through a web application, mobile application, WhatsApp chatbot, etc. The interface will be designed to be user-friendly.

**Resume upload:**
Users will have the option to scan their physical resumes using a scanner or take a photo of their resume using their mobile device making sure the image is clear.

**Text extraction and data structuring:**
Once the resume is uploaded, the system will extract the text from the image or pdf. The extracted text will then be structured in a standardized format, such as JSON, with fields such as name, contact information, education, work experience, skills, among others.

**Review and edit (Automated):**
Once the text has been extracted and structured, the system will detect and correct possible errors generated during the extraction of the information.

**Review and edit (Manual):**
The data will be displayed in an editable format for job seekers to review and make any necessary corrections or additions. 

**Save and submit:**
Once the user is satisfied with the digitized resume the system will store the resume in a secure database that can be accessed in the future.

### 1.1.5 Glossary of Terms

📌 **API (Application Programming Interface):** A set of rules that allows different software applications to communicate with each other.

📌 **Backend:** The part of a software system that processes data and business logic, usually running on a server.

📌 **Cloud Services:** Online computing services (such as AWS or GCP) that provide storage, databases, and other functionalities.

📌 **Database Management System (DBMS):** Software that allows users to store, retrieve, and manage structured data efficiently (e.g., PostgreSQL, MySQL).

📌 **Digitization:** The process of converting physical documents into digital formats.

📌 **JSON (JavaScript Object Notation):** A lightweight data-interchange format used to structure extracted information in a readable and manageable way.

📌 **Optical Character Recognition (OCR):** Technology used to extract text from scanned images or printed document

## 1.2. Section 2: Needs Assessment 
### 1.2.1 Functional Requirements
#### 1.2.1.1 Method of Requirement Prioritization
For requirement prioritization, we decided to implement the SCRUM Planning Poker methodology. This approach involves listing user stories and assigning each one a Business Value and Story Points.

* Business Value represents how much a given functionality is expected to contribute to the business model.

* Story Points indicate the estimated difficulty of implementing the functionality and the level of uncertainty associated with it.

Additionally, the assigned values must be Fibonacci numbers between 1 and 13. We chose to cap the values at 13, considering the project's size and complexity, which are not very high.

#### 1.2.1.2- Method of Requirement Prioritization
To implement Planning Poker, we decided not to follow the traditional approach of meeting and collectively agreeing on a single Business Value and Story Point for each user story. Instead, each team member assigned their own values independently.
This approach offers several advantages:

**1. Unbiased Individual Perception:** Each team member can express their own assessment without being influenced by others' opinions.

**2. Increased Engagement:** Team members feel that their input is valued, fostering a sense of participation.

**3. Personalized Complexity Perception:** The perceived complexity of each user story varies based on individual skill levels, which helps in better requirement distribution.

#### 1.2.1.3 How we Implemented this Approach
We used an Excel table to collect the values assigned by all team members. Instead of using the traditional Business Value / Story Points ratio, the system automatically calculated: Quotient = Average of all Business Values​/Median of story points.

We chose to use the median for Story Points because these tend to be more skewed, and the median is less affected by extreme values than the average. On the other hand, for Business Values, an average was sufficient since the business impact tends to be more uniformly understood within the team.

Lastly, based on the given results and our own criteria, we assigned each user story to the epic in which it will be developed.

The implementation of Planning Poker can be seen in this Excel file: [Requirements prioritisation p2.xlsx](https://eafit-my.sharepoint.com/:x:/g/personal/dloperal2_eafit_edu_co/EVnRRKhoTidNiRk30d_s4msBUrDx5EvlBNWEFJkQCnCbXg?e=BAgHvx)

For now, the result that this requirement prioritization method gave us was:
| N°  | Target Group | US | Quotient | Iteration |
|----|--------------|------------------------------------------------------------|----------|-----------|
| 1  | Recruiters   | The system must request the name, email, and phone number of the user for whom the resume is being created. | 8.00  | 1 |
| 2  | Recruiters   | The system must allow a user to edit an already transcribed CV. The system should have an alert in case the image cannot be transcribed. | 5.50  | 1 |
| 3  | Recruiters   | The system must allow users to upload photos from their device storage. The system must allow the user to upload PDFs from the device storage. | 2.67  | 1 |
| 4  | Recruiters   | If the user submits the CV, it must be uploaded to the Magneto database in the applicant’s profile. | 2.67  | 1 |
| 5  | Recruiters   | The system must allow the user to take a photo from the application. | 2.40  | 1 |
| 6  | Recruiters   | The system must allow reading the photo or PDF and transcribing it into a JSON file. | 1.63  | 1 |
| 7  | Recruiters   | The system must convert the JSON into a format that can be edited within the app. | 1.60  | 1 |
| 8  | Recruiters   | If a CV already exists for the user and a new one is about to be created, the system could display a message warning that the previous CV will be deleted. | 2.60  | 2 |
| 9  | Recruiters   | If the system successfully uploaded the CV to the Magneto database, it should display an alert. | 2.47  | 2 |
| 10 | Recruiters   | If the user whose CV is being uploaded is not registered in the Magneto database, an alert should be displayed, and the process should not continue. | 2.47  | 2 |
| 11 | Recruiters   | The system should display a user guide to the user. | 2.10  | 2 |
| 12 | Recruiters   | The system must allow canceling changes made during CV editing. | 2.10  | 2 |
| 13 | Recruiters   | The system should display the creation and editing date of a CV. | 1.80  | 2 |
| 14 | Recruiters   | The system could display a preview of the CV. | 1.48  | 2 |
| 15 | Recruiters   | If the CV is transcribed correctly, the system should display a confirmation message. | 1.40  | 3 |
| 16 | Recruiters   | The system should analyze the transcribed JSON file and automatically correct lexical and spelling errors. | 0.93  | 3 |
| 17 | Recruiters   | The system should have a quality control check for the image before it is analyzed. | 0.93  | 3 |
| 18 | Recruiters   | The system could send a message via WhatsApp or email notifying the user that the CV has been successfully uploaded. | 1.00  | 3 |
| 19 | Recruiters   | The system should display the transcription process status to the user. | 1.07  | 3 |
| 20 | Recruiters   | The system should allow users to download their transcribed CV in text format. | 2.47  | 3 |



### 1.2.2 Background exploration
* **CamScanner:** allows the digitization of physical documents by converting them into PDF or JPEG using the camera. Within the app, you can find the scanning interface, enhancement and editing options, as well as document management and organization. The main difference between this application and ours is that CamScanner focuses on scanning already legible and structured documents and is not designed for the transcription of handwritten text by individuals.

![image](https://github.com/user-attachments/assets/f76270a8-5b73-49c9-b794-64588be098ae)

![image](https://github.com/user-attachments/assets/f9794c56-6da0-474e-817c-b947e8ead999)

URL: https://www.camscanner.com/

* **Adobe Scan:** is an application that allows users to scan documents, forms, receipts, and notes, saving them as PDF files that can be edited and shared. It consists of an image scanning interface, text recognition, PDF conversion, and an editing section. Once again, the main difference is that this application is focused on converting already legible documents into PDF, eliminating the need to scan and transfer them to a computer, but it is not designed for the transcription of handwritten documents.

![image](https://github.com/user-attachments/assets/000f4efe-1749-4bbd-ae07-55fc72f5a707)

![image](https://github.com/user-attachments/assets/e78e6e7e-b92b-4268-948b-bf0215cc8b5a)

URL: https://www.adobe.com/es/products/scan.html

* **Transkribus:** is an application focused on the transcription of ancient manuscripts. Unlike the previous two, this application utilizes optical character recognition (OCR) and can accurately read handwritten documents. It consists of an interface for file uploading, transcription and editing, and document organization. The main difference lies in the target audience and the type of data the system is trained for, as ours is centered on a specific population and contemporary texts.

![image](https://github.com/user-attachments/assets/6b47b0bb-2491-4464-adc7-6bc9092be94f) 

![image](https://github.com/user-attachments/assets/cf21a9e7-f86a-4ade-821e-3195fdf9fca3)

 URL: https://readcoop.eu/transkribus/


## 1.3. User Story Mapping & Product Backlog

### 1.3.1. Story Mapping

![Magneto (1)](https://github.com/user-attachments/assets/e9af57af-dc6d-4b7e-9c6c-5fa046755037)

### 1.3.3. Backlog

The project backlog is available on GitHub with all epics, user stories and tasks organized by priority and development status. It can be accessed at the following link:

🔗 [Project backlog on GitHub](https://github.com/users/camazog1/projects/4/views/1)

### 1.3.3 Sprint 1 planning

### 1.3.4. Meetings Evidence

|‎ Meeting | URL‎  | 
|----|--------------|
| **Team Meeting:** | [Team meeting](https://eafit.sharepoint.com/sites/ScannerofCVs/Documentos%20compartidos/General/Recordings/Sprint%200%20-%20Primera%20Reunion-20250207_142345-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?web=1) | 
| **Product owner meeting:**| [Product Owner Meeting](https://talenta365-my.sharepoint.com/:v:/g/personal/lmarin_magnetoglobal_com/EVrkgS9nSHFFgQkOZ8N8S_UB2AXhwYWRhAsA6-PjdQ7yLg?e=AhJ0GY&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) | 

### 1.3.5. Mockups, Color Palettes, and Frontend

![Captura de pantalla 2025-02-11 230553](https://github.com/user-attachments/assets/49c1bbff-1b76-4b14-8f15-d2294cc3d799)

![Captura de pantalla 2025-02-11 230615](https://github.com/user-attachments/assets/295c8f48-b631-476e-88e8-27848bca1149)

![Captura de pantalla 2025-02-11 230641](https://github.com/user-attachments/assets/23b2b6cc-eb31-4be9-ab68-a49b9fa48fd2)

![Captura de pantalla 2025-02-11 230704](https://github.com/user-attachments/assets/a9febf08-e74d-4fae-893b-e670a0c08c0c)

**URL:** [Miro-Url](https://miro.com/welcomeonboard/dEY4bklwOVMxREoxdWhOcGFKZE93eVVBcU5CWVhMRDJNbW14ZDNYdnQ2ZVZLUHJLNFRFSXltWGZwZklGc3ZWMnVCdDBRL0VMMFhhNWxWY1ZOdWVMSGFYVDlEMlBnSVZmVXhpSDU2eStpSGhJc1JPNUovRmJKREN6ZjJ6Nm95UWhzVXVvMm53MW9OWFg5bkJoVXZxdFhRPT0hdjE=?share_link_id=110407822269)


# 2. Architecture Design 
## 2.1 Scope
This document defines the scope of the architectural design for the development of the Magneto CVScanner MVP. It details the key components, constraints, technologies, and objectives of the minimum viable product in relation to the final solution.

### 2.1.1 Objectives
- Establish a scalable and efficient architecture that facilitates iterative development and continuous deployment of the MVP, ensuring a solid foundation for future product expansions.

- Integrate technologies and best practices to optimize availability and strengthen service security, minimizing risks in the initial MVP phase.

- Incorporate artificial intelligence tools to streamline data processing and analysis.

### 2.1.2 Functionalities included in the MVP
- Convert handwritten resumes into a digital format based on a predefined template. Template refers to the minimum fields required by law to be able to apply to a job.

- Store data in the provided Magneto database(Via API calls) to allow clients easy access to it.

- Enable clients to manage the information stored in the database, allowing them to process, edit, or delete records.

- Allow clients to correct and/or edit the output provided by the application after analyzing a resume.

- Provide a graphical interface for service utilization.

- Provide an API for service integration.

### 2.1.3 Functionalities excluded from the MVP

The scope of this project is limited to providing an API with the previously described functions and does not include integration with external projects besides the ones mentiioned below. The end client is responsible for using it as a service.
An authentication service will not be built; instead, an external authentication service will be consumed to fulfill this role.

### 2.1.4 Architectural Style
The MVP will adopt an approach based on:
- Client-server architecture with a clear separation between frontend and backend.

- Component-based architecture for the frontend using React.

- RESTful API pattern for communication between the frontend and backend.

### 2.1.5 Technologies and Tools
The selected technologies for development include:

- **Frontend:** React

- **Backend:** FastAPI

- **Database:** Connection to an external backend via API

- **Infrastructure:** AWS

[![My Skills](https://skillicons.dev/icons?i=react,fastapi,aws)](https://skillicons.dev)

Constraints and Assumptions:
- The MVP will be developed in 3 months.

- The system must handle up to 50-200 concurrent users, with the possibility of scaling.

*  Integration with external services will be limited to:
* Google OAuth
*  OpenAI API and/or Google Vision
*  Magneto APIs

### 2.1.6 Acceptance Criteria
The MVP will be considered complete when:
- All functionalities defined in the scope are implemented.

- Unit and integration tests are validated with at least 80% test coverage.

- A standard and stable version is deployed to the beta users.

## 2.2 System Dimensions & Non-Functional Requirements
### 2.2.1 System Dimensions
### Expected Users:

|‎  | ‎  | 
|----|--------------|
| **Daily Active Users (DAU)** | 500 - 1.000 | 
| **Monthly Active Users (MAU)** | 10.000 - 30.000 | 
| **Peak Concurrent Users** | 50 - 200 | 


 ### System Load:

|‎  | ‎  | 
|----|--------------|
| **Request Per Second (RPS)** | 5 - 50 | 
| **Average Response Time** | 150 - 500ms | 
| **Maximum supported load** | 50.000 - 100.000 requests per day | 

### Data Storage:

|‎  | ‎  | 
|----|--------------|
| **Initial Database Size** |10GB - 50GB | 
| **Estimated Monthly Growth** | 5% - 15% | 
| **Records Generated per Day** | 5.000 - 20.000 | 



### Latency and Performance:

|‎  | ‎  | 
|----|--------------|
| **Maximum Processing Time for a Complex Request** |< 10 seconds | 
| **Database Query Time** | < 200 ms | 

### Availability and Scalability:

|‎  | ‎  | 
|----|--------------|
| **Expected uptime (SLA)** | 99,5% - 99,9% | 
| **Scalability Capacity** | Up to 1-3 instances on demand |

In a lightweight processing environment, a FastAPI instance on a basic server (2 vCPUs, 4GB RAM) can handle 300 - 500 RPS, while a more powerful server (8 vCPUs, 16GB RAM) can exceed 1,000 RPS.
However, when integrating Google Vision API, whose latency ranges between 2,000ms and 14,000ms per image, performance is constrained by the response time of the external API.
In this case, an instance with 4 vCPUs and 8GB RAM could process 5 - 15 RPS, depending on concurrency and optimization.
Two virtual machines (2 vCPUs, 4GB RAM) running in parallel could handle this workload.

### Non-Functional Requirements
* **Interactive Experience:** The product must be responsive in every aspect of its interface to ensure user satisfaction.

📌 **Easy Navigation:** The UI must be simple and intuitive, ensuring users can easily understand and navigate the product’s features.

📌 **Response Time:** Both the web interface and the mobile application for scanning CVs must be fast, with a response time under 5 seconds per action.

📌 **Data Security:** User-provided data must be secured, establishing trust in the product.

📌 **Navigation Integrity:** All buttons and links within the system must be correctly configured to prevent navigation errors.

📌 **Accessibility:** The service must be accessible from any compatible device with an internet connection.

## 2.3 Domain Modeling 
![Image](https://github.com/user-attachments/assets/1f5ae8fd-688e-4f29-b278-341654e0da8b)

**URL:** https://drive.google.com/file/d/1HVE99MrOy4FS0eq6XrAJMj_9kLxH4-Jd/view?usp=sharing
## 2.4 Description of Components
### 💻 Frontend
#### **1. Authentication** 
Users responsible for uploading HV to Magneto services authenticate via Google OAuth.

#### **2. Media Upload** 
Authenticated users can choose to upload HV either by taking real-time photos or by uploading existing photos/PDFs from their device for further processing.

#### **3. Analysis Visualization** 
Once the uploaded files are processed, the results will be displayed so they can be modified/verified before being created in Magneto’s systems.

### ⚙️ Backend
#### **4. Media to JSON** 
This component includes all functionalities related to extracting information from an image and converting it into a JSON file, as well as categorizing that information. To achieve this, we will use Google Vision and GPT API to refine the data extraction process from images and improve accuracy for JSON files.

#### **5. User Management (CRUD)** 
Handles the administration of different user actions, including create, read, update, and delete. The structure and integrity of objects are validated using Pydantic before performing any action.

### 📚 Database
The information is processed in real-time, so a database is not required. Data persistence is achieved through an API provided by Magneto.

## 2.4. System Component Diagram

![Image](https://github.com/user-attachments/assets/131b84cd-f76a-4716-833a-942d5940dd19)

**URL:** https://drive.google.com/file/d/11VP6UEtATfbp8BvTqQa9ezUhiLIPI_dL/view?usp=sharing

Since the project aims to address a very specific need, its implementation is also quite simplified. Therefore, a client/server application model is chosen, where a logical separation is made between the interactive layer and the business logic. By assigning each component a specific function, integration is streamlined, and data flow is optimized.

A user interface component is implemented to ensure an engaging and interactive user experience, considering both navigability and response times. Meanwhile, the core of the project which is transforming data from one state to another, is handled by a dedicated component that performs this role.

Because the application is built in a modular way, it facilitates scalability and seamless integration with external services.

## 3. Support Material
- [Presentation](https://www.canva.com/design/DAGe1RZWCQQ/-uhrG_jDexBU4aWzOWAXfA/edit)

## 4. References

-J. Luong, “How to optimize the speed of Google Vision API - Bankify Tech Blog - Medium,” Medium, Dec. 07, 2021. [Online]. Available: https://medium.com/bankify-tech-blog/how-to-optimize-the-speed-of-google-vision-api-cdc5e452104b
- F. Damicelli, “Fast(er)API: Optimizing Processing Time – Fabrizio Damicelli.” https://fabridamicelli.github.io/posts/optimize-fastapi.html
- R. S, “FastAPI — an intro - Rahul S - Medium,” Medium, Nov. 30, 2024. [Online]. Available: https://ogre51.medium.com/fastapi-an-intro-e057dc6be20f
- Transkriptor, “¿Cuánto tiempo se tarda en transcribir un audio de 1 hora de duración? - Transkriptor,” Transkriptor, Jan. 17, 2024. https://transkriptor.com/es/cuanto-tiempo-transcribir-audio-de-1-hora/
- “▷ Diagrama de componentes. Teoría y ejemplos,” DiagramasUML.com, Nov. 15, 2024. https://diagramasuml.com/componentes/
