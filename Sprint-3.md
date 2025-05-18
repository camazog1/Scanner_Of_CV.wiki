# 1. Business Plan
## 1.1. Risks and Contigencies

### 1.1.1. Risk Analysis 

We made an analysis of 8 potential risks that could affect HireLens development and operation, evaluating both their probability and potential impact:

Risk | Probability | Impact | Description
-- | -- | -- | --
**1. OCR vendor dependency** | Medium | High | HireLens core functionality relies on external OCR APIs for document processing. Any disruption in these services would directly affect our operational capability.
**2. Transcription inaccuracy** | High | Medium | Variable quality of submitted CVs and documents could result in poorly structured data, affecting analysis accuracy.
**3. Low initial demand** | High | High | As a new solution in the market, we might face adoption resistance or an extended period until reaching critical mass of users.
**4. Scalability and infrastructure costs** | Medium | High | A highly growth would require significant infrastructure investments, while slow growth would result in underutilized resources.
**5. Competition from established solutions** | High | Medium | Larger companies with greater resources could develop similar solutions or improve their existing products to include similar functionalities.
**6. Data privacy regulation changes** | Medium | High | New regulations on handling personal data or candidate information could require significant changes to our infrastructure.
**7. Security vulnerabilities** | Medium | Critical | Security breaches could compromise sensitive candidate data, resulting in significant reputational damage and possible litigation.
**8. Key technical staff turnover** | Medium | High | The loss of key developers could delay feature development or resolution of critical issues.

### 1.1.2. Contingency Strategies

For each of the identified risks, we have developed concrete action plans to mitigate their probability and/or reduce their potential impact:

**1. OCR Vendor Dependency**


Mitigation Strategies | Strategy Plan
-- | --
Multiple vendor evaluation | • Maintain contracts with at least two OCR providers simultaneously<br>• Develop an abstraction layer in our code that facilitates switching between providers<br>• Conduct quarterly quality and performance evaluations of current providers
Internal capabilities development | • Progressively invest in R&D to develop proprietary OCR capabilities<br>• Create a specialized team to develop internal alternatives to external APIs<br>• Implement a gradual transition plan towards proprietary solutions by 2026


**2. Transcription Inaccuracy**

Mitigation Strategies | Strategy Plan
-- | --
Continuous algorithm improvement | • Implement a feedback system where users can report transcription errors<br>• Allocate 20% of development time to improve correction and validation algorithms<br>• Create a library of specific rules for different CV formats
Human validation | • Offer manual review option for critical documents<br>• Implement a learning system that improves with each manual correction<br>• Develop tools that make it easier for users to correct incorrectly extracted data

**3. Low Initial Demand**

Mitigation Strategies | Strategy Plan
-- | --
Operational cost control | • Implement a serverless architecture that scales according to demand<br>• Maintain minimal core team during the first 6 months<br>• Negotiate flexible terms with cloud service providers
Early adoption program | • Offer 3 free months to the first 20 corporate clients<br>• Implement referral program with incentives<br>• Develop documented success cases with clear ROI metrics
Targeted customization | • Offer specific adaptations for priority sectors (technology, healthcare, education)<br>• Create direct integrations with the most used ATS in the local market<br>• Develop specific functionalities based on pioneer user feedback


**4. Scalability and Infrastructure Costs**

Mitigation Strategies | Concrete Action Plan
-- | --
Scalable cloud architecture | • Implement a microservices-based infrastructure with auto-scaling<br>• Establish automated alerts for usage spikes and bottlenecks<br>• Review infrastructure costs monthly and optimize according to usage patterns
Resource optimization | • Implement batch processing for intensive tasks<br>• Use tiered storage according to access frequency<br>• Develop caching strategies to reduce redundant processing

**5. Competition from Established Solutions**

Mitigation Strategies | Strategy Plan
-- | --
Local market differentiation | • Adapt the solution for specific needs of the Latin American market<br>• Offer support in Spanish and Portuguese with hours adapted to the region<br>• Develop specific functionalities for local formats and requirements
Competitive pricing | • Maintain a pricing structure 30% below international solutions<br>• Offer flexible plans according to company size<br>• Implement freemium model to facilitate initial adoption
Continuous innovation | • Allocate 25% of development resources to innovative features<br>• Establish an innovation committee that meets biweekly<br>• Develop a public roadmap of planned innovations to generate expectation

**6. Data Privacy Regulation Changes**

Mitigation Strategies | Strategy Plan
-- | --
Regulatory monitoring | • Hire specialized legal counsel in data privacy<br>• Participate in industry associations to anticipate regulatory changes<br>• Maintain updated documentation on regulatory compliance
Adaptable architecture | • Implement regionalized data storage according to local requirements<br>• Develop anonymization and automated data deletion functions<br>• Create user control panel that facilitates compliance with ARCO rights

