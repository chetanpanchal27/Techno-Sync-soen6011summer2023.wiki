## User story 1: Employer Sign-up 
**As an employer, I want to be able to create an account/register, so that I can access the platform and post job offers.**
<p><b>Description</b>: Create a Sign-up interface for employer along with a Login Panel button. The form should ask for the following details:  
 <ul>
  <li>
    <strong>Name of the employer</strong>
  </li>
  <li>
    <strong>Bio</strong>
  </li>
  <li>
    <strong>Phone Number</strong>
  </li>
  <li>
    <strong>Email</strong>
  </li>
  <li>
    <strong>Password</strong> 
  </li>
</ul>
 </p>

<b>Acceptance Criteria:</b>
1. The Sign-up interface is designed and implemented, allowing employers to create an account.
2. The registration form includes fields for the employer's name, bio, phone number, email, and password.
3. Upon successful registration, the employer's account information is stored securely in the database.
4. Account verification is implemented to ensure the validity of email addresses.

<b>Subtasks:</b> 
1. Design and implement a user registration form.
2. Create a database to store employer account information.
3. Implement account verification to ensure the validity of email addresses. 

<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> Medium

## User story 2: Employer Sign-in 
**As an employer, I want to be able to log in to my account, so that I can access the platform and manage my job postings.**
<p><b>Description</b>: Create a login page as a form so that employer can access the application with the following details:  
 <ul>
  <li>
    <strong>Email</strong>
  </li>
  <li>
    <strong>Password</strong> 
  </li>
</ul>
 </p>

<b>Acceptance Criteria:</b>
1. The login page is designed and implemented, allowing employers to log in to their accounts.
2. The login form includes fields for the employer's email and password.
3. Authentication logic is implemented to verify the provided credentials.
4. A session management system is created to maintain the employer's logged-in state.

<b>Subtasks:</b> 
1. Develop a login page with email and password fields.
2. Implement authentication logic to verify the provided credentials.
3. Create a session management system to maintain the user's logged-in state.
 
<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> Medium

## User story 3:  Student Registration
**As a student/candidate, I want to be able to create an account/register, so that I can upload my resume and apply for job offers.**
<p><b>Description</b>: Create a registration interface for counselors along with a Login Panel button. The form should ask for the following details:  
 <ul>
  <li>
    <strong>Name of the Student</strong>
  </li>
  <li>
    <strong>Password</strong>
  </li>
  <li>
    <strong>Institution</strong>
  </li>
  <li>
    <strong>Phone Number</strong>
  </li>
  <li>
    <strong>Start Year</strong> 
  </li>
  <li>
    <strong>End Year</strong> 
  </li>
  <li>
    <strong>Resume/CV</strong> 
  </li>
  <li>
    <strong>Profile Photo</strong> 
  </li>
</ul>
 </p>

<b>Acceptance Criteria:</b>
1. The registration interface for students is designed and implemented.
2. The registration form includes fields for the student's name, password, institution, phone number, start year, end year, resume/CV, and profile photo.
3. Upon successful registration, the student's account information is securely stored in the database.
4. Account verification is implemented to ensure the validity of email addresses.

<b>Subtasks:</b> 
1. Design and implement a user registration form for students.
2. Create a database to store student account information.
3. Implement account verification to ensure the validity of email addresses.
 
<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> High

## User story 4: Student Log-in 
**As a student/candidate, I want to be able to log in to my account, so that I can access the platform, build/upload my resume, and apply for job offers.**
<p><b>Description</b>: Create a login page as a form so that student/candidate can access the application with the following details:  
 <ul>
  <li>
    <strong>Email</strong>
  </li>
  <li>
    <strong>Password</strong> 
  </li>
</ul>
 </p>

<b>Acceptance Criteria:</b>
1. The login page for students is designed and implemented.
2. The login form includes fields for the student's email and password.
3. Authentication logic is implemented to verify the provided credentials.
4. A session management system is created to maintain the student's logged-in state.

<b>Subtasks:</b> 
1. Develop a login page with email and password fields for students.
2. Implement authentication logic to verify the provided credentials.
3. Create a session management system to maintain the user's logged-in state.

<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> High

## User story 5: Admin Panel
**As an admin, I want to be able to manage all user profiles, job postings, and track activities on the platform.**
<p><b>Description</b>: Create a management interface to track activities such as new job postings, new applicants and user profiles.  
 </p>

