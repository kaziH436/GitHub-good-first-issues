# Global Hack Week MLH project 
Developed a data visualization dashboard of good-first-issues data in GitHub using MongoDB as a database.

## Dependencies
  - pip install pymongo
Project Features

Fetch Issues from GitHub

Uses GitHub REST API.

Retrieves open issues labeled "good-first-issue".

Extracts title, repository, labels, URLs, and status.

Store Issues in MongoDB

Saves processed issues into a MongoDB Atlas database.

Includes script to delete specific collections when needed.

Streamlit Web Application

Displays issues with pagination.

Shows title, repository link, issue link, label link, status, and lock information.

Simple and easy-to-navigate interface.

Project Structure

delete_database.py Script to delete a collection in MongoDB.
github_scraper.py Fetches, processes, and inserts issues into MongoDB.
app.py Streamlit frontend to display issues.
requirements.txt Dependency list.
.env Environment variables (GitHub token, MongoDB credentials).
README.txt Documentation file.

Environment Variables

Create a .env file with the following values:

GITHUB_TOKEN=your_github_token
MONGODB_URI=your_mongodb_connection_string
MONGO_PASSWORD=your_mongodb_password
MONGODB_DATABASE=github_issues
MONGODB_COLLECTION=issues

Installation

Clone the repository:
git clone https://github.com/yourusername/repository-name.git

Install required dependencies:
pip install -r requirements.txt

Add the .env file with all required keys.

How to Fetch and Store Issues

Run the GitHub scraper script:
python github_scraper.py

This script:

Calls GitHub API

Stores raw JSON in a file

Processes the results

Inserts records into MongoDB

How to Delete a MongoDB Collection

Run the delete script:
python delete_database.py

This removes the selected collection from the database.

Running the Streamlit Application

Launch the dashboard:
streamlit run app.py

The app contains:

Pagination controls

Repository links

Issue links

Label links

Status indicators (open/closed, locked/unlocked)

Technologies Used

Python
GitHub REST API
MongoDB Atlas
Streamlit
dotenv
logging

Future Improvements

Add search and filters.
Add language-based filtering.
Add automatic scheduled data refresh.
Add caching for faster load time.
Add Docker support.

