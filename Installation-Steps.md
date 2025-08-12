# Application Installation Guide

This guide will walk you through setting up the application on your local machine for both macOS and Windows.
No coding experience required — just follow each step in order.

---

## Step 1: Install Required Software

Before you can run the app, you need a few tools installed.

1. Install an IDE (Code Editor)
An IDE is where you’ll view and run the project’s code.

Recommended options:

Visual Studio Code (Free) – easiest to get started with

[IntelliJ IDEA](https://www.jetbrains.com/idea/) – free for students, paid otherwise

💡 If you’re not a student, choose VS Code.

2. Install Python (Backend)
The backend (server) is written in Python.

Download the latest Python from:

Windows/macOS: https://www.python.org/downloads/

During installation on Windows, check the box “Add Python to PATH”.

To check it worked:

Open a terminal:

macOS: Open Terminal app

Windows: Open Command Prompt

Type:

bash
Copy
Edit
python --version
You should see something like Python 3.x.x.

3. Install Node.js + npm (Frontend)
The frontend (website UI) runs on React, which needs Node.js and npm.

Download from:

Windows/macOS: https://nodejs.org/en/download/

Choose LTS version (recommended for stability).

To check it worked:

bash
Copy
Edit
node --version
npm --version
4. Install Docker (Optional for now)
We’ll use Docker later for containerized deployments.

https://www.docker.com/get-started/

You can skip running Docker for now — just install it so you’re ready later.

Step 2: Get the Project Code
1. Clone the repository
Open VS Code or IntelliJ IDEA.

Find the option:

VS Code: View → Command Palette → Git: Clone

IntelliJ: File → New → Project from Version Control

Paste the repository URL provided to you (example):

bash
Copy
Edit
https://github.com/YourUsername/your-project.git
Choose a folder to save the project.

Once cloned, your IDE will show all the project files.

Step 3: Set Up and Run the Backend (Python)
Open the terminal inside your IDE

VS Code: View → Terminal

IntelliJ: View → Tool Windows → Terminal

Navigate to the backend folder (if your backend is in a subfolder):

bash
Copy
Edit
cd backend
Create a virtual environment
This keeps dependencies separate from your computer’s system.

bash
Copy
Edit
python -m venv venv
Activate the virtual environment

macOS:

bash
Copy
Edit
source venv/bin/activate
Windows:

bash
Copy
Edit
venv\Scripts\activate
Install backend dependencies:

bash
Copy
Edit
pip install -r requirements.txt
Run the backend:

bash
Copy
Edit
python app.py
or, if your backend uses Flask:

bash
Copy
Edit
flask run
You should see something like:

nginx
Copy
Edit
Running on http://127.0.0.1:5000/
Step 4: Set Up and Run the Frontend (React)
Open a second terminal in your IDE (keep the backend running in the first one).

Navigate to the frontend folder:

bash
Copy
Edit
cd frontend
Install frontend dependencies:

bash
Copy
Edit
npm install
Start the frontend:

bash
Copy
Edit
npm start
After a moment, your browser should open at:

arduino
Copy
Edit
http://localhost:3000
Step 5: View the App
Backend (API): http://localhost:5000/

Frontend (website): http://localhost:3000/

Both must be running at the same time for full functionality.

Troubleshooting
If python doesn’t work on Windows, try:

bash
Copy
Edit
py --version
and replace python in commands with py.

If npm start fails, delete the node_modules folder in frontend and run:

bash
Copy
Edit
npm install
If you see “permission denied” on macOS when activating the venv:

bash
Copy
Edit
chmod +x venv/bin/activate