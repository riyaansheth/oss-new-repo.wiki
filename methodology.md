Step-by-Step Working

1. User inputs a GitHub repository URL
2. Frontend sends request to /api/analyze
3. Backend validates the URL
4. Repository metadata is fetched using GitHub API
5. Repository is cloned temporarily
6. File structure is analyzed to detect beginner zones
7. Git history is analyzed to identify safe files
8. AI services generate insights and summaries
9. Temporary files are deleted
10. Final results are returned to frontend

Algorithms / Logic Used

* Repository parsing using GitHub API
* File system traversal for structure analysis
* Commit history analysis using Git
* AI-based natural language insight generation

Data Flow

User Input → React → Express API → Services → Analyzers → AI Models → Response