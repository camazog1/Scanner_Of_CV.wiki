# HireLens User Manual

![HireLens Logo](https://github.com/user-attachments/assets/fc886f15-af36-4f2a-bc04-a15098cc45d3)

## Table of Contents
1. [Introduction](#introduction)
2. [Accessing the Application](#accessing-the-application)
3. [Welcome Screen](#welcome-screen)
4. [Resume Upload Methods](#resume-upload-methods)
   - [Upload PDF](#upload-pdf)
   - [Take Photo](#take-photo)
   - [Upload Image](#upload-image)
5. [Document Review](#document-review)
6. [Applicant Data Entry](#applicant-data-entry)
7. [CV Processing](#cv-processing)
8. [Editing Extracted Data](#editing-extracted-data)
9. [Preview and Finalization](#preview-and-finalization)
10. [Troubleshooting Common Issues](#troubleshooting-common-issues)
11. [Technical Support](#technical-support)

## Introduction

HireLens is an application specifically designed for Magneto's internal team, with the goal of facilitating and streamlining the process of digitizing physical resumes during recruitment events.

This tool allows you to scan documents, automatically extract information using OCR (Optical Character Recognition) technology, edit the data as needed, and send it directly to Magneto's database.

## Accessing the Application

To access HireLens:

1. Open your web browser
2. Enter the URL provided by your administrator
3. Log in with your Magneto credentials if prompted

## Welcome Screen

When you enter HireLens, you will see the welcome screen that includes:

- The HireLens logo in the upper left corner
- Navigation options in the upper right corner
- A welcome message "Welcome to HireLens"
- The description "Scan and digitize resumes in seconds"
- Three options for uploading resumes

![Welcome Screen](https://github.com/user-attachments/assets/fc886f15-af36-4f2a-bc04-a15098cc45d3)

## Resume Upload Methods

HireLens offers three different methods for uploading applicants' resumes:

### Upload PDF

This method allows you to select a PDF file from your device:

1. Click on the "Upload PDF" button (the first of the three buttons)
2. Click on "Select PDF"
3. Browse through your device's files
4. Select the PDF file containing the resume
5. Confirm your selection

**Ideal for**: Resumes that have already been scanned and saved as PDF on your device.

### Take Photo

This method allows you to use your device's camera to photograph a physical resume:

1. Click on the "Take Photo" button (the middle button)
2. Click on "Open Camera"
3. Point the camera at the resume, making sure:
   - The lighting is adequate
   - The document is completely visible
   - The text is legible
4. Capture the photo
5. Confirm that the quality is acceptable or take another photo if necessary

**Ideal for**: Immediate processing of physical resumes during recruitment events.

### Upload Image

This method allows you to select an existing image from your device's gallery:

1. Click on the "Upload Image" button (the last of the three buttons)
2. Click on "Select Image"
3. Browse through your device's images
4. Select the image containing the resume
5. Confirm your selection

**Ideal for**: Using previously captured resume photos that have not yet been processed.

## Document Review

After uploading the resume, the system will display a preview of the document:

1. The image or PDF will appear on the left side of the screen
2. You can navigate between pages if the document has multiple pages
3. At the bottom of the preview, you will see file information such as:
   - File type (PDF, JPG, etc.)
   - File size

![Document Preview](https://github.com/user-attachments/assets/891d99a8-aa37-4b4f-ac71-aa53477b1968)

## Applicant Data Entry

While viewing the document, the system will automatically process the text using OCR and display a form with the extracted applicant data:

1. The form will appear on the right side of the screen with the following fields:
   - Name*
   - Email*
   - Phone*
   
   *Fields marked with an asterisk (*) are required*

2. Verify that the extracted information is correct
3. If necessary, edit any field by clicking on it and modifying its content
4. Make sure all required fields are complete

![Applicant Data Form](https://github.com/user-attachments/assets/891d99a8-aa37-4b4f-ac71-aa53477b1968)

5. Once you have verified the data, click on the "Confirm and Process" button
6. If you want to cancel the operation, click on "Cancel"

## CV Processing

After clicking on "Confirm and Process," the system will begin processing the document:

1. A progress indicator will be displayed with a spinning circle and the message "Processing file, please wait..."

   ![Processing File](https://github.com/user-attachments/assets/ec302f5e-75b2-4881-829a-251102eeba80)

2. The system will perform the following actions:
   - Extract text from the document using OCR technology
   - Identify and structure relevant information
   - Convert the data to a structured format (JSON)

3. This process may take a few seconds depending on the complexity of the document

4. Once processing is complete, you will receive a confirmation message: "Processing successful! The CV has been processed correctly. You can edit the information below."

   ![Processing Successful](https://github.com/user-attachments/assets/f30a375e-1332-4383-9892-b67b76b20a31)

## Editing Extracted Data

After successful processing, the system will display a more detailed form with the information extracted from the CV:

1. At the top, you will see a success message and a progress bar indicating which part of the process you are in (25%)

2. The "Basic Data" section will include fields such as:
   - Name
   - Title (profession or position)
   - Image (if the CV included a photo)
   - Email
   - Mobile (phone number)
   - Other contact details

   ![Basic Data Editing](https://github.com/user-attachments/assets/f30a375e-1332-4383-9892-b67b76b20a31)

3. On the right side, you will see an "Add Sections" panel that allows you to add additional information to the CV such as:
   - Awards
   - Publications
   - Certificates
   - Volunteer Work
   - Languages
   - Interests
   - References
   - Projects

4. Carefully review all fields and complete or correct the information as necessary

5. If the automatically extracted information contains errors, simply click on the corresponding field and edit its content

6. Once you are satisfied with the editing, you can proceed to the next step

## Preview and Finalization

After editing the extracted data, you will arrive at the preview screen where you can review the complete CV before saving it:

1. At the top, you will see the title "CV Preview" and three action buttons:
   - "Return to Edit": Allows you to go back to make more changes
   - "Download as PDF": Saves a copy of the CV in PDF format
   - "Save to Database": Sends the information to Magneto's database

   ![Preview and Actions](https://github.com/user-attachments/assets/f30a375e-1332-4383-9892-b67b76b20a31)

2. The screen is divided into two main sections:
   - "Preview": Shows how the formatted CV will look, including all personal information, summary, work experience, and other sections
   - "JSON": Displays the data structure that will be sent to the database (visible for technical users)

   ![CV Preview](https://github.com/user-attachments/assets/f30a375e-1332-4383-9892-b67b76b20a31)

3. Carefully review all information in the preview, verifying that it is complete and correct

4. If you need to make changes, click on "Return to Edit"

5. When you are ready to finalize, click on "Save to Database"

6. The system will process the information and send it to Magneto's database

7. You will receive confirmation when the process is successfully completed

8. After saving, you can:
   - Process a new CV
   - Review the saved CV
   - Exit the application

## Troubleshooting Common Issues

### The image or document does not upload correctly

**Solution**: 
- Verify that the file format is compatible (PDF, JPG, PNG)
- Make sure the file size does not exceed the allowed limit
- Try uploading the file again
- If the problem persists, try with another upload method

### The text is not recognized correctly

**Solution**:
- For photos: improve lighting and make sure the document is completely flat
- Try bringing the image closer to improve clarity
- Manually enter information that was not correctly recognized
- For handwritten documents, it is normal to require more manual editing

### "Processing file" is displayed for a long time

**Solution**:
- Wait at least 1-2 minutes for extensive documents
- Check your internet connection
- Reload the page and try again
- If the problem persists, try with a smaller or less complex document

### Error when saving to the database

**Solution**:
- Check your internet connection
- Make sure all required fields are complete
- Try again after a few minutes
- If the problem persists, contact technical support

### Cannot edit some fields

**Solution**:
- Make sure to click directly on the field you want to edit
- Check if there is any specific error message
- Try refreshing the page (data already entered will be temporarily saved)
- If the field is locked, it may be a read-only field or automatically generated

## Technical Support

If you experience problems that you cannot resolve:

- Consult the "User Guide" by clicking on the link located at the bottom of the welcome screen
- Click on the "Guide" button in the top bar to access additional help resources
- Contact the internal technical support team
- Report to your supervisor if problems persist
