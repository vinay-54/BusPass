# Bus Pass Management System

A comprehensive web-based application designed to streamline the process of applying for and managing bus passes for students. This system features role-based access for Students and Administrators, facilitating a smooth workflow from application to approval.

##Demo:🔗 https://bus-pass-mocha.vercel.app/pages/landing.html

## 🌟 Features

### For Students
- **Dashboard Overview:** View current pass status and application history.
- **Apply for Pass:** Easy-to-use form to apply for a new bus pass, selecting routes and duration.
- **Digital Pass:** View approved bus pass with a unique QR Code for easy verification.
- **Profile Management:** View personal and academic details.
- **Application Tracking:** Real-time updates on application status (Pending, Approved, Rejected).

### For Administrators
- **Application Management:** View all incoming pass applications in a centralized table.
- **Review Process:** Verify student details and ID proofs (simulated).
- **Action Board:** Approve or Reject applications with the ability to provide rejection reasons.
- **Filtering:** Filter applications by status (Pending, All) to focus on immediate tasks.

## 🛠️ Technologies Used
- **Frontend:** HTML5, CSS3 (Custom Styling with CSS Variables)
- **Scripting:** Vanilla JavaScript (ES6+)
- **Storage:** LocalStorage (No backend required for demonstration)
- **External APIs:** QR Server API (for generating pass QR codes)
- **Fonts:** Inter (Google Fonts)

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, etc.)

### Installation
1.  **Clone the repository** (or download the ZIP):
    ```bash
    git clone https://github.com/yourusername/BusPassManagement.git
    ```
2.  **Navigate directly** to the project folder.
3.  **Open the Application**:
    - Simply double-click on `index.html` to open it in your browser.
    - Alternatively, use a local development server (like VS Code's Live Server) for the best experience.

## 🔐 Default Credentials

To access the Admin Panel, use the following pre-seeded credentials:

- **Email:** `admin@buspass.com`
- **Password:** `admin`

*Note: You can create a new student account using the Sign Up page.*

## 📁 Project Structure

```
BusPassManagement/
├── assets/             # Images and icons
├── css/                # Stylesheets
│   └── style.css       # Main styles
├── js/                 # JavaScript logic
│   ├── auth.js         # Authentication handling
│   └── storage.js      # LocalStorage simulation wrapper
├── pages/              # HTML Views
│   ├── landing.html    # Home page
│   ├── login.html      # Login page
│   ├── signup.html     # Registration page
│   ├── admin-dashboard.html
│   └── student-dashboard.html
└── index.html          # Entry point (Redirects to Landing)
```

## 📝 Usage Guide

1.  **Sign Up:** Create a new student account via the "Sign Up" page.
2.  **Login:** Log in with your new student credentials.
3.  **Apply:** Go to the dashboard and fill out the "Apply for New Pass" form.
4.  **Admin Review:** Log out, then log in as the Admin (credentials above).
5.  **Approve/Reject:** Navigate to the Admin Dashboard to see the new request and take action.
6.  **Check Status:** Log back in as the student to see the updated status and your digital pass if approved.

## 📄 License
This project is open-source and available for educational purposes.

