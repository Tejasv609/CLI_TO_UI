# Auggie AI 🤖

**Auggie AI** is an intelligent, integrated Code Assistant designed to streamline your development workflow. It provides a seamless interface to manage both local projects and remote GitHub repositories, combined with an AI-powered chat interface that helps analyze, query, and modify your codebase.

## 🚀 Features

- **GitHub Integration**: Browse, search, and clone both public and private GitHub repositories directly from the UI.
- **Local Workspace Management**: Seamlessly switch between local folders and cloned repositories.
- **AI Code Assistant**: An integrated chat interface to help you analyze code, write new features, and understand complex logic.
- **Secure Authentication**: Uses personal access tokens and OAuth for secure GitHub API access.

## 🛠️ Tech Stack

**Frontend:**
- React.js
- Axios for API communication
- React Icons & Lucide React for UI elements
- CSS3 (Vanilla CSS with responsive styling)

**Backend:**
- Node.js & Express.js
- `@octokit/rest` for interacting with the GitHub REST API
- `isomorphic-git` for managing local Git repositories
- `passport` & `passport-github2` for secure OAuth authentication
- `multer` for file handling

## ⚙️ Setup and Installation

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd Auggie-AI
```

### 2. Backend Setup
Navigate to the `backend` directory and install dependencies:
```bash
cd backend
npm install
```

Configure your environment variables by creating a `.env` file in the `backend` folder:
```text
GITHUB_TOKEN=your_github_personal_access_token_here
GITHUB_USERNAME=your_github_username
PORT=5000
```

Start the backend server:
```bash
npm run dev
```

### 3. Frontend Setup
Open a new terminal, navigate to the `frontend` directory, and install dependencies:
```bash
cd frontend
npm install
```

Start the React application:
```bash
npm start
```

## 🔐 Security Notes
- The `.env` file is gitignored by default to prevent leaking secrets.
- Always keep your GitHub personal access token secure and never commit it to source control.

## 💡 Usage

1. Open `http://localhost:3000` in your browser.
2. Use the **GitHub** tab to authenticate and browse your repositories, or use the **Local** tab to load a local project folder.
3. Start chatting with the **Code Assistant** to get analysis and help on the selected workspace!
