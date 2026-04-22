# Academic Alert System

A comprehensive web-based academic management system built with Flask that enables institutions to manage assignments, events, marks, attendance, and student submissions efficiently.

## Features

### User Roles
- **Admin**: Full system control, user management, and monitoring
- **Faculty**: Manage assignments, marks, attendance, and view student submissions
- **Student**: View assignments, marks, attendance, and submit work

### Core Functionality
- 📝 **Assignment Management**: Create, distribute, and track student assignments
- 📅 **Event Management**: Schedule and manage academic events
- 📊 **Marks Management**: Record and manage student grades
- ✅ **Attendance Tracking**: Monitor student attendance
- 📤 **Submission System**: Students can submit assignments with tracking
- 🔐 **User Authentication**: Role-based login system with secure password hashing
- 📧 **Email Notifications**: Alert system for important events (optional)

## Project Structure

```
academic_alert_system/
├── app.py                    # Main Flask application
├── database.db              # SQLite database
├── README.md                # This file
├── static/
│   ├── style.css            # Styling
│   └── images/              # Image assets
└── templates/
    ├── home.html            # Homepage
    ├── login.html           # Login page
    ├── admin.html           # Admin dashboard
    ├── faculty.html         # Faculty dashboard
    ├── student.html         # Student dashboard
    ├── assignments.html     # Assignments view
    ├── add_assignment.html  # Add assignment form
    ├── add_event.html       # Add event form
    ├── add_marks.html       # Add marks form
    ├── attendance.html      # Attendance tracking
    ├── view_submissions.html# View student submissions
    └── .gitignore           # Git ignore file
```

## Requirements

- Python 3.7+
- Flask
- Werkzeug
- SQLite3 (included with Python)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/akshadasangale/academic_alert_system.git
   cd academic_alert_system
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   - **Windows:**
     ```bash
     venv\Scripts\activate
     ```
   - **macOS/Linux:**
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install flask werkzeug
   ```

5. **Run the application**
   ```bash
   python app.py
   ```

6. **Access the application**
   Open your browser and navigate to `http://localhost:5000`

## Database Setup

The application uses SQLite with automatic database initialization. The database structure includes:
- Users (admin, faculty, students)
- Assignments
- Events
- Marks
- Attendance records
- Submissions

## Default Credentials

Default admin/faculty credentials are created during initial setup. Please change these in production.

## Configuration

Edit `app.py` to configure:
- `app.secret_key`: Change the secret key for production
- Database name: Currently set to `database.db`
- SMTP settings: For email notifications (if enabled)

## Usage

### For Administrators
1. Log in with admin credentials
2. Navigate to the Admin Dashboard
3. Manage users, events, and system settings
4. Monitor overall system activity

### For Faculty
1. Log in with faculty credentials
2. Create and manage assignments
3. Schedule events
4. Record marks and attendance
5. View student submissions
6. Send alerts to students

### For Students
1. Log in with student credentials
2. View assigned assignments
3. Submit assignments
4. Check marks and attendance
5. View academic events

## Features in Detail

### Assignment Management
- Create assignments with deadlines
- Assign to specific classes or students
- Track submission status
- View student submissions

### Event Management
- Schedule academic events
- Set event dates and times
- Send notifications to participants
- Manage event details

### Marks System
- Record marks for assignments and exams
- Calculate grades
- View mark history
- Generate reports

### Attendance Tracking
- Mark daily attendance
- View attendance records
- Generate attendance reports
- Track attendance patterns

## Security Features

- Password hashing with Werkzeug
- Session-based authentication
- Role-based access control
- Secure database queries with parameterized statements

## Email Configuration (Optional)

To enable email notifications, configure SMTP settings in `app.py`:
```python
MAIL_SERVER = "your_email_server"
MAIL_PORT = 587
MAIL_USERNAME = "your_email"
MAIL_PASSWORD = "your_password"
```

## Troubleshooting

### Port Already in Use
If port 5000 is already in use, you can change it:
```bash
python app.py --port 5001
```

### Database Issues
To reset the database:
1. Delete `database.db`
2. Restart the application

### Import Errors
Ensure all dependencies are installed:
```bash
pip install -r requirements.txt
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open-source and available under the MIT License.

## Support

For issues, questions, or suggestions, please create an issue on the GitHub repository.

## Future Enhancements

- [ ] Email notifications system
- [ ] PDF report generation
- [ ] Analytics and insights dashboard
- [ ] Mobile app
- [ ] Calendar integration
- [ ] Bulk import/export functionality
- [ ] Advanced notification system
- [ ] Two-factor authentication

## Author

**Aksha Dasangale**

## Acknowledgments

Built with Flask and SQLite for educational purposes.

---

**Repository**: https://github.com/akshadasangale/academic_alert_system
