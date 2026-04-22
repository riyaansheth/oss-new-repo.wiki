##### **Frontend (React App)**
- **Location**: frontend
- **Tech Stack**: React 18, React DOM, Create React App (for build/dev tooling).
- **Structure**:
  - `src/App.js`: Main component handling state (loading, data), API calls, and rendering.
  - `src/index.js`: Entry point that renders the app.
  - `public/index.html`: HTML template.
- **Responsibilities**:
  - User input: Form to enter a GitHub repo URL.
  - API Communication: POST request to backend `/api/analyze` with the URL.
  - UI Rendering: Displays repo metadata, beginner zones, safe files, and AI insights (Gemini/Groq) in a clean, card-based layout.
  - Loading States: Shows progress steps (e.g., "Cloning repository locally...") during analysis.
  - Proxy: Configured to proxy API calls to `http://localhost:3001` (backend).
- **Key Components** (from App.js):
  - `RepoCard`: Shows repo name, description, stars, forks, issues.
  - `BeginnerZones`: Lists file types/paths identified as beginner-friendly.
  - `SafeFiles`: Displays files from recent Git history that are safe for beginners.
  - `GeminiInsight` & `GroqInsight`: Render AI-generated summaries and deep analyses.

##### **Backend (Node.js/Express API)**
- **Location**: backend
- **Tech Stack**: Node.js (ES modules), Express, with libraries like Axios (HTTP), Simple-Git (Git ops), FS-Extra (file system), and AI SDKs (Google Generative AI, Groq).
- **Structure**:
  - server.js: Main entry point – sets up Express app, middleware (CORS, JSON), routes, and health check.
  - `routes/analyze.js`: Defines API endpoints (`/api/analyze`, `/api/insights/groq`).
  - `controllers/analyzeController.js`: Handles request validation (ensures GitHub URLs), extracts owner/repo, and delegates to service layer.
  - `services/`: Core business logic.
    - analysisService.js: Orchestrates the entire analysis pipeline.
    - `githubService.js`: Fetches repo metadata (stars, description, etc.) via GitHub API.
    - `gitService.js`: Clones repos temporarily to `/temp/repos/` and cleans up.
    - `geminiService.js`: Integrates with Google's Generative AI for insights.
    - `groqService.js`: Uses Groq AI (Llama models) for summaries, deep analysis, and community insights.
  - `analyzers/`: Specialized analysis modules.
    - `structureAnalyzer.js`: Scans repo file structure to identify "beginner zones" (e.g., config files, docs).
    - `gitHistoryAnalyzer.js`: Analyzes recent Git commits to find actively maintained, beginner-safe files.
    - `explanationGenerator.js`: Generates human-readable explanations and onboarding guides.
- **Responsibilities**:
  - **API Layer**: Receives POST requests with repo URLs, validates them, and returns JSON responses.
  - **Analysis Pipeline** (in analysisService.js):
    1. Fetch repo metadata from GitHub.
    2. Clone the repo locally (temporary).
    3. Analyze file structure and Git history.
    4. Generate explanations and onboarding guides.
    5. Query AI services (Gemini for mentor insights, Groq for summaries/deep dives/community).
    6. Clean up cloned repo.
    7. Return combined results (metadata + zones + files + AI insights).
  - **Error Handling**: Graceful failures (e.g., if AI services fail, it logs but continues).
  - **Security/Validation**: Only accepts GitHub URLs; sanitizes inputs.
- **Endpoints**:
  - `POST /api/analyze`: Main analysis endpoint.
  - `POST /api/insights/groq`: Alias for Groq-focused analysis.
  - `GET /health`: Simple health check.