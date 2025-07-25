<p style="margin: 0.0px 0.0px 24.0px 0.0px; font: 26.0px Helvetica; color: #13284b"><span style="letter-spacing: 0.2px">Student Skillset Management System<span class="Apple-converted-space">&nbsp;</span></span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 14.0px Helvetica; color: #2a4b7e"><b>Overview</b></p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">The Student Skillset Management System (SSMS) is a digital tracking tool designed to replace the traditional paper-based recording of early childhood student developmental progress. <br>
This project was initiated during a teacher volunteer program at Ascend Chandler to address inefficiencies in manual skill tracking.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">The system enables educators to:</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Record and update student progress in literacy, fine motor, and math skills.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Visualize performance trends using charts.</p>
<p style="margin: 0.0px 0.0px 24.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Tailor learning material based on individual developmental needs.</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 14.0px Helvetica; color: #2a4b7e"><b>Objective</b></p>
<p style="margin: 0.0px 0.0px 24.0px 0.0px; font: 11.0px Helvetica; color: #000000">To streamline student performance tracking by digitizing skill assessments, enabling real-time progress monitoring, reducing manual errors, and allowing educators to personalize instruction based on actionable data.</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 14.0px Helvetica; color: #2a4b7e"><b>Use Case</b></p>
<p style="margin: 0.0px 0.0px 24.0px 0.0px; font: 11.0px Helvetica; color: #000000">As a teacher, I want to log, view, and update a student’s skillset progress across literacy, math, and fine motor areas over time, so that I can monitor improvement, adjust learning materials, and focus support where needed.</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 14.0px Helvetica; color: #2a4b7e"><b>Key Features</b></p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Form-based interface with 4 core actions: Add, Update, View, and Delete student records.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Daily skill tracking tied to individual students.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Chart-based visualization of student progress over time.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Properties file or database storage (for production use).</p>
<p style="margin: 0.0px 0.0px 24.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Scalable for integration with larger education platforms.</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 14.0px Helvetica; color: #2a4b7e"><b>Database Design</b></p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">The following table structure underpins the system’s functionality:</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 13.0px Helvetica; color: #3f6caf"><b>student_details (Parent Table)</b></p>

Column Name | Data Type | Description
-- | -- | --
student_id | INT (PK) | Unique identifier
name | TEXT | Full name of the student
date_of_birth | DATE | Student’s birth date
enrollment_date | DATE | Date of joining the program
gender | TEXT | Gender of the student


<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 14.0px Helvetica; color: #2a4b7e"><b>Future Enhancements</b></p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Add login and access control for teachers/admin.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Import/export student data via CSV.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Add notification for students needing follow-up.</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Helvetica; color: #000000">- Cloud-based storage and mobile accessibility.</p>