## Setup Steps  

1. Clone the repository  
2. Navigate to backend folder  
3. Install dependencies using npm install  
4. Add API keys (Gemini, Groq) in environment variables  
5. Start backend server using npm start  
6. Navigate to frontend folder  
7. Run npm install and npm start  

## Code Structure  

### Frontend  
- src/App.js → Main logic and UI rendering  
- Components → RepoCard, BeginnerZones, SafeFiles, AI Insights  

### Backend  
- server.js → Entry point  
- routes/ → API endpoints  
- controllers/ → Request handling  
- services/ → Core logic  
- analyzers/ → Analysis modules  

## Key Features Implementation  

- GitHub API integration using Axios  
- Repository cloning using Simple-Git  
- File system analysis using FS-Extra  
- AI integration using Gemini and Groq APIs  

## Integration Details  
- Frontend communicates via REST API  
- Backend integrates with GitHub and AI services  
- Proxy configured for seamless local development  

## Repository Link  
https://github.com/riyaansheth/oss-new-repo