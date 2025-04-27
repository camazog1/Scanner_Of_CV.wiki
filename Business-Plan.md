# 1. Business Plan

## 1.1. Executive Summary
### 1.1.1. Business Description
HireLens is a technology company focused on optimizing the resume digitization process. Its solution do something others app not, allows converting handwritten documents via a scanner into JSON files with a standard schema, facilitating their storage in databases and their integration into employment platforms such as Magneto.

It operates through an API that receives images or PDF files of resumes and returns the structured information in a format compatible with recruitment systems. The business model is based on a charge-per-use system, where customers pay according to a defined number of API calls. 

Hirelens is initially targeting a local market, with plans for future expansion. The project is currently under development.

### 1.1.2. Founders/Management Team
HireLens is developed by a team of students with different skills in software development, design and project management. Each member brings their expertise in different areas:
**Name** | **Institutional Email** | **Role**
--- | --- | ---
Carlos A. Mazo Gil | camazog1@eafit.edu.co | SCRUM Master / Developer
Juan Diego Acuña | jdacunag@eafit.edu.co | UI/UX / Architect / Developer
David Lopera Londoño | dloperal2@eafit.edu.co | Tester / Developer
Camilo Monsalve Montes | cmonsalvem@eafit.edu.co | Designer / Developer
Jose Alejandro Tordecilla | jatordeciz@eafit.edu.co | Designer / Architect / Developer

- **Software Development and Architecture:** Juan Diego Acuña and Jose Alejandro Tordecilla contribute their expertise in software architecture, ensuring a scalable and efficient structure for the application.

- **Agile Management and Coordination:** Carlos Alberto Mazo Gil, as the SCRUM Master, is responsible for organization and agile workflow, ensuring team productivity and goal achievement.

- **User Interface and User Experience (UI/UX) Design:** Camilo Monsalve Montes and Juan Diego Acuña work on usability and visual design, ensuring that the platform is intuitive and appealing to users.

- **Testing and Quality Control:** David Lopera Londoño leads system testing, ensuring product quality and early detection of errors.

- **Integration and Full-Stack Development:** All team members have development experience, enabling collaboration in implementing key functionalities.

The project is supported by advisors who guide its development:
|**Name** | **Role** |
| --- | --- |
|Miguel Marín (Magneto) | Product Owner|
|Luis Miguel Mejía Suárez | Integrator Project 2 course teacher.|


From this combination of skills, the HireLens team can approach development comprehensively, ensuring a functional, well-designed product aligned with recruiters' needs.
### 1.1.3. Product/Services

At Hirelens we offer an API specialized in the transcription of handwritten resumes to a standardized JSON format, allowing their easy storage and use in employment platforms. 

Therefore, HireLens delivers a product based on a scanner that achieves what other scanners on the market have not: extracting text that is not entirely legible. It is designed specifically for the working class, enabling the collection of CV information from individuals with great potential who may lack the tools to effectively showcase their skills.

In addition, we offer the following services:

* **Scalable usage plans:** cost per API call decreases as monthly volume increases.
* **Support plans:** Technical assistance for the implementation and use of the API.
* **Custom APIs:** Customized versions can be developed for specific needs, such as modifications to the data schema or additional functions. These adaptations have an extra cost and the per-call charging model is maintained.

### 1.1.4. Target Market
HireLens is primarily designed for recruiting companies that need to digitize handwritten resumes, particularly those operating in face-to-face hiring processes where candidates often submit handwritten CVs.
HireLens is initially designed for recruiting companies that need to digitize handwritten resumes. The first potential customer is Magneto, a company seeking to use the API to streamline candidate registration during on-site recruitment events. However, the API will also be available to staffing agencies, job platforms, and HR departments that need structured data from handwritten resumes.

Our product/service would not be limited to local companies; it can be extended to multiple recruiting firms across Latin America that require the offered technology. Additionally, there is no restriction on the type of business that can use HireLens  whether small or large-scale, it can facilitate a task that occurs regardless of the business context.

From a demographic standpoint, both at Magneto’s level and in a broader sense, the target audience consists of HR professionals and talent recruiters, typically ranging from 25 to 50 years old. While some are familiar with technology, many others require an easy-to-use, intuitive application that enhances efficiency and agility.

Then, from educational background, most potential users of HireLens fall into the following profiles:

🧠 **Professionals in Organizational Psychology**

🧑‍💼 **Business Administrators**

👩‍💻 **Recruiters who are part of a company but primarily rely on soft skills**

🧩 **Entrepreneurs and small business owners looking for employees but without a clearly defined HR role**


### 1.1.5. Competence
Analyzing the market, several solutions offering handwritten text digitization services were identified, some of which could be considered competition for Hirelens. Some of them are highlighted below:

**Pen to Print:**

 This application converts handwritten notes into editable digital text, allowing users to scan documents and transform them into digital files that can be stored and shared.

| **🦾 HireLens' Strengths Vs. Pen to Print** | **🚩 HireLens' Weakness Vs. Pen to Print** |
| --- | --- |
| Uses advanced OCR (Optical Character Recognition) technology for digitizing handwritten notes. | Focused on general-purpose digitization, without integration into recruitment platforms. |
| Easy to use and accessible for individual users. | Not optimized for structured formats like JSON. |
| Available on multiple platforms, including mobile devices. | Limited accuracy in recognizing different handwriting styles. |



**MyScript Nebo:** 

Allows users to take handwritten notes on tablets and automatically convert them into digital text, making them easy to edit and store. 

| **🦾 HireLens' Strengths Vs. MyScript Nebo** | **🚩 HireLens' Weakness Vs. MyScript Nebo** |
| --- | --- |
| Advanced handwriting recognition with an intuitive interface | Designed for education and personal productivity, not the HR sector |
| Ideal for note-taking and converting handwritten content into digital text | Lacks an API for integration with recruitment systems |
| Compatible with tablets and digital pens, improving conversion accuracy | Does not structure data into reusable formats such as JSON |

