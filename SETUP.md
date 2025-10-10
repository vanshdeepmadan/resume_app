# Resume Tailor App - MVP Setup

## Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# Database (using SQLite for MVP)
# DATABASE_URL is automatically set for SQLite

# Gemini AI (Google's free AI model)
GEMINI_API_KEY="your-gemini-api-key-here"

# JWT Secret (for authentication)
JWT_SECRET="your-jwt-secret-here"
```

## Setup Steps

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up your environment variables** (see above)

3. **Generate Prisma client:**
   ```bash
   npx prisma generate
   ```

4. **Set up your database:**
   ```bash
   npx prisma db push
   ```

5. **Test Gemini connection:**
   - Start the development server: `npm run dev`
   - Visit: `http://localhost:3000/test`
   - Click "Test Gemini Connection" to verify your API key works

## MVP Features

- ✅ Database schema (Users, Resumes, Jobs, ResumeMatches, MasterResume, TailoredResume, CoverLetter)
- ✅ Gemini AI integration test
- ✅ Beautiful landing page
- ✅ Resume upload interface
- ✅ AI-powered resume optimization
- ✅ Job description input
- ✅ Job URL extraction (auto-fill from job postings)
- ✅ Targeted resume optimization
- ✅ Export functionality (PDF, DOCX, TXT)
- ✅ Master resume management
- ✅ Tailored resume creation (truthful, no false information)
- ✅ Cover letter generation
- ✅ Dashboard for managing all content
- ✅ Resume-to-job matching scores with detailed analysis
- ✅ Gap analysis and improvement recommendations
- ✅ Keyword matching analysis
- 🔄 User authentication (coming next)

## Database Models

- **User**: Basic user information with email/password
- **Resume**: User resumes with original and optimized content
- **Job**: Job descriptions and requirements
- **ResumeMatch**: Matching results between resumes and jobs
