# AI Digest

An AI-powered daily briefing that gathers AI news and YouTube updates, turns them into concise technical summaries, ranks them against your interests, and sends the best stories to your inbox.

## What it does

```text
YouTube + OpenAI News + Anthropic feeds
                 |
                 v
          PostgreSQL storage
                 |
                 v
     Transcript / article extraction
                 |
                 v
       Gemini-powered digest creation
                 |
                 v
      Personalized ranking and email
```

- Collects recent content from configured YouTube channels, OpenAI News, and Anthropic feeds.
- Stores source metadata in PostgreSQL and avoids duplicate records.
- Fetches YouTube transcripts and extracts article content for processing.
- Uses Google Gemini to create structured titles and concise summaries.
- Prioritizes stories based on a configurable technical profile.
- Delivers a polished HTML and plain-text email digest through Gmail SMTP.

## Stack

| Area | Technology |
| --- | --- |
| Runtime | Python 3.12+ |
| Package manager | [uv](https://docs.astral.sh/uv/) |
| Database | PostgreSQL + SQLAlchemy |
| AI | Google Gemini API (`google-genai`) |
| Content | RSS, YouTube Transcript API, Docling |
| Delivery | Gmail SMTP |
| Local database | Docker Compose |

## Quick start

### 1. Clone and install

```bash
git clone https://github.com/amphibian1629/ai-digest.git
cd ai-digest
uv sync
```

### 2. Configure environment variables

Copy the example file and fill in your credentials:

```bash
cp app/example.env .env
```

```env
GEMINI_API_KEY=your_gemini_api_key

MY_EMAIL=your_email@gmail.com
APP_PASSWORD=your_gmail_app_password

POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=ai_news_aggregator
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
```

`APP_PASSWORD` is a Gmail App Password, not your normal Gmail password. The `.env` file is ignored by Git—keep all credentials there.

### 3. Start PostgreSQL

With Docker Desktop running:

```bash
docker compose --env-file .env -f docker/docker-compose.yml up -d
```

Or set the `POSTGRES_*` values to an existing PostgreSQL instance.

### 4. Create tables

```bash
uv run python app/database/create_tables.py
```

### 5. Make the digest yours

- Update `YOUTUBE_CHANNELS` in `app/config.py` with the channels you want to monitor.
- Update `USER_PROFILE` in `app/profiles/user_profile.py` with your role, interests, expertise, and ranking preferences.

### 6. Run it

```bash
uv run python main.py
```

The default run looks back 24 hours and emails the top 10 stories. To customize both values:

```bash
uv run python main.py 48 5
```

This example processes content from the last 48 hours and sends the five highest-ranked items.

## Run individual stages

Use these commands when you want to inspect or rerun a specific part of the pipeline.

```bash
# Discover and store recent source metadata
uv run python -m app.runner

# Extract Markdown from saved Anthropic articles
uv run python app/services/process_anthropic.py

# Fetch missing YouTube transcripts
uv run python app/services/process_youtube.py

# Generate digests for unprocessed content
uv run python app/services/process_digest.py

# Preview personalized rankings without sending an email
uv run python app/services/process_curator.py

# Generate and send the email digest
uv run python app/services/process_email.py
```

## Project layout

```text
app/
├── agent/          # Digest creation, curation, and email-writing agents
├── database/       # SQLAlchemy models, connection, and repository layer
├── profiles/       # Personalized ranking profile
├── scrapers/       # YouTube, OpenAI, and Anthropic collectors
├── services/       # Processing and email delivery stages
├── config.py       # YouTube channels to monitor
└── daily_runner.py # End-to-end orchestration
docker/
└── docker-compose.yml
main.py             # Command-line entry point
```

## Configuration

| Variable | Required | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Creates summaries, ranks stories, and writes the email introduction. |
| `MY_EMAIL` | For email | Gmail address used as sender and recipient. |
| `APP_PASSWORD` | For email | Gmail App Password for SMTP authentication. |
| `POSTGRES_*` | Yes | PostgreSQL connection details. |
| `PROXY_USERNAME`, `PROXY_PASSWORD` | No | Optional Webshare credentials for YouTube transcript retrieval. |

## Sources

- Configured YouTube channels via public channel RSS feeds
- [OpenAI News](https://openai.com/news/rss.xml)
- Anthropic News, Research, and Engineering feeds

## Notes

- The project is intended to run on a schedule. Use Task Scheduler, cron, GitHub Actions, or your preferred automation platform to trigger it daily.
- Gmail requires two-step verification before you can create an App Password.
- To use a different LLM provider, replace or adapt the Gemini-backed agent implementations in `app/agent/`.

## License

No license has been specified yet. Add one before distributing or accepting outside contributions.
