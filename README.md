# Digital Lost & Found Management System

A web-based platform that helps users report, search and recover lost belongings through a centralized Lost and Found system.

## Features
- User and Admin Authentication
- Email OTP Verification
- Report Lost and Found Items
- Search and Filter Items
- Image Upload
- Admin Dashboard
- Item Matching System
- Email Notifications
- Report and User Management

## Technologies Used

**Frontend:** HTML, CSS, JavaScript, Bootstrap 5

**Backend:** Python, Flask, Flask-CORS

**Database:** MongoDB, PyMongo

**Additional Tools:** Brevo API, SMTP, Werkzeug

## My Role & Contribution

**Similarity Matching Engine & Email Notification Service**

- Developed a Python-based similarity matching module to identify potential matches between lost and found items.
- Implemented text comparison using Python's `SequenceMatcher`.
- Created weighted matching logic using item name, category, description and location.
- Worked on automated email notifications for OTP verification and potential item matches.

## Installation & Setup

**1. Clone the repository**
```bash
git clone https://github.com/DARSHAK613/lost-and-found.git
cd lost-and-found
```

**2. Create and activate virtual environment**
```bash
python -m venv venv
venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file with the required MongoDB, Brevo and email credentials.

**5. Run the application**
```bash
python app.py
```

Make sure MongoDB is running before starting the application.

## Project Credits

Developed collaboratively as an academic team project.

Original Repository: https://github.com/DARSHAK613/lost-and-found
