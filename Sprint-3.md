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

### 1.1.2. Contingency Strategies

## 1.2. Conclusion - Project Viability

After evaluating each aspect of the HireLens business plan—such as market research, finance, risks, and more—we reached the following conclusions about the viability of our project, and we will also provide an overall conclusion.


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

# 4. Application Deployment