**Affinda:** 

Offers a resume parser that extracts data from documents in 56 languages, ensuring highly accurate parsing results. 

| **🦾 HireLens' Strengths Vs. Affinda** | **🚩 HireLens' Weakness Vs. Affinda** |
| --- | --- |
| Features an AI-powered resume parser | Not designed for handwritten document transcription |
| Supports data extraction from resumes in 56 languages, expanding its market reach | Requires the input document to already be digital |
| Automatically structures data from digital resumes | While it structures data, it does not provide a specialized solution for recruiters dealing with handwritten resumes |

**Parseur:** 

This data extraction software with artificial intelligence converts documents into structured data that can be easily reused in other applications. 

| **🦾 HireLens' Strengths Vs. Parseur** | **🚩 HireLens' Weakness Vs. Parseur** |
| --- | --- |
| Uses AI-based data extraction to structure information. | Not focused on digitizing handwritten documents |
| Integrates with tools and platforms through automation | Primarily used for business workflow automation, such as email and invoice processing |
| Processes multiple document types, such as invoices, emails, and forms | Not designed to extract handwritten resume data specifically and converting it into JSON |

**CamScanner:**

| **🦾 HireLens' Strengths Vs. CamScanner** | **🚩 HireLens' Weakness Vs. CamScanner** |
| --- | --- |
| Scanning and general digitization of documents with OCR | Not designed for transcribing resumes into structured formats |
| Converts documents into editable text or PDF | Does not offer structured output in JSON or integration with recruitment platforms |

Although these tools offer optical character recognition (OCR) and handwritten text scanning functionalities, Hirelens' value proposition differentiates itself by focusing specifically on the transcription of handwritten resumes into a standardized JSON format, optimizing their integration into employment platforms. This specialization in the processing of handwritten resumes and the offer of a customizable API according to the client's needs represent competitive advantages in the market.

### 1.1.6. Short and Long Term Goals

#### 1.1.6.1. Short Term Goals (1-6 months)
* Launch the Hirelens API and ensure its stable operation.
* Develop a web application that integrates the API and serves as a demonstration of the service.
* Establish a first collaboration with Magneto and evaluate its use in real scenarios.
* Optimize text recognition and conversion to JSON to improve accuracy.

#### 1.1.6.2. Long Term Goals (2-10 years)
* Expand the customer portfolio and offer the API to more recruiting companies.
* Explore AI-based improvements to make OCR more accurate and adaptive.
* Allow customization of the JSON schema according to each client's needs.
* Evaluate national and international expansion.


## 1.2. Business Description
### 1.2.1. History and Background

HireLens was born as an initiative within the Integrator Project 2 course, in response to a need identified by Magneto, a recruitment company. During the process, a recurring problem was detected in the digitization of handwritten resumes, which generated slow and inefficient processes in candidate management.

HireLens' objective is to automate the transcription of handwritten resumes into a structured JSON format, facilitating their storage in databases and their use in employment platforms.

The challenge of digitizing handwritten resumes is particularly significant in Latin America, where many job seekers still rely on paper documents due to limited access to technology. Traditional digitization methods, such as manual transcription or generic OCR software, often fail to capture incomplete, unclear, or informal handwriting, leading to errors and inefficiencies in recruitment processes. HireLens was created to bridge this gap and to make a big step in the digitalization, providing an automated and scalable solution that ensures accurate data extraction and seamless integration into modern hiring systems.

Historically, there are three key milestones in the development of software and companies for handwritten text recognition:

💾 **OCR (Optical Character Recognition) - 1950s:** Optical Character Recognition (OCR) is the fundamental technology behind the digitization of printed and handwritten text.

In 1954, IBM developed one of the first OCR systems to recognize characters in printed documents. After this, various software implementations emerged, making it possible to digitize documents across multiple industries, facilitating the conversion of books, newspapers, and physical forms into editable digital files.

📝 **Evernote (2008):** Evernote was one of the first applications to integrate advanced OCR technology to convert handwritten notes into digital text. Its app allowed users to take photos of handwritten notes and search within the text without the need for manual transcription.

📤 **Google Lens (2017):** Google Lens took handwritten text digitization to the next level by integrating artificial intelligence (AI). This made it easier to quickly convert handwritten notes into editable documents without requiring specialized software.

### 1.2.2. Mission and Vision
#### 1.2.2.1. Mission
Hirelens aims to automate and optimize the digitization of handwritten resumes, transforming them into a structured format that facilitates their storage and use in recruitment platforms. Through our API, we seek to streamline the selection processes, reducing time and errors in manual transcription.

#### 1.2.2.2. Vission
We project ourselves as the standard solution for resume digitization in the recruitment industry, offering an API that is accurate, efficient and adaptable to different business needs. In the long term, we seek to expand our service nationally and internationally, incorporating advanced artificial intelligence technologies to improve the accuracy and personalization of the service.

### 1.2.3. Values
* **Efficiency:** We optimize the processing of resumes to speed up the selection process.

* **Innovation:** We incorporate advanced technology to improve data digitalization and structuring.

* **Accuracy:** We focus on providing reliable and high quality transcription results.

* **Adaptability:** We allow customization of the service according to the needs of each client.

* **Commitment:** We work to offer solutions that improve the experience of both companies and candidates.

* **Responsibility:** We will ensure that our solution follows a usage criteria that aligns with moral values and supports business growth for end users.

## 1.3. Market Analysis
### 1.3.1. Market Investigation
In Colombia, digital transformation has become relevant in various sectors, including human resources management. The digitization of documents, such as resumes, is essential to streamline recruitment and selection processes. Although there are digitization initiatives in educational institutions and companies, the supply of solutions specialized in the transcription of handwritten resumes into structured formats is limited.