**7. Security Vulnerabilities**

Mitigation Strategies | Strategy Plan
-- | --
Robust security protocols | • Implement end-to-end encryption for all data<br>• Conduct quarterly security audits with penetration testing<br>• Keep all libraries and dependencies updated with weekly reviews
Incident response plan | • Develop detailed protocol for security breach response<br>• Assign specific roles and responsibilities for crisis situations<br>• Establish communication channels with users and authorities for notifications

**8. Key Technical Staff Turnover**

Mitigation Strategies | Strategy Plan
-- | --
Comprehensive documentation | • Implement mandatory documentation processes for all development<br>• Maintain updated central repository of technical knowledge<br>• Conduct biweekly knowledge transfer sessions
Talent retention | • Develop incentive plan linked to project milestones<br>• Implement flexible and remote work options<br>• Create personalized professional development plan for each key member
Knowledge redundancy | • Ensure each critical area has at least two experts<br>• Implement pair programming for core functionalities<br>• Develop cross-training program between different technical teams


## 1.2. Conclusion - Project Viability

After evaluating each aspect of the HireLens business plan—such as market research, finance, risks, and more—we reached the following conclusions about the viability of our project, and we will also provide an overall conclusion.

#### **1. Financial Viability** 

**Positive aspects:**

* Break-even point achievable by month 10 of the first year according to projections
* Scalable cost structure that adapts to growth
* Multiple revenue streams (API, subscriptions, customized services)
* Estimated gross margin of 70-80% on API sales and subscriptions

**Important considerations:**

* Initial investment needed to cover losses for the first 9 months
* Negative cumulative annual balance during the first year (~$5,375)
* Strong dependence on projected growth in the last quarter
* Substantial monthly fixed costs ($19,100) requiring a minimum volume of clients

📌 **Financial conclusion:** The project shows potential for medium-term profitability, with a monthly break-even point achievable during the first year. However, it requires sufficient initial investment to sustain operations until reaching a critical mass of clients.

#### **2. Technical Viability**

**Positive aspects:**

* Underlying technologies (OCR, NLP processing) well established
* Microservices-based architecture allows incremental development
* Planned technical team with specialists in key areas
* Possibility of integrating existing technologies reducing development time

**Important considerations:**

* Dependency on external providers for critical functionalities (OCR)
* Challenges in transcription accuracy for various document formats
* Need for continuous maintenance and improvement of algorithms
* Potential bottlenecks in scalability with accelerated growth

📌 **Technical conclusion:** Technically viable with manageable risks. The planned architecture allows progressive development and adaptability to different growth scenarios.

#### 3. Market Viability

**Positive aspects:**

* HR Tech market growing (15-20% annually globally)
* Trend toward digitization of HR processes accelerated post-pandemic
* Differentiated proposal for the Latin American market with local adaptations
* Multiple distribution channels (web platform, API, integrations, partnerships)

**Important considerations:**

* Established competition in developed markets (LinkedIn, Workday, etc.)
* Potential resistance to change in traditional HR departments
* Need for market education on the benefits of AI in selection processes
* Potentially long sales cycles for corporate clients

📌 **Market conclusion:** There is a clear market opportunity, especially in the Latin American segment where global solutions may lack local adaptations. The multi-channel strategy increases the possibilities for market penetration.

#### 4. Operational Viability

**Positive aspects:**

* Business model with significant automation potential
* Planned team covers essential competencies
* Mostly variable cost structure after initial development
* Digital delivery model minimizes logistical complexities

**Important considerations:**

* Need for specialized technical support as the client base grows
* Requirements for continuous internal training due to technological evolution
* Dependence on specialized technical talent in a competitive market
* Management of updates and maintenance with minimal service impact

📌 **Operational conclusion:** Operationally viable with inherent advantages to the SaaS/API model that allows progressive scalability, although it requires well-defined processes to manage growth.

#### 5. Risk Management and Sustainability

**Positive aspects:**

* Main risks identified with specific mitigation strategies
* Contingency plan developed for adverse scenarios
* Modular structure allows pivoting functionalities based on market feedback
* Income diversification reduces vulnerability to fluctuations in a single segment

**Important considerations:**

* Need for constant monitoring of the regulatory environment (data privacy)
* Potential disruptive technological changes in the sector
* External dependencies requiring robust continuity plans
* Need for continuous investment in security and regulatory compliance

**📌 Risk conclusion:** Comprehensive risk management framework with specific contingency plans for the main identified threats, increasing the overall resilience of the project.

#### 6. Growth and Expansion Potential

**Positive aspects:**

* Business model scalable horizontally (more clients) and vertically (more services)
* Possibilities for regional expansion to similar markets
* Generated data can create opportunities for derivative products
* Potential for integration with other business solutions (ERP, CRM)

