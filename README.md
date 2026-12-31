# Global Hack Week MLH project 
Developed a data visualization dashboard of good-first-issues data in GitHub using MongoDB as a database.

## Dependencies
  - pip install pymongo

## Features
- Lists each issue's title, repository, URL, label, and status
- Links to the repository and to the label page
- Shows the total record count in the side panel, with 20 issues per page

## Architecture

```mermaid
flowchart LR
    API[GitHub Search API] -->|JSON| ING[main.py<br/>fetch and process]
    ING <-->|raw results| FILE[(JSON file)]
    ING -->|insert_many| DB[(MongoDB Atlas<br/>github_issues.issues)]
    DB --> APP[streamlit_app.py]
```

## Technologies

| Technology | Purpose |
|---|---|
| Python 3.10+ | Language |
| Streamlit | Web dashboard |
| MongoDB Atlas | Cloud database |
| PyMongo | MongoDB driver (synchronous) |
| Requests | GitHub API calls |
| python-dotenv | Loads settings from `.env` |
| GitHub REST Search API | Issue data source |
| Streamlit Community Cloud | Hosting |

## Setup
To run it locally, you need Python 3.10+, a MongoDB Atlas cluster and a GitHub personal access token.

```bash
git clone https://github.com/kaziH436/GitHub-good-first-issues.git
cd GitHub-good-first-issues
python -m venv venv
source venv/bin/activate      
pip install streamlit pymongo python-dotenv requests
```

Create a `.env` file in the project root (it is already in `.gitignore`):

```
GITHUB_TOKEN=your_github_token
MONGODB_URI=your_atlas_connection_string
```

## Run

```bash
streamlit run streamlit_app.py
```

## Key design decisions

| Decision | Benefit | Trade-off |
|---|---|---|
| Store issues in MongoDB | GitHub rate limit is not hit | Data will be stale until reloaded |
| Separate data loading from the dashboard | The hosted app needs only read access and no GitHub token | Loading is a manual step |
| Paginate with `skip` and `limit` | Its simple and small | Its slow with large data |

## Limitations
- No filtering
- The dashboard waits 5 seconds before loading each page

