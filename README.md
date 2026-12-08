✨ MR Perfect - Full-Stack Portfolio & Client Management System

https://img.shields.io/github/last-commit/your-username/mr-perfect-portfolio
https://img.shields.io/website?url=https%3A%2F%2Fmrxperfect.vercel.app
https://img.shields.io/badge/license-MIT-blue.svg
https://img.shields.io/badge/Status-Active-success

A modern, dynamic, and highly secure full-stack portfolio system built for developers, freelancers, and agencies. It features an interactive 3D frontend, a powerful AI assistant, a real-time admin dashboard, and dynamic localized pricing.

📖 Overview

MR Perfect is a comprehensive digital presence solution. It bridges the gap between a stunning visual portfolio and a robust backend infrastructure. From showcasing 3D web projects to managing real-time client inquiries, this system is designed for high performance, scalability, and secure client conversion.

✨ Key Features

🎨 Frontend (Client-Side)

· Interactive 3D Environment: Built with Three.js and Vanta.js for floating 3D elements and dynamic animated backgrounds.
· Smart Dynamic Pricing: Automatically detects the user's country via IP, fetches live exchange rates, and converts base prices to local currencies (e.g., INR, EUR, GBP) in real-time.
· AI Chatbot Integration: A custom AI assistant powered by advanced LLMs, trained to act as a business representative to answer queries and convert leads.
· Multi-Format Project Showcase: Supports 3 types of portfolio samples:
  · Single Code (HTML preview)
  · External Links (Live URLs)
  · Multi-File Projects (Full HTML/CSS/JS rendering)
· E-Commerce Ready: Toggle "For Sale" status for projects, set prices, and enable/disable buy or inquiry buttons.

🛡️ Admin Dashboard

· Real-Time Inbox: Live chat interface. Filter messages by "Sales Inquiry" or "General Chat."
· Full CRUD Operations: Manage profile details, social links, highlights, and all project samples dynamically.
· Sales & Analytics: Visual dashboard to track total free samples, paid products, and total user inquiries.
· Secure Authentication: Protected access restricted to specific admin accounts.

⚙️ Backend & Security

· RESTful API Architecture: Custom serverless backend handling authentication, AI prompts, and database queries.
· Advanced Route Protection: Configured to block direct browser access to backend directories and sensitive configuration files, ensuring zero source code exposure.
· Bot Protection: Integrated Google reCAPTCHA v3 for secure login and signup flows.
· Environment Segregation: All sensitive credentials and API keys are strictly managed via secure cloud environment variables.

---

🛠️ Tech Stack

Category Technologies
Frontend HTML5, CSS3 (Vanilla), JavaScript (ES6+)
3D & Graphics Three.js, Vanta.js (GLTF Models)
Backend Node.js, Express.js (Serverless)
Database Cloud Firestore (NoSQL)
Auth Firebase Authentication
AI Engine Custom LLM Integration
Hosting Vercel
Other APIs Google reCAPTCHA, Cloudinary, Open Exchange Rates

---

🏗️ High-Level Architecture

The system is built on a decoupled architecture:

1. Client Layer: Handles the UI, 3D rendering, and user interactions. Communicates with the backend via secure REST APIs.
2. Admin Layer: A separate, protected dashboard for managing content and interacting with clients.
3. Serverless Backend: Acts as a secure bridge between the frontend, the database, and third-party services (AI, Currency, Auth).
4. Database: Real-time NoSQL database ensuring instant data syncing across clients and admins.
---

📄 License

This project is licensed under the MIT License.

---

📞 Contact & Support

MR Perfect

· Website: mrxperfect.vercel.app
· Email: mrperfectguide.in@gmail.com

Built with precision, passion, and advanced full-stack architecture.
