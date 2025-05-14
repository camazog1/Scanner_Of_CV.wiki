# HireLens User Manual

## Welcome to HireLens

Thank you for choosing HireLens, the intelligent AI-powered recruitment assistant designed to revolutionize your hiring process. This user manual will guide you through the features and functionalities of our platform.

## Table of Contents

1. [About HireLens](#about-hirelens)
2. [Getting Started](#getting-started)
3. [Dashboard Overview](#dashboard-overview)
4. [CV Analysis](#cv-analysis)
5. [Candidate Management](#candidate-management)
6. [Job Posting Management](#job-posting-management)
7. [API Integration](#api-integration)
8. [Reports and Analytics](#reports-and-analytics)
9. [Account Settings](#account-settings)
10. [Support and Troubleshooting](#support-and-troubleshooting)

## About HireLens

HireLens is an AI-powered recruitment platform designed to streamline and optimize your hiring process. Our solution uses advanced OCR (Optical Character Recognition) and Natural Language Processing technologies to analyze resumes, match candidates to job openings, and provide valuable insights to make better hiring decisions.

### Core Objectives

- **Reduce Time-to-Hire**: Automate resume screening and candidate shortlisting
- **Improve Quality of Hire**: Use AI-driven matching to find the best candidates for each position
- **Eliminate Bias**: Standardize candidate evaluation with objective criteria
- **Enhance Candidate Experience**: Provide timely feedback and streamlined application processes
- **Optimize Recruitment Costs**: Reduce manual effort and focus human resources on high-value activities

## Getting Started

### Creating Your Account

1. Visit [app.hirelens.com](https://app.hirelens.com)
2. Click "Sign Up" in the top right corner
3. Choose your account type:
   - Individual Recruiter
   - Small Business (1-50 employees)
   - Enterprise (50+ employees)
4. Enter your details and click "Create Account"
5. Verify your email address by clicking the link sent to your inbox

### Setting Up Your Organization

1. After logging in, navigate to "Organization Settings" from the dropdown menu
2. Complete your company profile with:
   - Company name and logo
   - Industry sector
   - Company size
   - Recruitment team structure
3. Invite team members by entering their email addresses
4. Set user permissions according to roles (Admin, Recruiter, Hiring Manager, Viewer)

## Dashboard Overview

The HireLens dashboard is your command center for all recruitment activities.

### Key Dashboard Elements

- **Quick Stats Panel**: View active jobs, candidates in pipeline, interviews scheduled, and time-to-hire metrics
- **Recent Activity Feed**: Track the latest actions and updates across your recruitment processes
- **Candidate Pipeline Visualization**: See where candidates stand in your hiring funnel
- **Upcoming Tasks**: View interviews, follow-ups, and other scheduled activities
- **Performance Metrics**: Track your recruitment KPIs over time

## CV Analysis

The CV analysis feature is the core of HireLens' functionality.

### Uploading Resumes

1. Navigate to "CV Analysis" from the main menu
2. Choose your upload method:
   - Manual upload (drag and drop files)
   - Bulk upload (ZIP file with multiple CVs)
   - Email integration (forward CVs to your dedicated HireLens email)
3. Select the job position to associate with these resumes, or create a talent pool

### Understanding CV Analysis Results

Once processed, each CV will display:

- **Skills Match Score**: Percentage match to job requirements
- **Experience Summary**: Relevant work history analysis
- **Education Assessment**: Evaluation of educational qualifications
- **Key Strengths**: Highlighted skills and competencies
- **Potential Gaps**: Areas where the candidate might need development

### AI-Powered Insights

For each analyzed resume, HireLens provides:

- **Role Fit Prediction**: How well the candidate matches the specific position
- **Culture Fit Indicators**: Based on career trajectory and company values
- **Growth Potential**: Assessment of candidate's learning curve and advancement potential
- **Interview Question Suggestions**: Customized questions based on the candidate's profile

## Candidate Management

Organize and track candidates throughout your recruitment process.

### Candidate Profiles

1. Access detailed candidate profiles by clicking on a candidate's name
2. View comprehensive information:
   - Contact details
   - Skills assessment
   - Work history
   - Education
   - Notes and feedback
   - Interview history
   - Documents (resume, cover letter, etc.)

### Pipeline Management

1. From "Candidates" in the main menu, view your recruitment pipeline
2. Move candidates through stages with drag-and-drop functionality:
   - New Application
   - Screening
   - Interview
   - Assessment
   - Final Decision
   - Offer
   - Hired
3. Filter candidates by job position, skills, status, or custom tags

### Communication Tools

1. Send personalized emails directly from the platform
2. Schedule interviews with calendar integration
3. Set up automated status update notifications
4. Track all communication history in one place

## Job Posting Management

Create and manage job postings effectively.

### Creating a New Job Posting

1. Go to "Jobs" in the main menu and click "Create New Job"
2. Fill in the job details:
   - Title, department, and location
   - Job description and requirements
   - Salary range (optional)
   - Application deadline
   - Screening questions
3. Set up the evaluation criteria for AI-assisted screening
4. Publish the job to your career page and connected job boards

### Managing Active Jobs

1. View all active jobs in the jobs dashboard
2. Monitor key metrics for each position:
   - Number of applications
   - Quality of candidate pool
   - Days active
   - Conversion rates through each stage
3. Edit or close job postings as needed

### Job Templates

1. Save frequently used job descriptions as templates
2. Standardize evaluation criteria across similar positions
3. Ensure consistency in your recruitment process

## API Integration

Connect HireLens with your existing HR systems and tools.

### API Access

1. Navigate to "Integrations" in the settings menu
2. Select "API Management"
3. Generate your API key
4. View documentation and usage limits

### API Endpoints

HireLens offers several API endpoints:

- **/api/cv-analysis**: Send CV documents for processing
- **/api/candidates**: Retrieve or update candidate information
- **/api/jobs**: Manage job postings
- **/api/analytics**: Access recruitment analytics data

### API Usage Example

```python
import requests
import json

url = "https://api.hirelens.com/api/cv-analysis"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
data = {
    "job_id": "JOB123",
    "document_url": "https://example.com/resume.pdf"
}

response = requests.post(url, headers=headers, data=json.dumps(data))
results = response.json()
print(results)
```

## Reports and Analytics

Gain valuable insights from your recruitment data.

### Standard Reports

Access pre-built reports from the "Analytics" section:

- Time-to-hire by position
- Source effectiveness
- Candidate quality by channel
- Recruiter performance
- Pipeline conversion rates

### Custom Reports

1. Click "Create Custom Report" in the Analytics section
2. Select metrics and dimensions
3. Choose visualization type (table, chart, graph)
4. Set filters and date ranges
5. Save and schedule regular delivery to stakeholders

### Data Export

Export data in various formats:
- CSV for spreadsheet analysis
- PDF for presentations
- API access for integration with BI tools

## Account Settings

Manage your HireLens account settings.

### User Profile

1. Click on your profile picture in the top right
2. Update personal information
3. Change password
4. Set notification preferences

### Subscription Management

1. Navigate to "Billing" in the settings menu
2. View current plan and usage
3. Upgrade or downgrade your subscription
4. Update payment information

### Team Management

1. Go to "Team" in the settings menu
2. Add, edit, or remove team members
3. Adjust user permissions
4. View user activity logs

## Support and Troubleshooting

We're here to help you get the most out of HireLens.

### Help Center

Access our comprehensive knowledge base at [help.hirelens.com](https://help.hirelens.com)

### Common Issues

- **Document Processing Errors**: Ensure documents are in supported formats (PDF, DOCX, TXT)
- **Integration Problems**: Check API key validity and endpoint URLs
- **Slow Performance**: Optimize large batch uploads by splitting into smaller groups