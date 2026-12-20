# CivicPath 🏛️
### One task. One personalized path.

**CivicPath** is a Civic Process Automation Platform designed to simplify complex government procedures and make civic services more accessible to citizens.

Government-related processes often involve navigating multiple websites, collecting documents, understanding eligibility criteria, identifying the correct departments, and following complicated application procedures.

CivicPath addresses this problem by transforming fragmented civic-service information into a structured, personalized, and actionable workflow.

Instead of searching across multiple sources, citizens can use CivicPath to understand exactly what they need, which steps they must complete, and how to proceed.

---

## 🌐 Project Overview

CivicPath provides a centralized platform where users can explore civic services, describe their requirements, organize necessary documents, and follow personalized workflows.

The platform aims to make government procedures:

- **Simpler:** Present complicated procedures as understandable steps.
- **Organized:** Keep requirements, documents, departments, and application information together.
- **Personalized:** Generate workflows based on the user's selected service and location.
- **Transparent:** Provide references to official government sources.
- **Trackable:** Allow citizens to monitor their progress through different stages.

---

## ✨ Key Features

### 1. Civic Service Catalog
- Browse available civic services.
- Explore services by categories such as Business, Personal, and Property.
- Search for specific government-related services.
- View relevant service information and requirements.

### 2. Personalized Task Creation
- Describe your civic requirement in natural language.
- Select your state, city, and local authority.
- Choose from suggested civic services.
- Generate a structured workflow based on the selected task.

### 3. Document Assistance
- Upload documents in PDF, JPG, and PNG formats.
- Organize documents according to civic-service requirements.
- View document verification statuses.
- Identify documents that are missing or require additional review.

### 4. Interactive Workflow Visualization
- Visualize the complete civic procedure through a structured workflow.
- Understand dependencies between different steps.
- Explore individual steps to view their requirements.
- Check prerequisites, required documents, departments, fees, and processing times.
- Mark completed steps and track progress.

### 5. User Dashboard
- View ongoing civic tasks.
- Monitor workflow completion.
- Track recent activities.
- Access task-related information from a centralized dashboard.

### 6. Document Library
- Access uploaded documents in one place.
- View documents associated with different civic tasks.
- Keep track of document-related information.

### 7. Administrative Dashboard
- Manage civic-service information.
- Review service verification statuses.
- Identify outdated information and sources requiring verification.
- Edit service details, departments, document requirements, fees, and processing information.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling, layouts, and responsive design |
| JavaScript | Frontend functionality and interactions |
| LocalStorage | Demo data persistence |
| REST API Architecture | Backend integration readiness |

**Development Approach:** Vanilla JavaScript without external frontend frameworks or build tools.

---

## 📁 Project Structure

```text
CivicPath/
│
├── index.html
├── about.html
├── login.html
├── services.html
├── task.html
├── documents.html
├── workflow.html
├── step.html
├── dashboard.html
├── documents-library.html
├── admin.html
│
├── css/
│   ├── global.css
│   ├── landing.css
│   ├── forms.css
│   ├── dashboard.css
│   ├── workflow.css
│   └── admin.css
│
├── js/
│   ├── api/
│   │   ├── api.js
│   │   ├── auth-api.js
│   │   ├── services-api.js
│   │   ├── tasks-api.js
│   │   ├── documents-api.js
│   │   ├── workflow-api.js
│   │   ├── progress-api.js
│   │   └── admin-api.js
│   │
│   ├── mock/
│   │   ├── services-data.js
│   │   ├── task-data.js
│   │   ├── document-data.js
│   │   ├── workflow-data.js
│   │   └── user-data.js
│   │
│   ├── pages/
│   │   ├── admin.js
│   │   ├── dashboard.js
│   │   ├── documents-library.js
│   │   ├── documents.js
│   │   ├── services.js
│   │   ├── step.js
│   │   ├── task.js
│   │   └── workflow.js
│   │
│   ├── auth.js
│   └── global.js
│
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these steps to run CivicPath locally on your computer.

### Prerequisites

You will need:

- Git
- A modern web browser (Chrome, Edge, Firefox, etc.)
- Visual Studio Code (recommended)

**Note:** Node.js is optional. The project does not require any package installation or build process.

### Step 1: Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/YOUR-USERNAME/CivicPath.git
```

