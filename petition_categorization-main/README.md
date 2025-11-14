# petition_categorization

# Government Grievance Portal

A web-based platform for efficient grievance management and resolution using AI-powered categorization.

## Overview

The Government Grievance Portal is a Flask-based web application that allows citizens to submit grievances and receive automated solutions through AI analysis. The system uses Groq AI for intelligent categorization and prioritization of complaints.

## Features

- **User Authentication**
  - Secure login and registration system
  - Role-based access control (Admin/User)
  - Password protection

- **Grievance Management**
  - Easy-to-use grievance submission form
  - Automatic categorization using AI
  - Priority assignment
  - Real-time solution generation
  - Email notifications

- **Admin Dashboard**
  - Comprehensive grievance overview
  - User notification system
  - Status tracking
  - Solution management

- **AI Integration**
  - Groq AI-powered analysis
  - Automatic categorization
  - Priority assessment
  - Solution recommendations

## Technology Stack

- **Backend**
  - Python 3.x
  - Flask
  - MySQL
  - Groq AI API

- **Frontend**
  - HTML5
  - CSS3
  - JavaScript
  - Font Awesome

- **Email Service**
  - Flask-Mail
  - SMTP

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd petition_categorization
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Configure the database:
```bash
# Update config.py with your MySQL credentials
python database.py
```

4. Set up environment variables:
```bash
# Update these in config.py
- Database credentials
- Groq API key
- Email configuration
```

5. Run the application:
```bash
python app.py
```

## Configuration

Create a `config.py` file with the following settings:

```python
db_config = {
    'host': 'localhost',
    'user': 'your_username',
    'password': 'your_password',
    'database': 'your_database'
}

ADMIN_EMAIL = 'admin'
ADMIN_PASSWORD = 'admin123'
groq_api_key = 'your_groq_api_key'
```

## Usage

1. Access the application at `http://localhost:5000`
2. Register a new account or login
3. Submit grievances through the form
4. Receive automated solutions and updates via email
5. Admins can access the dashboard at `/admin`

## Project Structure

```
petition_categorization/
├── app.py              # Main application file
├── config.py           # Configuration settings
├── database.py         # Database setup and management
├── requirements.txt    # Project dependencies
├── static/            # Static files (CSS, images)
└── templates/         # HTML templates
    ├── about.html
    ├── admin.html
    ├── contact.html
    ├── help.html
    ├── index.html
    ├── login.html
    ├── services.html
    └── signup.html
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Created by Hariharn S  
Kongunadu College of Engineering and Technology

## Contact

- Email: hariharansathasivam08@gmail.com
- Phone: 9942358541 

## Acknowledgments

- Groq AI for providing the AI categorization capabilities
- Flask community for the excellent web framework
- Font Awesome for the icons

created Hariharan S from kongunadu collage of engineering and technology.


