# 🤖 AI ATS Resume Automation

> An end-to-end AI-powered job application assistant built with **n8n**, **Google Gemini**, **Apify**, **Google Drive**, and **Supabase** that automatically discovers new jobs, tailors your resume for each role, generates ATS-optimized PDFs, stores processed jobs, and emails everything to you.

---

## ✨ Features

- 🔍 Automatically searches LinkedIn for new job postings
- 🎯 Filters duplicate jobs using Supabase
- 📄 Extracts your master resume from Google Drive
- 🤖 Uses Google Gemini to tailor your resume for every job description
- ✅ Optimizes resumes for Applicant Tracking Systems (ATS)
- 📑 Generates professional PDF resumes automatically
- ☁️ Uploads generated resumes to Google Drive
- 🔗 Creates shareable Drive links
- 📧 Sends a daily email containing:
  - Job links
  - Company names
  - Generated ATS resumes
- 🗄️ Stores processed jobs in Supabase to prevent duplicate processing
- ⏰ Runs automatically every day at 7 AM

---

# 🏗 Workflow Architecture

```text
                Schedule Trigger
                       │
                       ▼
             Workflow Configuration
                       │
                       ▼
        Download Resume from Drive
                       │
                       ▼
            Extract Resume Text
                       │
                       ▼
          Build LinkedIn Search URL
                       │
                       ▼
              Fetch Jobs (Apify)
                       │
                       ▼
            Parse Job Descriptions
                       │
                       ▼
        Remove Previously Seen Jobs
                       │
                       ▼
          ATS Resume Optimization
              (Google Gemini)
                       │
                       ▼
             Generate LaTeX Resume
                       │
                       ▼
               Compile PDF Resume
                       │
                       ▼
           Upload PDF to Drive
                       │
                       ▼
             Share PDF Publicly
                       │
                       ▼
           Store Job in Supabase
                       │
                       ▼
            Email Daily Summary
```

---

# ⚙ Tech Stack

| Category | Technology |
|-----------|------------|
| Workflow Automation | n8n |
| LLM | Google Gemini |
| Job Scraping | Apify LinkedIn Jobs Scraper |
| Database | Supabase |
| Storage | Google Drive |
| Email | Gmail API |
| Resume Generation | LaTeX |
| PDF Compiler | YTO Tech LaTeX API |

---

# 📂 Workflow Components

## 1. Configuration

Stores:

- Resume File ID
- Search Query
- User Email
- Apify Credentials
- Supabase Credentials

---

## 2. Resume Processing

- Downloads resume
- Extracts text
- Makes it available for AI optimization

---

## 3. Job Discovery

Searches LinkedIn using Apify.

Supports customizable search queries such as:

```

Software Engineer Bangalore
Backend Engineer Hyderabad
Java Developer Chennai

```

---

## 4. Duplicate Detection

Before processing a job:

- Checks Supabase
- Skips already processed jobs
- Prevents duplicate resumes

---

## 5. AI Resume Optimization

Google Gemini:

- Reads your resume
- Reads the job description
- Rewrites resume for ATS
- Improves keyword matching
- Preserves factual information

---

## 6. Resume Generation

Creates:

- Professional LaTeX resume
- ATS-friendly formatting
- PDF output

---

## 7. Google Drive Upload

Automatically:

- Uploads PDF
- Shares publicly
- Generates viewable link

---

## 8. Email Notification

Daily email includes:

- Company
- Job Title
- Job Link
- Resume PDF

---

# 🗄 Supabase Schema

```sql
create table jobs (
    id bigint generated always as identity primary key,
    job_url text unique,
    job_title text,
    company text,
    processed_at timestamptz default now()
);
```

---

# 🔑 Required Credentials

Before running the workflow, configure:

- Google Drive OAuth
- Gmail OAuth
- Google Gemini API
- Apify API Token
- Supabase URL
- Supabase Service Role Key

---

# 🚀 How It Works

1. Workflow starts every morning.
2. Fetches latest LinkedIn jobs.
3. Removes duplicates.
4. Optimizes resume for every job.
5. Generates ATS-friendly PDF.
6. Uploads PDF to Google Drive.
7. Saves processed job.
8. Sends email with all generated resumes.

---

# 📸 Example Output

For every matching job:

```

Software Engineer — Google

↓

ATS Optimized Resume

↓

PDF Generated

↓

Uploaded to Google Drive

↓

Email Delivered

```

---

# 📈 Future Improvements

- Support multiple job roles automatically
- Support multiple locations
- Company whitelist/blacklist
- ATS score visualization
- Cover letter generation
- One-click job application
- Slack/Discord notifications
- Resume version history
- AI interview preparation

---

# ⭐ Why This Project?

Applying manually to hundreds of jobs is repetitive.

This workflow automates the entire process:

- Find jobs
- Tailor resume
- Generate PDF
- Store history
- Deliver results

All without manual intervention.

---

# 📜 License

MIT License