**Important considerations:**

* Potential need for recapitalization for expansion phases
* Adaptation requirements for different markets (language, regulations, formats)
* Growing competition as the market matures
* Need for continuous innovation to maintain competitive advantage

**📌 Growth conclusion:** Strong expansion potential in both functionalities and geographical markets, with multiple growth paths identified for the medium and long term.

#### 7. Social Impact and Sustainability

**Positive aspects:**

* Potential to reduce biases in selection processes through standardization
* Optimization of human resources in organizations
* Improvement in candidate experience through more efficient processes
* Reduction of paper use and physical resources in recruitment processes

**Important considerations:**

* Need for transparency in selection algorithms
* Responsibility in the ethical handling of personal data
* Potential impact on traditional recruitment jobs
* Balance between automation and human element in hiring decisions

**📌 Impact conclusion:** Positive potential to improve efficiency and equity in recruitment processes, with important ethical considerations that should guide development and commercialization.

#### General Conclusion on Viability
To develop a comprehensive conclusion on the viability of the HireLens project, you can synthesize the following key points:

* The project presents solid technical and market viability, with accessible technologies and a growing market, particularly in Latin America where there is an opportunity for locally adapted solutions.
* Financially, it shows a clear path to profitability but requires sufficient capital to sustain operations until the monthly break-even point projected for month 10 of the first year.
* The staggered cost structure and multiple revenue channels provide flexibility to adapt to different growth rates and market conditions.
* The identified risks are manageable with adequate mitigation strategies, highlighting the need to gradually reduce critical external dependencies.
* The potential for scalability and expansion is significant, with multiple avenues to grow both in functionalities and geographical markets.


## 2. Usability Test Results 📋

### Overview

This section documents the results of a usability test conducted with four facilitators using the Hirelens platform. Seven user journeys were evaluated, with particular attention to the CV upload and editing workflows. Note: Journeys 1 and 2 were not executed as these features are not yet implemented.

---

### User Journey Coverage

| Journey | Description                                  | Status             |
|---------|----------------------------------------------|--------------------|
| #1      | Register a new candidate                     | 🚫 Not implemented |
| #2      | Facilitator login                            | 🚫 Not implemented |
| #3      | Upload CV using camera                       | ✅ Tested           |
| #4      | Upload CV from local storage                 | ✅ Tested           |
| #5      | Upload CV from device gallery                | ✅ Tested           |
| #6      | Edit extracted CV data                       | ✅ Tested           |
| #7      | Submit CV to Magneto                         | ✅ Tested           |

---

### Key Findings 🔍

#### 📸 Journey 3: Upload CV Using Camera
- All participants experienced confusion or frustration due to the system only allowing one image at a time.
- Common workaround: users resorted to combining images into a PDF manually.
- Confusion about what fields to fill out and the visibility of image upload status.
- Participants expected to upload multiple images more easily.

#### 💾 Journey 4 & 5: Upload from Local Storage / Gallery
- Most participants completed these tasks smoothly.
- Finding and selecting files was intuitive for users with digital experience.
- No major blockers identified in this flow.

#### 📝 Journey 6: Edit Extracted CV Data
- This was the most challenging and time-consuming task.
- Recurring issues:
  - Unclear which fields were editable.
  - Placeholder text was mistaken for filled content.
  - URL, rating, and skill fields lacked intuitive inputs.
  - Required fields caused stress when candidate information was missing.
  - “Add section” and “remove section” buttons were unintuitive.
  - New sections added did not scroll into view or indicate clearly what was added.

#### 📤 Journey 7: Submit CV to Magneto
- All users completed this task.
- Message confirmation was visible but not always reassuring.
- Users expected a clearer success confirmation or redirect (e.g., to a preview page ✅).

---

### General Observations 🧠

- The **editing interface requires significant redesign**; users often felt lost or confused.
- Average time to complete the process ranged from **20 to 30 minutes**.
- Users struggled with:
  - Limited guidance.
  - Poor feedback when interacting with form elements.
  - Inconsistencies in input types (e.g., date fields, skill levels, social links).
- Participants with lower digital proficiency had more difficulty navigating and understanding the interface.

---

### Key Recommendations 🛠️

#### 🧩 Interface & Interaction
- Use **dropdown/select inputs** for structured fields: countries, departments, skills, ratings.
- Allow users to **skip non-mandatory fields**, especially when the information is not available.
- Improve **placeholder usage**—avoid making them look like pre-filled values.
- Clearly **highlight required vs. optional fields** using color or icons.

#### 📁 Uploading Files
- Enable **multi-image uploads**, or automatically suggest combining them into a PDF.
- Clarify accepted file formats and size limits visually.