Navigate into the project directory:

```bash
cd CivicPath
```

Replace `YOUR-USERNAME` with your GitHub username.

### Step 2: Run the Website

**Option 1: Using Visual Studio Code (Recommended)**

1. Open the CivicPath folder in VS Code.
2. Install the Live Server extension if it is not already installed.
3. Right-click on `index.html`.
4. Select **Open with Live Server**.
5. The website will open in your default browser.

**Option 2: Using Python**

If Python is installed, execute:

```bash
python -m http.server 5500
```

On Windows, you can also use:

```bash
py -m http.server 5500
```

Open the following address in your browser:

```text
http://localhost:5500
```

**Option 3: Using Node.js**

If Node.js is installed:

```bash
npx serve .
```

Open the local URL displayed in your terminal.

---

## 🚀 Exploring the Application

Once the website is running, you can explore the following sections:

| Page | Description |
|---|---|
| `index.html` | Main landing page |
| `services.html` | Browse available civic services |
| `task.html` | Create a new civic task |
| `documents.html` | Upload and review documents |
| `workflow.html` | Explore the personalized workflow |
| `step.html` | Review individual workflow steps |
| `dashboard.html` | Track tasks and progress |
| `documents-library.html` | Access uploaded documents |
| `admin.html` | Administrative service management |
| `about.html` | Learn about CivicPath |

**Suggested Demo Flow:**

1. Open the homepage.
2. Navigate to Start a Civic Task.
3. Enter your requirement and location.
4. Proceed to document assistance.
5. Generate your personalized workflow.
6. Explore the individual workflow steps.
7. Mark steps as completed.
8. Visit your dashboard to monitor progress.

You can also explore the administrative dashboard to understand how service information is managed and verified.

---

## 🏗️ Application Architecture

CivicPath follows a modular, API-oriented frontend architecture.

The application separates presentation, page-level functionality, API services, and mock data.

```text
          USER INTERFACE
                |
                v
       HTML + CSS Components
                |
                v
       JavaScript Page Logic
                |
                v
        API SERVICE LAYER
                |
          --------------
          |            |
          v            v
      MOCK DATA    REST API
          |            |
          v            v
      LocalStorage   Backend
                       |
                       v
                  Database /
                  External APIs
```

### API Integration

The API configuration is centralized in:

```text
js/api/api.js
```

The application currently uses mock data to demonstrate its functionality without requiring a running backend.

To prepare the application for backend integration, the configuration provides:

```javascript
const API_CONFIG = {
    BASE_URL: "http://localhost:5000/api",
    USE_MOCK_DATA: true,
    MOCK_LATENCY_MS: 500
};
```

The `USE_MOCK_DATA` setting determines whether the application uses local mock data or communicates with a backend through REST API requests.

This architecture allows backend integration without requiring major changes to the existing frontend pages.

---

## 🔮 Future Scope

CivicPath is designed to support further development and integration.

Potential enhancements include:

- Integration with real government APIs and official portals.
- Backend implementation with a production database.
- OCR-based document extraction and verification.
- Automated analysis of civic-service requirements.
- More advanced workflow generation based on user eligibility and prerequisites.
- Real authentication and secure document storage.
- Improved administrative verification and source monitoring.

---

## ⚠️ Project Disclaimer

CivicPath is a prototype developed to demonstrate the concept of simplifying civic-service procedures.

The current implementation uses structured mock data and simulated authentication, document processing, and API interactions.

It is **not an official government platform**, and it does not submit applications on behalf of users.

Users should always verify requirements, fees, eligibility criteria, and application procedures through the respective official government portals.

---

## 👨‍💻 Contributors

Mahesh Podili, Kushal Sawant (myself), Bhargav Mane and Sweksha Patil developed this Demo Website as a Project for our College's Internal Hackathon

---

### CivicPath
**Making complex civic procedures easier to understand, organize, and complete.**
