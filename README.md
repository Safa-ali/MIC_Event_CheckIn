 MIC Event Check-In System

 1. Project Overview

The MIC Event Check-In System is a web-based event management and attendance tracking application developed using Python, Flask, and SQLite. The system is designed to simplify event organization, attendee registration, and attendance monitoring through QR-code-based check-in functionality.

It provides separate interfaces for attendees and organizers, enabling efficient event management and reducing the manual effort involved in maintaining attendance records.

 2. Objectives

- Simplify event creation and management.
- Provide an online platform for attendee registration.
- Generate unique QR codes for registered attendees.
- Enable quick and efficient attendance verification.
- Provide organizers with real-time attendance information.
- Support attendance data export for record-keeping.

 3. Key Features

 3.1 Attendee Module
- User registration and authentication.
- View available events.
- Register for events.
- Generate and access unique QR codes.
- Use QR codes for event check-in.

 3.2 Organizer Module
- Organizer authentication.
- Create and manage events.
- View registered attendees.
- Scan attendee QR codes.
- Monitor event attendance and check-in progress.
- Export attendance records in CSV format.

 3.3 Additional Functionalities
- QR-code-based attendance verification.
- Secure password hashing.
- Session-based authentication.
- Offline synchronization support.
- AI-powered event insights.

 4. Technology Stack

| Technology | Application |
|---|---|
| Python | Backend development |
| Flask | Web application framework |
| SQLite | Database management |
| HTML | Frontend structure |
| CSS | User interface styling |
| JavaScript | Frontend functionality |
| QR Code | Attendee identification and check-in |
| Render | Application deployment |
| GitHub | Source code management |

 5. System Architecture

The application follows a client-server architecture.

1. The frontend provides separate interfaces for attendees and organizers.
2. Flask handles application routing, authentication, and backend operations.
3. SQLite stores user information, event details, and registration records.
4. QR-code functionality enables attendee identification and attendance verification.
5. The organizer dashboard displays attendance information and supports CSV exports.

 6. Database Structure

The application uses SQLite for data storage.

The primary database entities include:

- **Users:** Stores user information, authentication details, and account roles.
- **Events:** Stores event details and organizer information.
- **Registrations:** Maintains attendee registrations, QR-code information, and check-in records.

 7. Installation and Execution

Prerequisites

- Python 3.x
- Git
- A code editor such as Visual Studio Code

 Step 1: Clone the Repository


git clone https://github.com/Safa-ali/MIC_Event_CheckIn.git


 Step 2: Navigate to the Project Directory

cd MIC_Event_CheckIn


 Step 3: Create a Virtual Environment


python -m venv venv


 Step 4: Activate the Virtual Environment

For Windows:

venv\Scripts\activate


 Step 5: Install Dependencies

pip install -r requirements.txt


 Step 6: Initialize the Database


python database.py


 Step 7: Run the Application

python app.py


Open the following address in your browser:




 8. Deployment

The application is deployed using Render.

Build Command:

pip install -r requirements.txt


**Start Command:**


gunicorn app:app


**Live Application:**

https://mic-event-checkin.onrender.com

 9. Future Enhancements

- Advanced attendance analytics and reporting.
- Improved QR-code badge management.
- Enhanced offline synchronization.
- Additional organizer dashboard functionalities.
- Expanded AI-based event analysis.

 10. Conclusion

The MIC Event Check-In System provides an integrated platform for event registration and attendance management. By incorporating QR-code-based check-in, centralized event management, and digital attendance records, the application aims to improve the efficiency, accuracy, and convenience of organizing events.

 11. Project Links

**GitHub Repository:**  
https://github.com/Safa-ali/MIC_Event_CheckIn

**Live Application:**  
https://mic-event-checkin.onrender.com

 Author

**Safa Sabreen**