According to the 2023 Digital Progress and Trends Report by Colombia Inteligente, the country has experienced significant growth in the adoption of digital technologies. This growth has resulted in increased electricity consumption and greenhouse gas emissions, indicating an expansion in the use of digital technologies across various sectors.

The Digital Economy Diagnostic for Latin America and the Caribbean by the World Bank highlights that Colombia has emerged as a leader in the region’s digital landscape, hosting 12.8% of Latin America and the Caribbean's digital companies. This progress reflects an ongoing digital transformation, with 63% of the population using the Internet in 2022, compared to 38% in 2014.

Globally, solutions like Google Lens and Microsoft OneNote have integrated OCR (Optical Character Recognition) and AI-driven NLP for text recognition, demonstrating the potential of these technologies for HR processes. However, these tools are not specifically designed for structured resume transcription, highlighting an opportunity for HireLens to provide an optimized solution tailored to recruiters' needs.

In the Colombian market, there are companies that offer transcription and document management services. For example, Transcripciones Transcript specializes in manually transcribing audio into text in Spanish, ensuring accuracy and confidentiality.

Another notable company is Copywrite Colombia, which provides high-quality official translation services at competitive prices, addressing the need for precise translations in various sectors.

Additionally, Organización Excelencia S.A.S offers text translation services, simultaneous and consecutive interpretation, as well as language programs with real-time instructors.

However, it is crucial to address challenges related to the accuracy of these technologies in recognizing different handwriting styles and ensuring the confidentiality of transcribed information.

### 1.3.2. Market Segmentation
HireLens' target market can be segmented into the following key groups, each with specific needs and challenges:

#### 1.3.2.1. Recruitment and Selection Companies
💭 **Needs:** These organizations handle large volumes of resumes and require efficient solutions for digitizing and processing handwritten documents. Automating this process with AI-powered OCR and NLP technologies can reduce manual effort and improve candidate evaluation.

📈 **Market Data:** In Colombia, the recruitment industry is growing rapidly. According to the Latin American Recruitment Trends Report, 74% of companies prioritize digital transformation in HR processes.

#### 1.3.2.2. Government Entities
💭 **Needs:** Government agencies responsible for hiring public employees must maintain organized, digital records of job applicants. They also require high levels of security and compliance with document management regulations.

📈 **Market Data:** The Colombian Civil Service Commission processes thousands of applications annually for public job openings. A solution like HireLens can optimize document handling and reduce errors in transcription.

#### 1.3.2.3. Educational Institutions and Career Services
💭 **Needs:** Universities and technical institutions receive a large number of student applications, often including handwritten resumes for scholarships, internships, or exchange programs. A digitization tool can improve administrative efficiency.

📈 **Market Data:** With over 300 higher education institutions in Colombia and thousands of applicants each year, digital solutions can significantly streamline admissions processes.

#### 1.3.2.4. Document Management and Archiving Companies
💭 **Needs:** Organizations specializing in document digitization and archiving need reliable tools to transcribe handwritten records into structured formats. HireLens can provide an adaptable API that integrates into their existing systems.

📈 **Market Data:** The document management industry in Colombia is expected to grow significantly, driven by digital transformation and legal compliance requirements for digital archiving.

#### 1.3.2.5. Legal and Financial Sectors
💭 **Needs:** Law firms and financial institutions process numerous handwritten documents, including contracts, agreements, and forms. Automating transcription can improve accuracy and reduce processing time.

📈 **Market Data:** According to the Superintendencia Financiera de Colombia, the banking sector has been increasingly adopting AI-driven solutions for document processing, highlighting a key opportunity for HireLens.

### 1.3.3. Target Clients
Initially, the focus is on recruitment companies such as Magneto, which are looking for solutions to digitize handwritten resumes and improve efficiency in their selection processes. In the specific case of Magneto, the API is aimed at facilitating the work of its on-site staff, who deal with candidates who bring their resumes in physical format. By implementing this technology, the transcription of documents is streamlined, allowing on-site staff to concentrate their efforts on magneto's main idea, which is to get them to apply for jobs.

In the specific case of Magneto, the API is designed to facilitate the work of on-site staff who interact directly with job seekers. These staff members often face time constraints when manually transcribing resumes, which can lead to bottlenecks in processing applications. By implementing this technology, document transcription is automated, significantly reducing processing times and minimizing human errors.

Moreover, recruiters in these companies as Magneto does, prioritize solutions that integrate seamlessly with existing applicant tracking systems and provide structured data for better candidate evaluation. They value tools that enhance efficiency, improve the accuracy of candidate information, and allow them to focus on higher-value tasks, such as conducting interviews and assessing soft skills.

Beyond recruitment firms, government agencies and educational institutions also represent key customer segments. Government employment agencies, for instance, require reliable digital records of applicants for public sector jobs, ensuring transparency and compliance with hiring regulations.

In conclusion, target clients such as Magneto and similar recruitment companies require technology that enables efficiency and optimization in extracting information from resumes. However, HireLens can extend to many more horizons and other types of companies with similar needs.

### 1.3.4. Competitive Analysis
The handwritten document digitization and analysis market has several technological solutions that seek to optimize the conversion of handwritten text into editable digital formats. Although Hirelens focuses on the transcription of handwritten resumes into a structured JSON format for integration into databases and recruitment platforms, there are competitors with similar functionalities in other contexts.

#### 1.3.4.1. Direct & Indirect Competitors

