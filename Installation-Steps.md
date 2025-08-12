# Application Installation Guide

This guide will walk you through setting up the application on your local machine for both macOS and Windows.
No coding experience required — just follow each step in order.

---

## Step 1: Install Required Software

### 1. Install an IDE (Code Editor)

**Recommended options:**

* [Visual Studio Code](https://visualstudio.microsoft.com/downloads/) (Free) – easiest to get started with

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/6759dddc-7f51-4c5f-99f1-fa65075d5e95" />

* [IntelliJ IDEA](https://www.jetbrains.com/academy/student-pack/) – free for students, paid otherwise

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/1dc3d9df-2a64-4513-b934-e6ae06bd305d" />

### 2. Install Python (Backend)

1. Follow the link below and download Python.

    * Windows/macOS: https://www.python.org/downloads/

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/8b190e40-3c6f-4a9d-9226-2abab1ce7211" />

2. **During installation on Windows, check the box “Add Python to PATH”.**

3. *To check it worked:*

    * Open a terminal:

         * on macOS: Open Terminal app
    
         * on Windows: Open Command Prompt

    * Type: `python --version`

    * You should see something like Python 3.x.x.

<img width="720" height="240" alt="image" src="https://github.com/user-attachments/assets/1632d611-69d1-44ef-9c8e-32be40ace154" />

### 3. Install Node.js + npm (Frontend)

1. Download from: https://nodejs.org/en/download/

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/61dc6b1f-9c08-4e83-98fc-c72ad95fa02b" />

2. To check if it worked open the terminal again and type:
 
   * 'node --version'
 
   * 'npm --version'

   * You should see something like below. Note, mine might be smaller numbers, this does not matter.

<img width="720" height="240" alt="image" src="https://github.com/user-attachments/assets/d7e1f428-ec81-44e3-be59-bbab9095e72b" />

### 4. Install Docker **(Optional for now)**

1. Download at https://www.docker.com/get-started/

2. You can skip running Docker for now — just install it so you’re ready later.

---

## Step 2: Get the Project Code

### 1. Clone the repository

1. Open VS Code or IntelliJ IDEA.

    * **VS Code**: View → Command Palette → Git: Clone

    * **IntelliJ**: File → New → Project from Version Control

2. Paste the repository URL provided to you (example):

    * 'https://github.com/YourUsername/your-project.git'

3. Choose a folder to save the project.

4. Once cloned, your IDE will show all the project files.

---

## Step 3: Set Up and Run the Backend (Python)

1. Open the terminal inside your IDE

    * **VS Code:** View → Terminal

    * **IntelliJ:** View → Tool Windows → Terminal

2. Type: 'python -m venv venv'

3. Then, to make sure it is running type:

    * macOS: 'source venv/bin/activate'

    * Windows: 'venv\Scripts\activate'

4. Type: 'pip install -r requirements.txt'

5. Finally, type: 'python backend/app.py'

    * You should see something like:

<img width="720" height="240" alt="image" src="https://github.com/user-attachments/assets/2178e19f-c9b0-436f-8f81-7c7c0d8d0642" />

6. To ensure it worked, go to: http://127.0.0.1:5000/api/hello

<img width="720" height="240" alt="image" src="https://github.com/user-attachments/assets/c807bcb2-8a27-4702-9284-48f051d382c6" />

---

## Step 4: Set Up and Run the Frontend (React)

1. Open a second terminal in your IDE (keep the backend running in the first one).

<img width="586" height="152" alt="image" src="https://github.com/user-attachments/assets/29cb9720-c44b-4208-9e51-76966414d2a8" />

2. Type: 'cd frontend'

3. Type: 'npm install'

4. Type: 'npm start'

    * If it ask "Something is already running, do you wanna use another port", just type 'Y'

    * After a moment, your browser should open at: http://localhost:3000

---

**That is it, now you should be able to see the application**