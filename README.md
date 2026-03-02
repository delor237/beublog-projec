# beublog-projec
Frontend Project - Blog/Post Management System
A modern, responsive web application built with React 19 and Vite. This project features a full authentication flow, post creation with a rich text editor, and a dark/light theme toggle.

🚀 Features
User Authentication: Secure Login and Registration pages.

Rich Text Editing: Create and edit posts using react-quill.

Dynamic Routing: Seamless navigation using react-router-dom.

Responsive UI: Styled with Tailwind CSS and Lucide React icons.

State Management: Context-based Auth and Theme providers.

API Integration: Pre-configured axios instance for backend communication.

🛠️ Tech Stack
Framework: React 19

Build Tool: Vite

Styling: Tailwind CSS

Icons: Lucide React

Editor: React Quill

HTTP Client: Axios

📦 Installation
Follow these steps to get your development environment running:

Clone the repository:

Bash
git clone <your-repository-url>
cd frontend
Install Dependencies:
Due to React 19's strict peer dependency rules with older libraries (like react-quill), use the --legacy-peer-deps flag:

Bash
npm install --legacy-peer-deps
Initialize Tailwind CSS:

Bash
npx tailwindcss init -p
💻 Usage
To start the development server:

Bash
npm run dev
The application will be available at http://localhost:5173.

📂 Project Structure
src/api.js: Axios configuration for backend requests.

src/App.jsx: Main application routing and providers.

src/context/: Auth and Theme context logic.

src/pages/: Page components (Home, Login, Dashboard, etc.).

src/components/: Reusable UI elements like Navbar and Footer.