#### ✏️ Editing Experience
- Auto-scroll to newly added sections and highlight them temporarily.
- Ensure that users understand which section they are editing.
- Add **tooltips or helper text** for ambiguous fields (e.g., URL).
- Consider implementing **auto-save and local storage fallback** for form data in case of refresh 🔄.

#### ✅ Submission & Feedback
- After submission, redirect the user to a confirmation or preview screen.
- Provide a success message with clear next steps or a summary of the submitted data.

---

Although most participants were able to complete the tasks with some assistance, the platform still requires substantial improvements in guidance, error prevention, and form usability. Streamlining the editing experience and clarifying the upload workflow will significantly improve both the speed and confidence of facilitators using the system.

The following documents were used during the usability test conducted by the Hirelens team:

- 📄 Master Document: [Project Document – Hirelens](https://docs.google.com/document/d/1K9Bxs1BX8id8_7ea6OXeBwAcX-c73_ntazq52btKprI/edit?tab=t.0)  
- 🔍 Usability Test Observations: [View document](https://docs.google.com/document/d/12Y5Y7hyGjqthlt1vZAvd8ZoedcoZTyO4otc9x9xyjUM/edit?tab=t.0)  
- 🔐 Data Processing Agreement: [View document](https://docs.google.com/document/d/1qutuftdsb0y3feLW29VXjeEsNN2Heo-HT9HIrUcCDMk/edit?tab=t.0)

# 3. User Manual
## Overview

Our team has developed comprehensive user documentation for the HireLens application, ensuring that Magneto's recruitment team can effectively use the system to digitize physical resumes. We've created intuitive guidance with graphical elements to help users navigate through the application with ease.

## Documentation Approach

We implemented a three-pronged approach to user documentation:

1. **Comprehensive Written Manual** - We created a detailed written user manual hosted on our GitHub Wiki [here](https://github.com/camazog1/Scanner_Of_CV/wiki/User-Manual). This manual provides complete coverage of all application features with visual aids.

2. **Instructional Video Guide** - We developed a walkthrough video that demonstrates the complete process of using HireLens. This video serves as a training resource for new users and can be accessed [here](https://drive.google.com/file/d/1XAO0W5Y03SkLOjJ5m2ka52jLIgcBD9JC/view?usp=sharing).

3. **In-App Guidance** - We integrated a dedicated "Guide" section directly within the application's interface. This section provides contextual help and step-by-step instructions for resume digitization processes as users work through the application.

![image (2)](https://github.com/user-attachments/assets/c891192c-547c-409c-802f-bcd25b320af6)


## Written Manual Structure

Our written manual follows a logical flow that mirrors the user journey:

1. **Introduction to HireLens** - Overview of the application's purpose and benefits
2. **Accessing the Application** - Login procedures and system requirements
3. **Welcome Screen** - Navigation and initial options
4. **Resume Upload Methods** - Detailed guides for each upload method:
   - PDF upload
   - Photo capture
   - Image upload
5. **Document Review** - How to verify document quality and content
6. **Applicant Data Entry** - Entering and verifying applicant information
7. **CV Processing** - Understanding the OCR and processing workflow
8. **Editing Extracted Data** - How to review and correct extracted information
9. **Preview and Finalization** - Reviewing and submitting the processed resume
10. **Troubleshooting** - Solutions for common issues
11. **Technical Support** - How to get help when needed

## Visual Elements

Our documentation incorporates numerous visual elements to enhance usability:

- **Screenshots** of each application screen with annotated UI elements
- **Workflow diagrams** showing the end-to-end process
- **Highlighted action buttons** to draw attention to key interaction points
- **Warning and information icons** to mark important notes and potential pitfalls

## Distribution

The user documentation has been:

1. Published on our GitHub Wiki for persistent reference
2. Integrated directly into the application interface for immediate access
3. Provided as a training video for onboarding new users


# 4. Application Deployment
## Overview

We have deployed the HireLens application to AWS Cloud, making it accessible through an elastic IP address. During our class presentation, we demonstrated the application running in its production environment.

## Deployment Architecture

![image](https://github.com/user-attachments/assets/a4b346ab-3298-451b-9ebe-d66afcba57c6)


Our AWS architecture consists of:

- Two separate VPCs for the frontend and API components
- Multiple availability zones for high availability
- Security groups to control traffic
- Public subnets for controlled application access
- Elastic IP (44.197.11.108:5173) for stable access

The application is publicly accessible at http://44.197.11.108:5173

# 5. Rereferences

* https://ytalentfy.com/como-ha-afectado-la-covid-19-a-los-procesos-de-seleccion/

* https://www.scotiabankcolpatria.com/impulsa-tu-pyme/conseguir-financiamiento/financiar-el-crecimiento/ideas-para-financiar-tu-empresa

* https://github.com/camazog1/Scanner_Of_CV/wiki/User-Manual

