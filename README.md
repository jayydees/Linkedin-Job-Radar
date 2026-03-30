# LinkedIn Job Radar

An automated n8n workflow that scrapes LinkedIn for Product Manager job listings in Bangalore, extracts structured data using AI, deduplicates with vector search, and surfaces similar job recommendations — all hands-free.

## How It Works

```
Apify (Scrape) --> Pre-Filter (Bangalore only) --> Qdrant (Dedup by Job ID)
  --> Gemini 2.5 Flash (Extract 21 fields) --> Gemini Embedding (768-dim skill vector)
  --> Qdrant (Save + Find Similar Jobs) --> Google Sheets (Job Listings + Similar Jobs)
```

### Pipeline: Job Listings (33 nodes)

| Step | What happens | Tool |
|------|-------------|------|
| 1. Scrape | Fetches PM job listings from LinkedIn every 12h | Apify (`harvestapi/linkedin-job-search`) |
| 2. Pre-filter | Drops non-Bangalore jobs before processing (saves API costs) | n8n Code node |
| 3. Dedup | Checks Qdrant by Job ID — skips already-processed listings | Qdrant vector DB |
| 4. AI Extraction | Reads JD, extracts 21 structured fields as JSON | Gemini 2.5 Flash |
| 5. Embedding | Converts primary skills to 768-dim vector for semantic search | Gemini embedding-001 |
| 6. Store | Saves vector + payload to Qdrant, appends row to Google Sheets | Qdrant + Google Sheets |
| 7. Similar Jobs | Queries Qdrant for top 3 skill-similar jobs, logs to separate tab | Qdrant similarity search |

### Pipeline: Recruiter Posts (15 nodes)

Same pattern but for LinkedIn recruiter posts — scrapes every 6h, filters for PM hiring posts in Bangalore, extracts fields, and logs to a "Recruiter Posts" tab.

## 21 Extracted Fields

| # | Field | Description |
|---|-------|-------------|
| 1 | `post_id` | Unique LinkedIn job/post ID |
| 2 | `role` | Job title (e.g., Senior Product Manager) |
| 3 | `company_name` | Hiring company |
| 4 | `location` | Job location |
| 5 | `primary_skills` | Core skills required |
| 6 | `secondary_skills` | Nice-to-have skills |
| 7 | `must_have_skills` | Non-negotiable requirements |
| 8 | `years_of_experience` | Experience range (e.g., 3-5 years) |
| 9 | `looking_for_college_students` | Boolean flag |
| 10 | `intern` | Boolean flag |
| 11 | `salary_package` | Salary range if mentioned |
| 12 | `email` | Application email if available |
| 13 | `phone` | Contact phone if available |
| 14 | `hiring_intent` | One-sentence summary of the role |
| 15 | `author_name` | Recruiter/company name |
| 16 | `author_linkedin_url` | Recruiter's LinkedIn profile |
| 17 | `post_url` | Direct link to job listing |
| 18 | `date_posted` | When the job was posted |
| 19 | `date_processed` | When our workflow processed it |
| 20 | `keyword_matched` | Search keywords that matched |
| 21 | `hiring_urgency_score` | AI-scored urgency (0-10) |

## Qdrant Usage

### Dedup by Post ID
Before processing each job, we query Qdrant with a payload filter on `post_id`. If it exists, the job is skipped — preventing duplicate rows across scheduled runs.

### Semantic Search on Primary Skills
After extraction, Gemini embedding-001 converts the primary skills into a 768-dimensional vector stored in Qdrant. This enables:
- **Similar Jobs feature**: For every new job saved, we run a vector similarity search (score threshold >= 0.70) to find the top 3 most skill-similar jobs already in the database. Results are logged to a "Similar Jobs" tab in Google Sheets.
- **Future extensibility**: The stored vectors can power natural language job search, skill-based clustering, and recommendation systems.

## Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow orchestration |
| **Apify** | LinkedIn scraping (no cookies/login required) |
| **Gemini 2.5 Flash** | AI-powered field extraction with structured JSON output |
| **Gemini embedding-001** | 768-dim skill embeddings for semantic search |
| **Qdrant Cloud** | Vector database for dedup + similarity search |
| **Google Sheets** | Output dashboard (3 tabs: Job Listings, Recruiter Posts, Similar Jobs) |

## Setup Instructions

### 1. Get API Keys

| Service | How to get |
|---------|-----------|
| Apify | Sign up at [apify.com](https://apify.com), get API token from Settings |
| Gemini | Get API key from [Google AI Studio](https://aistudio.google.com/apikey) |
| Qdrant | Create free cluster at [cloud.qdrant.io](https://cloud.qdrant.io), get API key |
| Google Sheets | Set up OAuth2 credentials in n8n for Google Sheets |

### 2. Set Up Qdrant Collections

Create two collections in your Qdrant cluster:

- **`recruiter_posts`** — Size: 768, Distance: Cosine
- **`job_listings`** — Size: 768, Distance: Cosine

### 3. Set Up Google Sheet

Create a Google Sheet with 3 tabs:
- **`Recruiter Posts`** — Add the 21 column headers listed above
- **`Job Listings`** — Add the 21 column headers listed above
- **`Similar Jobs`** — Headers: `job_title`, `job_company`, `job_skills`, `job_url`, `similar_title`, `similar_company`, `similar_skills`, `similar_url`, `similarity_score`, `date_found`

### 4. Import Workflow

1. Open n8n
2. Go to **Workflows** > **Import from File**
3. Select `linkedin_job_radar_workflow.json`
4. Replace placeholder values in all HTTP Request nodes:
   - `YOUR_APIFY_API_TOKEN` — your Apify API token
   - `YOUR_GEMINI_API_KEY` — your Gemini API key
   - `YOUR_QDRANT_API_KEY` — your Qdrant API key
   - `YOUR_QDRANT_CLUSTER_URL` — your Qdrant cluster URL (without `https://`)
   - `YOUR_GOOGLE_SHEET_ID` — your Google Sheet document ID
5. Connect your Google Sheets OAuth2 credential to all 3 Sheets nodes
6. Activate the workflow

## Architecture Diagram

```mermaid
graph TD
    T["Schedule Trigger<br/>Every 12 hours"] --> A["Apify: Scrape LinkedIn Jobs<br/>6 PM titles x Bangalore geoId"]
    A --> B["Split & Pre-Filter<br/>Keep only India/Bangalore jobs"]
    B --> C["Loop: Each Job"]
    C --> D["Qdrant: Check if<br/>Job Already Exists"]
    D --> E{"New Job?"}
    E -- "No - skip" --> C
    E -- "Yes" --> F["Gemini 2.5 Flash<br/>Extract 21 Fields"]
    F --> G["Parse Fields"]
    G --> H{"Has Hiring<br/>Intent?"}
    H -- "No - skip" --> C
    H -- "Yes" --> I["Gemini Embedding<br/>768-dim skill vector"]
    I --> J["Build Qdrant Body"]
    J --> K["Qdrant: Save Job"]
    K --> SIM["Qdrant: Find Similar Jobs<br/>(vector similarity search)"]
    SIM --> FMT["Format Similar Results"]
    FMT --> SSIM["Google Sheets:<br/>Similar Jobs tab"]
    SSIM --> L["Prepare Sheet Row"]
    L --> M["Google Sheets:<br/>Job Listings tab"]
    M --> C
```

## Demo Video

[Loom video link here]

## License

MIT
