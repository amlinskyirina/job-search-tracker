# Job Search Tracker | הצעד הבא

A responsive web application that helps job seekers organize
their job search, manage applications and track recruitment
progress in one place.

Built with React, JavaScript and Firebase, with a focus on
component-based architecture, responsive design, user experience
and software quality.

## 🚀 Live Demo

🌐 **[Open Live Application](https://job-search-tracker-dusky.vercel.app)**

🎬 **[Watch Video Demo - 45 seconds](https://job-search-tracker-dusky.vercel.app/job-search-tracker-demo-45s.mp4)**

## ✨ Key Features

- Create, view, edit and delete job applications (CRUD).
- Track recruitment progress with color-coded statuses.
- View detailed information about each job application.
- Validate required fields with visual feedback.
- Confirm deletion to prevent accidental data loss.
- Preserve application data across page reloads.
- Support Hebrew and Right-to-Left (RTL) layouts.
- Responsive design for desktop and mobile devices.

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| React | Component-based user interface |
| JavaScript (ES6+) | Application logic |
| HTML5 & CSS3 | Structure and styling |
| Styled Components | Component-level styling |
| React Router | Client-side navigation |
| Firebase Firestore | Cloud data storage |
| LocalStorage | Browser data persistence |
| Vite | Development and build tooling |
| Playwright | End-to-end test automation |
| GitHub Actions | Continuous Integration |
| Git & GitHub | Version control |
| Vercel | Cloud deployment |
| ESLint | Code quality |

## ⚛️ Frontend Architecture

The application follows a component-based architecture
that separates pages, reusable UI components and
application logic.

### Main Components

| Component | Responsibility |
|-----------|----------------|
| App.jsx | Main application and routing |
| JobsPage.jsx | Job applications overview |
| JobList.jsx | Rendering the collection of jobs |
| JobCard.jsx | Displaying individual job information |
| JobForm.jsx | Form handling and validation |
| JobDetailsPage.jsx | Viewing, editing and deleting jobs |

### Development Concepts

- Reusable React components
- State management with React Hooks
- Props and component communication
- Conditional rendering
- Dynamic list rendering
- Form handling and validation
- Client-side routing
- Event handling
- Data persistence

## 📱 Responsive Design & UI/UX

The application provides a consistent user experience
across different screen sizes.

- Responsive job card layouts
- Mobile-friendly interface
- Right-to-Left (RTL) support
- Color-coded application statuses
- Visual validation feedback
- Confirmation dialogs
- Clear navigation between pages

## 🔄 Application Status Workflow

| Status | Description |
|--------|-------------|
| Saved | Job saved for future application |
| CV Sent | Application submitted |
| Interview Scheduled | Interview arranged |
| Offer Received | Job offer received |
| Process Completed | Recruitment process finished |

## ☁️ Data Management

The application integrates Firebase and browser storage
to support data persistence.

- Firebase Firestore integration
- LocalStorage integration
- Create, Read, Update and Delete operations
- Data persistence after page refresh

## 🧪 Testing & Quality Assurance

Automated End-to-End tests were developed using Playwright
to verify critical user workflows and help prevent regressions.

### Automated Test Scenarios

| Test ID | Scenario | Expected Result |
|---------|----------|-----------------|
| TC-001 | Add a job application | New job appears in the list |
| TC-002 | Edit a job application | Changes persist after page reload |
| TC-003 | Cancel and confirm deletion | Cancellation preserves the job and confirmation removes it |

[View Automated Tests](https://github.com/amlinskyirina/job-search-tracker/tree/main/tests)

## ⚙️ Continuous Integration

GitHub Actions is used to automate the build and testing
process.

- Dependency installation
- Application build
- Playwright browser installation
- Firebase Emulator integration
- Automated E2E test execution

[View GitHub Actions](https://github.com/amlinskyirina/job-search-tracker/actions)

## 🌿 Git & Development Workflow

The project was managed using Git and GitHub.

- Feature-based branches
- GitHub Issues
- Pull Requests
- Code Review
- Merge management
- GitHub Projects

[View Issues](https://github.com/amlinskyirina/job-search-tracker/issues?q=is%3Aissue)

[View Pull Requests](https://github.com/amlinskyirina/job-search-tracker/pulls?q=is%3Apr)

## 📂 Project Structure

```text
job-search-tracker/
├── .github/
│   └── workflows/
├── public/
├── src/
├── tests/
├── firebase.json
├── firestore.rules
├── playwright.config.js
├── package.json
├── vercel.json
├── vite.config.js
└── README.md
```

## 💻 Getting Started

### Clone the repository

```bash
git clone https://github.com/amlinskyirina/job-search-tracker.git
```

### Navigate to the project

```bash
cd job-search-tracker
```

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Open the local URL displayed in the terminal.

### Build for production

```bash
npm run build
```

## 👩‍💻 About the Developer

### Irina Amlinsky

**Frontend Development | QA Automation | Medical Technology**

I developed this application to combine my frontend development
skills with my background in software testing.

My experience in medical technology has strengthened my
attention to detail, analytical thinking and understanding
of the importance of reliable and user-friendly software.

I am particularly interested in developing web applications
and contributing to innovative technology solutions,
including healthcare and medical software.

[GitHub Profile](https://github.com/amlinskyirina)

## 📄 License

See the [LICENSE](./LICENSE) file for details.
