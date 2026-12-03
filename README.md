# TechPath — AI Engineering Roadmap & Career Guidance

TechPath is a full-stack educational platform designed to guide AI engineering students from their first year of college through placement preparation. Developed collaboratively as a college project, it combines structured learning roadmaps, career resources and AI-powered tools.

**Status:** Completed college team project; feature development has concluded.

**Deployment:** [TechPath on Render](https://aitechpath.onrender.com)

## Features

- Year-wise AI engineering roadmaps (first through fourth year)
- Learning resources, certification guidance and technical blogs
- Groq-powered AI chatbot
- Resume builder, ATS scoring and PDF export
- Account registration, login and personalized student dashboard
- Saved resume creation, editing and deletion

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| AI integration | Groq API |
| Deployment | Render |

## Contributors

- [Yash Arjun Bilange](https://github.com/YashArjunBilange) — database development, deployment and repository ownership.
- [Tejas Choudhar](https://github.com/Tejaz-ai) — major frontend development contribution and backend development.
- [Abhishek Chavan](https://github.com/AbhishekChavan19) — website layout planning.

## Local development

Install dependencies with `npm install`. Configure the required environment variables before starting the server with `node server.js`.

Required configuration includes `MONGODB_URI`, `SECRET` and `GROQ_API_KEY`. Use your own credentials and never commit secrets. Review the backend configuration and rotate any previously exposed credentials before running or redeploying the application.

## Additional documentation

- [Database setup](DATABASE_SETUP.md)
- [Login system](LOGIN_SYSTEM.md)
- [Resume feature guide](RESUME_FEATURE_GUIDE.md)

## Project scope

This is an academic team project, not a production security-certified service. The ATS score is an application-generated estimate, not a guarantee of hiring outcomes.
