# 🗳️ VoteSecure — Online Voting & Election Platform

VoteSecure is a responsive full-stack MERN application designed for secure, transparent, and role-based election management. It provides end-to-end workflows for public visitors, registered voters, and system administrators.

### 🌟 Key Features
- **Authentication & Authorization:** Secure registration, login, and access control using JWT and bcrypt password hashing.
- **Role-Based Access Control:** Distinct user flows for **Voters** (browse elections, cast single votes) and **Admins** (manage elections, candidates, users, and view analytics).
- **Election & Candidate Management:** Full CRUD operations for creating, updating, and monitoring election instances and candidate profiles.
- **Single-Vote Security:** Business logic ensuring one vote per user per election with vote confirmation workflows.
- **Responsive Dashboard:** Visual election results, voter turnout statistics, and real-time activity logs built with React and Tailwind CSS.

### 🛠️ Tech Stack
- **Frontend:** React, React Router, Tailwind CSS, Axios
- **Backend:** Node.js, Express.js, JSON Web Tokens (JWT)
- **Database:** MongoDB, Mongoose ODM