<b>Acceptance Criteria:</b>
1. An admin dashboard is designed and implemented, providing access to user profiles, job postings, and activity logs.
2. CRUD (Create, Read, Update, Delete) operations are implemented for user profiles and job postings.
3. The admin panel allows for managing user profiles, including creating, updating, and deleting user accounts.
4. The admin panel tracks and logs user activities, providing the ability to generate reports.

<b>Subtasks:</b> 
1. Design an admin dashboard with access to user profiles, job postings, and activity logs.
2. Implement CRUD (Create, Read, Update, Delete) operations for user profiles and job postings.
3. Develop a system for tracking user activities and generating reports. 

<b>Story Points: </b> 5 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> Low

## User story 6:  Employer - Add Job Offers
**As an employer, I want to be able to create and post job offers, so that job-seeking candidates can view and apply for them.**
<p><b>Description</b>: Create an interface to let the Employer create new job openings and post them on the portal. The jobs can be viewed by the applicants and can apply for the positions.</p>

<b>Acceptance Criteria:</b>
1. An interface is designed and implemented for employers to create and post job offers.
2. The job posting form captures details such as title, description, requirements, and location.
3. A database schema is created to store job offer information.
4. The job posting mechanism allows employers to publish job offers on the platform.

<b>Subtasks:</b> 
1. Design a job posting form to capture job details such as title, description, requirements, and location.
2. Implement a database schema to store job offer information.
3. Develop a job posting mechanism to publish job offers on the platform.

<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> High

## User story 7: Student/Candidate - Build/Upload Resume
**As a student/candidate, I want to be able to create or upload my resume to showcase my skills and experience to potential employers. **
<p><b>Description</b>:  

<b>Acceptance Criteria</b>:
1. An interface should be implemented to upload the resume.
2. Students should be able to upload resumes in various formats e.g. PDF and JPG format.
3. After clicking on the upload button, the resume should be uploaded successfully in the database.

<b>Subtasks:</b> 
1. Design a resume building/uploading feature with fields for personal information, education, work experience, skills, etc.
2. Implement a resume storage mechanism to save the resume data.
3. Allow students to edit and update their resumes as needed.

<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> Medium

## User story 8: Student/Candidate - Browse and Apply for Job
**As a student/candidate, I want to be able to search and browse job offers posted by employers, and apply for the ones that match my qualifications and interests. **
<p><b>Description</b>:   

<b>Acceptance Criteria</b>:
1. Students should be able to search for and browse different jobs on the website.
2. After finding the appropriate job, students should be able to apply for that job.
3. Should allow to apply for Multiple jobs.


<b>Subtasks:</b> 
1. Develop a user-friendly interface for browsing job offers.
2. Implement a search functionality to allow students to filter job offers based on criteria such as title, location, or industry.
3. Create an application mechanism for students to apply for job offers.

<b>Story Points: </b> 2 &nbsp; <b>Priority Level: </b> High <b>Risk: </b> Medium

## User story 9: Student/Candidate - Track Applications
**As a student/candidate, I want to be able to track the status of my job applications, so that I can stay updated on the progress.**
<p><b>Description</b>:   

<b>Acceptance Criteria</b>:
1. The Tracking system should display the status of the application.
2. Notify if selected for the interview.
3. The Tracking system should display updates made by the recruiter on the application. 
<b>Subtasks:</b> 
1. Design a dashboard or notification system to display the status of job applications.
2. Implement a mechanism for employees to update the application status.
3. Allow students to view the status of their applications.

<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> Medium <b>Risk: </b> High

## User story 10: Employer - Browse Candidates
**As an employer, I want to be able to search and browse through the profiles of job-seeking candidates, so that I can find potential candidates for my job offers.**
<p><b>Description</b>:  

<b>Acceptance Criteria</b>:
1. Employers should be able to access the complete profile details of a candidate from the search results.
2. All the relevant jobs should be fetched from the database.

<b>Subtasks:</b> 
1. Design a user-friendly interface for browsing candidate profiles.
2. Implement a search functionality to allow employers to filter candidates based on criteria such as skills, experience, or location.
3. Fetch and display candidate profiles from the database.

<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> Medium <b>Risk: </b> Medium

## User story 11: Select Candidates for Interview
**As an employer, I want to be able to review the applications received for a job offer and select candidates for interviews. **
<p><b>Description</b>:   

<b>Acceptance Criteria</b>:

<b>Subtasks:</b> 
1. Create a dashboard or notification system to alert employers about new applications.
2. Develop a user interface for reviewing candidate applications.
3. Implement a selection mechanism for shortlisting candidates for interviews.

<b>Story Points: </b> 3 &nbsp; <b>Priority Level: </b> Medium <b>Risk: </b> High

