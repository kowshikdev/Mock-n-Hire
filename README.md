# Mock'n-Hire: An AI-Powered Hiring Suite

[![Conference](https://img.shields.io/badge/IEEE%20ICCCNT%202025-Presented-blue)](https://16icccnt.com/)

**Mock'n-Hire** pairs LLM-based résumé screening for recruiters with adaptive, spoken practice
interviews for candidates.

The research version was presented at the **16th International Conference on Computing,
Communication and Networking Technologies (ICCCNT 2025)**; the paper is in press (see
[Publication](#-publication)). The code in this repository has since been rebuilt, so it
differs from the system described in the paper; see [Paper vs. this repo](#paper-vs-this-repo).

***

## 📸 Screenshots

Here is a look at the Mock'n-Hire platform in action.

| Recruiter Dashboard | Candidate Screening & Analysis |
| :---: | :---: |
| ![Recruiter dashboard showing screening campaigns](assets/Recruiter.png) | ![Detailed candidate view with score breakdown](assets/Screening.png) |

***

## ✨ Key Features

**For recruiters**

* **LLM résumé ranking:** each résumé is scored against the job description by an LLM that
  returns a structured verdict built from experience and project sub-scores, with
  recruiter-set weights.
* **Robust résumé parsing:** PDF and DOCX, including two-column layouts and DOCX tables.

**For candidates**

* **Time-boxed, adaptive practice interviews:** pick 15, 30 or 45 minutes. The session plans
  warm-up, technical, behavioural, situational and closing phases, and adjusts difficulty
  with a 2-down/1-up staircase over five named tiers.
* **A spoken conversation, not a form:** the interviewer speaks each question (Groq TTS with
  a browser fallback), end-of-turn is detected from silence, and answers are transcribed with
  Whisper.
* **Grounded questions:** an optional job description drives a résumé-vs-role gap analysis,
  and a background research agent (deepagents + Tavily) can ground technical questions in
  the named company's real interview themes.
* **Rubric feedback:** each answer is scored on relevance, specificity, depth, structure and
  evidence. The final score is difficulty-weighted. Speaking pace is shown as private coaching
  and never affects the score.
* **Video is never recorded,** and no emotion is inferred from the candidate's face or voice.

***

## 📊 Paper results

From the ICCCNT 2025 paper (250 anonymised résumés, 5 job descriptions):

| Metric | Result |
| --- | --- |
| Precision@10 (résumé ranking) | 86.4% |
| Top-5 accuracy | 88.2% |
| MRR | 0.79 |
| Stress identification accuracy | 82% |

### Paper vs. this repo

The paper's system included a MobileNetV2 model for emotion and stress detection from the
interview video. That component has been **removed** from this codebase: under EU AI Act
Article 5(1)(f), inferring emotions of people in workplace and recruitment settings is
prohibited. The stress figure above is a result of the paper's system and is not produced
by the current code. The paper's semantic-matching pipeline has likewise been replaced by
the structured LLM ranking described above.

***

## 🏗️ System Architecture

1. **Résumé screening:** a recruiter uploads a batch of résumés. The FastAPI backend parses
   each one, asks the LLM for a structured score against the job description and the
   recruiter's weights, and returns a ranked list to the dashboard.
2. **Practice interview:** `POST /interview/sessions` opens a session with a fixed
   self-introduction question while a background job prepares role-specific material. Each
   turn is one REST round-trip (`POST /interview/sessions/{id}/turn`, audio in the body):
   transcribe, assess, choose the next question. `GET /interview/sessions/{id}/report`
   returns the rubric report.
3. **Data & auth:** Supabase provides Postgres, storage (with row-level security scoped to
   the session owner) and authentication.

***

## 💻 Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS |
| **Backend** | Python, FastAPI |
| **AI/ML** | Groq-hosted LLMs (`llama-3.1-8b-instant`, `openai/gpt-oss-120b`), Whisper (`whisper-large-v3-turbo`), Groq TTS, deepagents, Tavily |
| **Database & Cloud** | Supabase (Postgres, storage, auth), Railway (API), Vercel (UI) |

***

## 🚀 Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

* Python 3.9+
* Node.js and npm
* Supabase account for database and authentication keys.

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kowshikdev/Mock-n-Hire.git
    cd Mock-n-Hire
    ```

2.  **Setup the Backend (`api/`):**
    ```bash
    # Navigate to the backend directory
    cd api

    # Create and activate a virtual environment
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`

    # Install Python dependencies
    pip install -r requirements.txt
    ```

3.  **Setup the Frontend (`ui/`):**
    ```bash
    # From the repo root, navigate to the frontend directory
    cd ui

    # Install Node.js dependencies
    npm install
    ```

4.  **Environment Variables:**
    * Create a `.env.local` file in `ui/` for the frontend and add your Supabase project URL and anon key.
    * Create a `.env` file in `api/` for the backend: `LLM_API_KEY` (Groq) is required; `TAVILY_API_KEY` is optional. See `CLAUDE.md` for the model and TTS variables.

### Running the Application

1.  **Start the Backend Server:**
    * From `api/`, run the FastAPI application (recruiter service).
    ```bash
    uvicorn api_service:app --reload
    ```

2.  **Start the Frontend Development Server:**
    * In a new terminal, from `ui/`, run the Next.js app.
    ```bash
    npm run dev
    ```
    * Open your browser and navigate to `http://localhost:3000`.

***

## 📁 File Structure

This is a monorepo: a Next.js frontend (`ui/`) and a FastAPI backend (`api/`)
in one repository.
```
.
├── ui/           # Next.js frontend (app/, components/, lib/, hooks/, config)
├── api/          # FastAPI backend + resume/interview ML services
├── assets/       # README screenshots
├── CLAUDE.md     # Repo guide for AI coding agents
├── README.md     # You are here!
└── LICENSE
```

> **Deploying:** on Vercel, set the project's **Root Directory to `ui`** (the
> frontend lives there, not at the repo root). The `api/` backend deploys
> separately (e.g. Render / Railway / Fly).
***

## ✍️ Authors

This project was developed by researchers from Amrita Vishwa Vidyapeetham, India.

* **Kowshik Padala**
* **Rahul Thota**
* **Teja Sai Sathwik Peruri**
* **Anjali T**

***

## 📜 Publication

K. Padala, R. Thota, P. T. S. Sathwik, Anjali T. **"Mock'n-Hire: An AI System for Automated
Resume Screening and Real-Time Emotion-Aware Interview Feedback."** 16th International
Conference on Computing, Communication and Networking Technologies (ICCCNT 2025), IEEE.
Paper ID 9838. Presented; in press.

```bibtex
@inproceedings{padala2025mocknhire,
  author    = {Padala, Kowshik and Thota, R. and Sathwik, P. T. S. and T, Anjali},
  title     = {Mock'n-Hire: An AI System for Automated Resume Screening and Real-Time Emotion-Aware Interview Feedback},
  booktitle = {16th International Conference on Computing, Communication and Networking Technologies (ICCCNT)},
  publisher = {IEEE},
  year      = {2025},
  note      = {In press}
}
```

***

## 📜 License

This project is licensed under the MIT License.
