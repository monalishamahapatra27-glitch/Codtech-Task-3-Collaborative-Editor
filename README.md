Project: Real-Time Collaborative Text Editor
Platform: MERN (MongoDB, Express, React, Node.js) with Socket.IO

----------------------------------------------------------------------
**IMPORTANT: How to Use These Files**
----------------------------------------------------------------------
Before you begin, you must extract the project files from the compressed folder (e.g., .zip). Do not try to run the application from within the compressed file.

1.  **Extract**: Right-click the downloaded file and select "Extract All..." or "Unzip".
2.  **Navigate**: Open the newly created folder to find the project files (`server.js`, `package.json`, etc.).
3.  **Follow the setup steps below** from inside the extracted folder.

----------------------------------------------------------------------
Overview
----------------------------------------------------------------------
[cite_start]This is a real-time collaborative text editor that allows multiple users to edit the same document simultaneously[cite: 11]. [cite_start]Changes are reflected in real-time for all participants[cite: 11, 18].

----------------------------------------------------------------------
Features
----------------------------------------------------------------------
- [cite_start]**Real-Time Editing**: See changes from other users as they happen[cite: 12].
- [cite_start]**Rich Text Formatting**: Includes basic formatting options like bold, italic, and underline[cite: 13].
- [cite_start]**Collaborator Avatars**: See who else is currently viewing the document[cite: 14].
- [cite_start]**Dynamic Document Titles**: Edit the document's title in real-time[cite: 14].

----------------------------------------------------------------------
Tech Stack
----------------------------------------------------------------------
- [cite_start]**Frontend**: React [cite: 15]
- [cite_start]**Backend**: Node.js, Express [cite: 15]
- [cite_start]**Real-Time Engine**: Socket.IO [cite: 15]
- [cite_start]**Database**: MongoDB (for future document storage) [cite: 15]

----------------------------------------------------------------------
Prerequisites
----------------------------------------------------------------------
- [cite_start]Node.js (which includes npm) [cite: 15]
- [cite_start]MongoDB [cite: 15]

----------------------------------------------------------------------
Installation & Setup
----------------------------------------------------------------------
**Backend**
1. [cite_start]Navigate to the `backend` directory: `cd backend` [cite: 15]
2. [cite_start]Install dependencies: `npm install` [cite: 15]
3. [cite_start]Start the server: `npm start` [cite: 15]
   - [cite_start]The backend will be running at http://localhost:3001[cite: 15].

**Frontend**
1. [cite_start]Navigate to the project's root directory[cite: 16].
2. [cite_start]Install dependencies: `npm install` [cite: 16]
3. [cite_start]Start the React application: `npm start` [cite: 16]
   - [cite_start]The frontend will open in your browser at http://localhost:3000[cite: 16].

----------------------------------------------------------------------
Usage
----------------------------------------------------------------------
[cite_start]Once both the backend and frontend are running, you can open multiple browser tabs to http://localhost:3000 to simulate multiple users[cite: 17]. [cite_start]Any text you type in one tab will appear in the others in real-time[cite: 18].