**Pen to Print ([pen-to-print.com](http://pen-to-print.com/)):**

This application allows users to convert handwritten notes into editable digital text. Its focus is on digitizing handwritten documents, facilitating their storage and sharing.

🦾 **Strengths:**

* Uses advanced OCR (Optical Character Recognition) technology for digitizing handwritten notes.

* Easy to use and accessible for individual users.

* Available on multiple platforms, including mobile devices.

🚩 **Weaknesses:**

- Focused on general-purpose digitization, without integration into recruitment platforms.

- Not optimized for structured formats like JSON.

- Limited accuracy in recognizing different handwriting styles.

**MyScript Nebo ([nebo.app](https://www.nebo.app/es)):**

An application designed for taking handwritten notes on digital tablets, with automatic conversion capability to digital text

🦾 **Strengths:**

- Advanced handwriting recognition with an intuitive interface.

- Ideal for note-taking and converting handwritten content into digital text.

- Compatible with tablets and digital pens, improving conversion accuracy.

🚩 **Weaknesses:**

- Designed for education and personal productivity, not the HR sector.

- Lacks an API for integration with recruitment systems or other systems.

- Does not structure data into reusable formats such as JSON.

**Affinda ([affinda.com](http://affinda.com/)):**

This software provides an artificial intelligence-based resume parser, with the ability to extract data from documents in 56 languages

🦾 **Strengths:**

- Features an AI-powered resume parser.

- Supports data extraction from resumes in 56 languages, expanding its market reach.

- Automatically structures data from digital resumes.

🚩 **Weaknesses:**

- Not designed for handwritten document transcription.

- Requires the input document to already be digital.

- While it structures data, it does not provide a specialized solution for recruiters dealing with handwritten resumes.

**Parseur ([parseur.com](http://parseur.com/)):**

A data extraction software with artificial intelligence that converts documents into structured data reusable in other applications.

🦾 **Strengths:**

- Uses AI-based data extraction to structure information.

- Integrates with various tools and platforms through automation.

- Processes multiple document types, such as invoices, emails, and forms.

🚩 **Weaknesses:**

- Not focused on digitizing handwritten documents.

- Primarily used for business workflow automation, such as email and invoice processing.

- Not designed to extract handwritten resume data specifically.

## 1.4. Product or Service
### 1.4.1. Product/Service Description
HireLens is an advanced API designed to automate the transcription of handwritten resumes into a structured JSON format, enabling seamless integration with recruitment platforms. By leveraging optical character recognition (OCR) and natural language processing (NLP), HireLens extracts key information from resumes, ensuring consistency, accuracy, and efficiency in digital hiring processes.

Unlike traditional document scanners, HireLens goes beyond simple OCR by recognizing and structuring text that is partially illegible or written in diverse handwriting styles, making it ideal for talent acquisition and HR technology solutions.

#### 1.4.1.1. Key Features and Functionalities

**Handwriting Recognition & Data Structuring:**

- Converts handwritten resumes into structured JSON format following the JSON Resume Schema.

- Ensures high accuracy in text recognition and data extraction.

**Seamless ATS Integration:**

- Compatible with Applicant Tracking Systems (ATS) and recruitment platforms.

- Eliminates manual data entry, reducing administrative workload.

**Multi-Format Input & Output:**

- Accepts scanned images (JPEG, PNG) and PDF files.

- Returns structured JSON output, ensuring interoperability with various HR systems.

**Scalable API & Cloud-Based Processing:**

- High-speed processing, capable of handling bulk resume uploads.

- Secure cloud infrastructure to ensure data privacy and compliance.


#### 1.4.1.2. How It Works?

**1️⃣ Input:**

- The API receives a scanned image (JPEG, PNG) or PDF of a handwritten resume.

- Users can also capture images directly via the HireLens application.

**2️⃣ Processing:**

- OCR and NLP analyze the document, extracting structured data such as name, contact details, work experience, skills, and education.

**3️⃣ Output:**

- The processed resume is returned in structured JSON format, ready for ATS integration.

#### 1.4.1.3. Key Benefits for Clients

- **Time Efficiency:** Automates the resume digitization process, reducing manual data entry time.

- **Improved Accuracy:** AI-driven OCR enhances data extraction quality, reducing errors caused by manual transcription.

- **Scalability:** Adaptable to small businesses, recruitment agencies, and large enterprises, handling thousands of resumes efficiently.

- **Data Security & Compliance:** Secure API infrastructure ensures confidentiality and compliance with data protection regulations.

#### 1.4.1.4. Business Model
HireLens operates on a pay-per-use API model, allowing flexible pricing based on API usage:

**💰 Flexible Pricing Tiers:** Higher usage leads to lower per-call costs.

**⚙️ Customization Services:** Clients can request schema modifications or additional features for an extra fee.

**📊 Enterprise Solutions:** Businesses can integrate HireLens into their HR workflows, enabling automated resume processing at scale.


### 1.4.2. Value Proposition

HireLens is the only API specialized in transcribing handwritten resumes into a structured JSON format, ensuring seamless integration with applicant tracking systems (ATS) and recruiting platforms as Magento is. Unlike generic OCR tools, HireLens provides structured data extraction, eliminating the need for manual processing and significantly improving accuracy and efficiency.

**How HireLens Solves Magneto Problem?:**

- Reduces time and costs associated with manual resume transcription.

- Enables automated processing, allowing recruiters to focus on talent selection rather than data entry.

- Uses advanced handwriting recognition technology to minimize errors, in our case we use Google Cloud Vision.

- Recognizes partially illegible handwriting, ensuring better data retrieval than traditional OCR solutions.

- Outputs structured data in JSON format, making it compatible with ATS, HR platforms, and custom recruitment software.

- Reduces the technical effort required for implementation.

- Flexible pricing model: Small and large businesses can use the API on-demand, adapting to their hiring needs. We start with Magneto, but we aim high.

- Companies can modify the API’s schema to fit their internal hiring processes or with them database structure as Magneto will do.

### 1.4.3. Product Life Cycle
**1️⃣ Developmental (0-6 months)**

- a. Optimization of the handwriting recognition model.

- b. Internal testing and testing with pilot clients (such as Magneto).

- c. Development of a complementary web application.

**2️⃣ Launch and Adoption (6-12 months)**

- a. Official release of the API.

- b. Expansion to more recruiting companies.

- c. Refinement of the technology based on customer feedback.

**3️⃣ Growth and Expansion (1-2 years)**

- a. Improved recognition accuracy.

- b. Expansion into new markets.

- c. Development of additional functionality based on demand.

**4️⃣ Maturity and Diversification (+2 years)**

- a. Implementation of improvements based on artificial intelligence.

- b. Possibility of extending the service to other sectors with similar needs.

## 1.5. Implementation
### 1.5.1. Schedule

#### 1.5.1.1. 📌 Phase 1: API Optimization and Testing (Weeks 1-8)

| **Week** | **Goal** |
| --- | --- |
|Week 1-2 | Improve text recognition accuracy for different handwriting styles |
| Week 1-2 | Train and refine the model using diverse handwritten CV samples. |


| **Week** | **Goal** |
| --- | --- |
| Week 3-4 | Develop the API for text extraction and conversion into structured JSON format |
| Week 3-4 | Deploy the API in a test environment for early validation |
| Week 3-4 | Run internal tests on different handwriting samples |

| **Week** | **Goal** |
| --- | --- |
| Week 5-6 | Run internal tests on different handwriting samples |
| Week 5-6 | Develop error-handling and security measures |


| **Week** | **Goal** |
| --- | --- |
| Week 7-8 | Test API accuracy with real-world handwritten CVs |
| Week 7-8 | Create detailed API documentation for developers and users |
| Week 7-8 | Create the web app demo |



#### 1.5.1.2. 📌 Phase 2: Web Application Development & Integration (Weeks 9-14)

| **Week** | **Goal** |
| --- | --- |
| Week 9-10 | Web Interface Design & Backend Connection |
| Week 9-10 | Integrate API for real-time processing and conversion |

| **Week** | **Goal** |
| --- | --- |
| Week 11-12 | Conduct usability testing with Magneto recruiters |
| Week 11-12 | Optimize processing speed for bulk CV uploads |
| Week 11-12 | Identify and fix UX/UI issues based on feedback |

| **Week** | **Goal** |
| --- | --- |
| Week 13-14 | Implement access control and authentication |
| Week 13-14 | Validate API reliability for high-volume processing |


#### 1.5.1.3. 📌 Phase 3: Beta Launch & Market Readiness (Weeks 15-17)

| **Week** | **Goal** |
| --- | --- |
| Week 15-16 | Integrate all system components (OCR, NLP, API, web interface) |
| Week 15-16 | Perform large-scale testing with different recruitment agencies (Magneto) |

| **Week** | **Goal** |
| --- | --- |
| Week 17 | Release the MVP beta version to select Magneto recruiters for real-world usage |
| Week 17 | Gather final feedback and implement necessary improvements |

### 2.5.2. Key Milestones

**Finalization of Transcription Model and Initial Testing (Month 1)**

* Development and refinement of the handwritten text recognition model.

* Internal testing with a diverse dataset to improve accuracy.

* Validation against industry benchmarks to ensure competitive performance.

**Implementation of Standard JSON Schema and API Optimization (Month 2)**

* Definition of a structured JSON format compatible with recruitment platforms.

* Optimization of API response time and scalability improvements.

* Security assessment to ensure data protection and compliance.

**Deployment of API in Production and Initial Client Testing (Month 3)**

* Server setup and API hosting for real-world usage.

* Onboarding of initial test clients (e.g., Magneto) to collect feedback.

* Iterative improvements based on performance and user experience data.

**Launch of Web Portal and Market Entry with Magneto (Month 4)**

* Development of a web interface for API management and documentation.

* Official launch campaign targeting recruitment agencies and HR professionals.

* Performance monitoring and adaptation based on first-month adoption metrics
### 1.5.3. Necessary Resources
| **Necessary Resource** | Explanation of the Resource| **Justification of Each Resource** |
| --- | --- | --- |
| **Technological Infrastructure** | Cloud servers to deploy the API, ensuring scalability and availability |  Necessary for hosting and running the API efficiently and to make almost every functionality | 
| **Development and Tools** | Programming languages and frameworks such as Python (FastAPI) for backend development, Cloud Vision API for OCR processing, and Deepseek for Natural Language Processing (NLP). Additionally, databases are required for temporary storage of extracted information | The selected programming languages and frameworks are optimal for fast and efficient processing of resumes, ensuring accurate data extraction and transformation |
| **Collaboration and Management** | Platforms like GitHub for version control, task tracking, and team collaboration | Is essential for collaborative development, maintaining code integrity, and tracking progress | 
| **Human Resources** | A multidisciplinary team of students specializing in software development, UI/UX design, and project management. The project is further supported by advisors, including a university professor and a Magneto Product Owner, ensuring guidance and industry alignment | A skilled team is required to develop, refine, and deploy the application while receiving guidance from experienced professionals |
| **Testing and Validation** | Access to test data, including handwritten resumes, for validating OCR accuracy and NLP processing | Critical for validating the performance of OCR and NLP models, ensuring that extracted resume information is accurate and meaningful for recruiters |
## 1.6. Risks and Contigencies
### 1.6.1. Risk Analysis & Contingency Strategies

**OCR vendor dependency:**

| **Risk** | **Strategy** |
| --- | --- |
| OCR API failures, cost or service quality changes | Evaluate multiple vendors and have alternative options ready to migrate if necessary |

**Transcription accuracy:**

| **Risk** | **Strategy** |
| --- | --- |
| Errors in conversion of hard-to-read manuscripts | Implement validations and correction rules within our API to improve data structuring |

**Low initial demand:**

| **Risk** | **Strategy** |
| --- | --- |
| Few companies interested in adopting the API in the first months | Keep operational costs low, offer free trials and customization to attract customers |

**Scalability and infrastructure costs:**

| **Risk** | **Strategy** |
| --- | --- |
| Sudden increase in users exceeding service capacity | Start with scalable cloud infrastructure and adjust according to demand |

**Competition from established solutions:**

| **Risk** | **Strategy** |
| --- | --- |
| Companies with more resources may offer similar solutions | Focus on the local market and differentiate with customization and affordable prices |


## 1.7. Marketing and Sales Strategy
### 1.7.1. 📢 Marketing Plan

The objective of the marketing plan is to position HireLens as an innovative and reliable tool for digitizing handwritten resumes and extracting structured information for recruitment processes. A multichannel strategy will be used, targeting primarily HR companies, freelance recruiters, and job platforms. We will also focus our attention on providing an accessible, easy interface for companies of all types.

#### 1.7.1.1. Target Audience

* Recruitment agencies that process non-standardized resumes.

* HR departments in medium to large companies.

* Local governments or public employment agencies.

* Freelancers and headhunters seeking faster resume analysis.

#### 1.7.1.2. Promotion Channels

**a. Digital Marketing:**

* **Social Media Campaigns:** LinkedIn (B2B focus), Instagram (educational and visual content), and Twitter (trends and product updates).

* **SEO & SEM:** Optimizing the HireLens landing page and running paid campaigns via Google Ads and LinkedIn Ads.

* **Email Marketing:** Automated campaigns targeting segmented mailing lists (focused on HR firms).

**b. Content Marketing:**

* Blogs and articles on AI in hiring and recruitment.

* Real user case studies demonstrating HireLens' impact.

* Forums with HR and tech experts.

**c. Events Participations:**

* Attending tech and HR fairs such as ExpoCapital Humano or Talent Summit.

* Presenting at university innovation events or startup accelerators (EAFIT Enviorement: such as Nodo, Expogerenciar, Coin).


### 1.7.2. 💼 Sales and Distribution
HireLens will use a hybrid sales strategy, combining direct sales, software-as-a-service (SaaS), and freemium models to reach a broad user base.

#### 1.7.1.1. Distribution Model
**a. Direct Web Platform:**

HireLens will be offered as a SaaS product, accessible via web browsers. Users will be able to register and use a free version with limits.

**b. API Calls:**

Allow users, whether companies or individuals, to access API calls and charge for making a certain number of these calls.

**c. API Integrations:**

HireLens will offer a well-documented API for external platforms (ATS systems or job portals) to integrate our core functionality.

**d. Strategic Partnerships:**

* With HR consulting firms.

* With educational institutions training HR professionals.

* With public employment agencies.

#### 1.7.1.2. Sales and Support Team

* **Sales Representative:** Focused on acquiring enterprise-level clients.

* **Technical Support:** Helps users with API integration and product usage.

* **Community Manager:** Manages social media presence and new user engagement.

### 1.7.3. 💰 Pricing Strategy
The pricing strategy is designed to be flexible and accessible to different client segments while remaining competitive in the market. We propose a two-phase model, adaptable to both early-stage growth and future expansion.

#### 1.7.3.1. 🧩 Phase 1: Modular Service Pricing – API vs. Full Integration
As a growing company, HireLens will initially offer two distinct service options to provide flexibility for different client profiles:

🗄️ **API Access Only**

**Description:** Clients can purchase direct access to the core API, which performs OCR on handwritten resumes and outputs the extracted data in JSON format.

**Target Audience:** Tech-savvy companies, HR platforms, or developers with internal teams capable of adapting and integrating the API themselves.

**Benefits:**

* Lower cost.

* Greater control over implementation.

**Limitations:**

* Requires technical expertise on the client side.

* No customization or support for integration provided.

🛠️ **API + Custom Integration Service**

**Description:** HireLens will not only provide the API but also offer a tailored integration service that adapts our technology to the client’s platform or workflow.

Target Audience: Non-technical HR departments, small firms, or clients who want a plug-and-play experience.

**Benefits:**

* Turnkey solution.

* Technical support and onboarding provided.

**Limitations:**

* Higher cost due to the development and support efforts.

* Longer implementation timelines depending on system complexity.

#### 1.7.3.2. 📈 Phase 2: Growth-Based Transition to Freemium Model

If HireLens gains traction and establishes a significant user base, we plan to adopt a Freemium SaaS model that will allow greater accessibility and recurring revenue.

* 1️⃣ **Free Tier:** Limited document processing (10 resumes/month) — ideal for individual recruiters or testing purposes.

* 2️⃣ **Starter Tier:** ~$39.99/month for up to 50 documents.

* 3️⃣ **Business Tier:** ~$89.99/month for 500 documents and basic API access.

* 4️⃣ **Enterprise Tier:** Custom pricing with unlimited access, advanced features, analytics, and priority support.

## 1.8.💲Finance
### 1.8.1. 📊 Financial Projections
HireLens' financial projections are geared toward covering the initial development stage, launching the product to market, and progressively scaling with a hybrid revenue model.

### 1.8.1.1. 🔙 Pre-operation Budget

| CATEGORIES                  | SOURCES                                        | TOTAL (USD)     |
|-----------------------------|------------------------------------------------|-----------------|   
| **Personnel**               |                                                |                 |
| Cost of salaries or compensations (x5) for HireLens team members and advisory support from Magneto.                            | Own (HireLens team) and Magneto                | $ 7.500         |    
| **Equipment**               |                                                |                 |
| Hardware devices needed for the development and testing of the API and platform application.                           | Own (HireLens team) and Magneto                | $ 3.000         |
| **Software**                |                                                |                 |
|  Licenses for development tools (FastAPI, Cloud Vision API, Deepseek), design software, and productivity applications.                           | Own (HireLens team) and Magneto                | $ 2.000         |
| **Materials**               |                                                |                 | 
| Physical materials necessary for workshops such as CVs printed and paper.                            | Own (HireLens team) and Magneto                | $ 500           | 
| **Field Trips**             |                                                |                 |
| Transportation and minor expenses for meetings and discovery activities with Magneto.                          | Own (HireLens team) and Magneto                | $ 100           | 
| **Bibliographic Material**  |                                                |                 |
|  Market research reports related to OCR, NLP, and recruitment technologies.                           | Own (HireLens team) and Magneto                | $ 300         | 
| **Publications, Patents or Software Registry** |                             |                 |  
| Registration of intellectual property rights, software copyrights, and costs associated with legal filings to protect HireLens technology.                           | Own (HireLens team) and Magneto                | $ 3.500         |                                                                                 
| **Technical Services**      |                                                |                 |
| External technical consulting, expert services necessary for system optimization, security validation and maintenance                            | Own (HireLens team) and Magneto                | $ 1.000         |  
| **Travel**                  |                                                |                 |   
| Travel expenses related to attending innovation events, recruitment fairs, or potential partners, advisors, and initial customer relevant to the project.                            | Own (HireLens team) and Magneto                | $ 800           |        
|                             |                                                |                 |             
| **TOTAL USD**                   |                                                |  **$ 18.700 USD**   |
|                             |                                                |                 |         
| **TOTAL COP**                   |                                                | **$ 79'375.800 COP**|

### 1.8.1.2. ⚙️ Operation Budget

* **Fixed Costs:**

Fixed Costs | Monthly Value (USD) | Description
-- | -- | --
Backend developer salary (x6) | $9.000 | Compensation for six backend developers which build and do maintenance to the core AI algorithms, database structure, API development, etc; for the HireLens platform.
UI/UX designer salary (x3) | $3.600 | Salaries for three UI/UX designers who create the user interface, develop the user experience flow, design visual elements, and ensure the platform is intuitive and accessible across devices.
Hosting and cloud services | $1.500 | Expenses for cloud infrastructure, servers, data storage and computing resources required to host the HireLens application, process API calls, and maintain optimal performance.
Software licenses and external APIs | $1,000 | Costs for third-party software, development tools, libraries, frameworks, and external API services needed for development, testing, and integration with other platforms.
Basic advertising and social media | $500 | Budget for digital marketing campaigns, content creation, social media presence, and promotional activities.
Legal and accounting costs | $1.500 | Expenses for legal services (contract reviews, terms of service, privacy policies, intellectual property protection).
Coworking or office rental | $2.000 | Cost for physical workspace, including utilities, internet, and basic office amenities for the development and business teams.
**TOTAL:** | 19.100 USD

* **Variable Costs:**


Variable Costs (per consumer) | Value (USD) | Description
-- | -- | --
Incremental CV Parsing API | $0.30 | Cost incurred each time a consumer's CV is processed through the parsing API, which extracts relevant information and formats it for the HireLens system.
Additional Storage for Processed CVs | $0.30 | Storage costs for maintaining each processed CV in the cloud database, including backups and secure access.
Digital Payment Fees | $0.05 | Transaction fees charged by payment processors for each subscription or service payment received.
Personalized Technical Support | $0.50 | Cost of providing customized technical assistance and user support on a per-consumer.
Automated Emails/Notifications | $0.10 | Cost of sending automated communications, alerts, status updates, and other notifications to users through email or app notifications.
**TOTAL:* | $1.35 | 


### 1.8.1.3. 🦾 First Year of Operation

**Type of product or service to be offered and sales value per unit or customer:**


Product or Service | Value per Unit or Client | Description
-- | -- | --
HireLens API (package of 50 calls) | $10 | Access to HireLens AI capabilities through direct API integration. Each package includes 50 API calls that can be used for resume scanning, candidate evaluation, or other HR automation functions. Ideal for companies with existing HR systems wanting to add AI capabilities.
Individual HireLens API license per company | $199 monthly (approx.) | Unlimited API access for a single company with reasonable usage limits. This license allows organizations to fully integrate HireLens capabilities into their existing workflows and systems without worrying about per-call costs.
Custom integration service | $30 per hour (approx.) | Professional services provided by the HireLens technical team to help integrate the platform with existing HR systems, ATS platforms, or company workflows. Includes one training session and personalized implementation support. Additional training sessions available for purchase.
HireLens Freemium Membership | Free (with limited features) | Basic access to the HireLens platform with limited functionality. Includes a restricted number of candidate evaluations per month and basic reporting. Perfect for small businesses or those wanting to test the platform before committing.
HireLens Premium Membership | $39 monthly (approx.) | Full access to the standard HireLens platform including AI-powered resume screening, candidate matching, interview question generation, and basic analytics. Suitable for small to medium-sized businesses with regular hiring needs.
HireLens Business Membership | $89 monthly (approx.) | Enhanced platform access with additional features such as advanced analytics, team collaboration tools, custom evaluation criteria, and priority support. Designed for growing businesses with dedicated HR departments.
HireLens Enterprise Membership | $199 monthly (approx.) | Complete platform solution with unlimited users, dedicated account management, advanced security features, custom integrations, white-labeling options, and comprehensive analytics and reporting. Tailored for large organizations with complex hiring processes.


**Projection in the first year of operation:**

* **First six Months:**

 |Month | 1 | 2 | 3 | 4 | 5 | 6 | 
|------------------- | -- | -- | -- | -- | -- | -- | 
|**Estimated clients or sales:** | 2 | 3 | 4 | 5 | 6 | 8 |
|Monthly estimate of the number of clients using HireLens services during the first year |   |   |   |   |   |   |   |   |   |   |   |  |
|**Revenue:** | $200 | $300 | $400 | $500 | $600 | $800 | 
|Estimated monthly income based on services sold (API calls), subscription models, or licensing fees |   |   |   |   |   |   |   |   |   |   |   | |  
|**Expenses:** | $2.200 | $2.200 | $2.200 | $2.200 | $2.200 | $2.200 | 
|Estimated monthly costs including salaries, servers, marketing, legal fees, and operational expenses |   |   |   |   |   |   |   |   |   |   |   |  | 
|**TOTAL:** | -$2.900 | -$1.900 | -$1.800 | -$1.700 | -$1.600 | -$1.400 | 

* **Last six Months:**

Month | 7 | 8 | 9 | 10 | 11 | 12
-- | -- | -- | -- | -- | -- | --
Estimated clients or sales: | 12 | 18 | 25 | 35 | 45 | 60
Monthly estimate of the number of clients using HireLens services during the first year |   |   |   |   |   |  
Revenue: | $1.950 | $2.500 | $2.975 | $3.250 | $4.750 | $8.000
Estimated monthly income based on services sold (API calls), subscription models, or licensing fees |   |   |   |   |   |  
Expenses: | $3.000 | $3.000 | $3.000 | $3.000 | $3.200 | $3.200
Estimated monthly costs including salaries, servers, marketing, legal fees, and operational expenses |   |   |   |   |   |  
TOTAL: | -$1,050 | -$500 | $-25 | $250 | $1.550 | $4.800 USD |

$4.800 USD -> (20'375.000 COP)

### 1.8.1.4. ⚖️ Balance and Break-even Point

![Image](https://github.com/user-attachments/assets/660ca4b1-9ed8-4439-a9d4-1819571b4c00)

🔑 **Key Observations:**

*  **Delayed Monthly Break-Even Point:**

With increased expenses in the second half of the year (from $2,200 to $3,000/$3,200), the monthly break-even point has shifted from month 9 to month 10, delaying when the company begins generating positive monthly income.

* **Strong Revenue Growth in Final Quarter:**

The adjusted projection shows significantly higher revenue in the final quarter, which is essential to offset the higher operational costs while maintaining a healthy financial trajectory.

* **Negative Annual Cumulative Balance:**

Despite positive monthly profitability in later months, the annual cumulative balance remains negative, indicating HireLens will require additional funding to cover first-year losses. 

### 1.8.2.💸 Financing Needs

### 1.8.2.1. Pre-operation Budget

| CATEGORIES                  | SOURCES                                        | TOTAL (USD)     |
|-----------------------------|------------------------------------------------|-----------------|   
| **Personnel**               |                                                |                 |
| Cost of salaries or compensations (x5) for HireLens team members and advisory support from Magneto.                            | Own (HireLens team) and Magneto                | $ 7.500         |    
| **Equipment**               |                                                |                 |
| Hardware devices needed for the development and testing of the API and platform application.                           | Own (HireLens team) and Magneto                | $ 3.000         |
| **Software**                |                                                |                 |
|  Licenses for development tools (FastAPI, Cloud Vision API, Deepseek), design software, and productivity applications.                           | Own (HireLens team) and Magneto                | $ 2.000         |
| **Materials**               |                                                |                 | 
| Physical materials necessary for workshops such as CVs printed and paper.                            | Own (HireLens team) and Magneto                | $ 500           | 
| **Field Trips**             |                                                |                 |
| Transportation and minor expenses for meetings and discovery activities with Magneto.                          | Own (HireLens team) and Magneto                | $ 100           | 
| **Bibliographic Material**  |                                                |                 |
|  Market research reports related to OCR, NLP, and recruitment technologies.                           | Own (HireLens team) and Magneto                | $ 300         | 
| **Publications, Patents or Software Registry** |                             |                 |  
| Registration of intellectual property rights, software copyrights, and costs associated with legal filings to protect HireLens technology.                           | Own (HireLens team) and Magneto                | $ 3.500         |                                                                                 
| **Technical Services**      |                                                |                 |
| External technical consulting, expert services necessary for system optimization, security validation and maintenance                            | Own (HireLens team) and Magneto                | $ 1.000         |  
| **Travel**                  |                                                |                 |   
| Travel expenses related to attending innovation events, recruitment fairs, or potential partners, advisors, and initial customer relevant to the project.                            | Own (HireLens team) and Magneto                | $ 800           |        
|                             |                                                |                 |             
| **TOTAL USD**                   |                                                |  **$ 18.700 USD**   |
|                             |                                                |                 |         
| **TOTAL COP**                   |                                                | **$ 79'375.800 COP**|


### 1.8.2.2. ⚙️ Operation Budget

* **Fixed Costs:**

Fixed Costs | Monthly Value (USD) | Description
-- | -- | --
Backend developer salary (x6) | $9.000 | Compensation for six backend developers which build and do maintenance to the core AI algorithms, database structure, API development, etc; for the HireLens platform.
UI/UX designer salary (x3) | $3.600 | Salaries for three UI/UX designers who create the user interface, develop the user experience flow, design visual elements, and ensure the platform is intuitive and accessible across devices.
Hosting and cloud services | $1.500 | Expenses for cloud infrastructure, servers, data storage and computing resources required to host the HireLens application, process API calls, and maintain optimal performance.
Software licenses and external APIs | $1,000 | Costs for third-party software, development tools, libraries, frameworks, and external API services needed for development, testing, and integration with other platforms.
Basic advertising and social media | $500 | Budget for digital marketing campaigns, content creation, social media presence, and promotional activities.
Legal and accounting costs | $1.500 | Expenses for legal services (contract reviews, terms of service, privacy policies, intellectual property protection).
Coworking or office rental | $2.000 | Cost for physical workspace, including utilities, internet, and basic office amenities for the development and business teams.
**TOTAL:** | 19.100 USD

* **Variable Costs:**


Variable Costs (per consumer) | Value (USD) | Description
-- | -- | --
Incremental CV Parsing API | $0.30 | Cost incurred each time a consumer's CV is processed through the parsing API, which extracts relevant information and formats it for the HireLens system.
Additional Storage for Processed CVs | $0.30 | Storage costs for maintaining each processed CV in the cloud database, including backups and secure access.
Digital Payment Fees | $0.05 | Transaction fees charged by payment processors for each subscription or service payment received.
Personalized Technical Support | $0.50 | Cost of providing customized technical assistance and user support on a per-consumer.
Automated Emails/Notifications | $0.10 | Cost of sending automated communications, alerts, status updates, and other notifications to users through email or app notifications.
**TOTAL:* | $1.35 | 