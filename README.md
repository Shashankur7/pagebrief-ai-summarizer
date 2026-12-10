# PageBrief — AI Webpage Summarizer

A small full-stack Java/Spring Boot application. Paste a public article URL, let the server extract its readable HTML text with Jsoup, and receive a short Gemini summary. The UI and API are served from the same Spring Boot app.

## Requirements

- Java 17 or newer
- Maven 3.6+ (or use the Maven wrapper if you add one)
- A free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

## Run locally

1. Clone this repository and open the repository folder in a terminal (the folder containing `pom.xml`).
2. Create a `.env` file in the project root (the same directory as `pom.xml`) and add:

   ```env
   GEMINI_API_KEY=your_real_gemini_api_key
   ```

   `.env` is ignored by Git. Spring Boot does not load `.env` files automatically, so export the variable in your shell before starting the app:

   **PowerShell**
   ```powershell
   $env:GEMINI_API_KEY="your_real_gemini_api_key"
   mvn spring-boot:run
   ```

   **macOS/Linux**
   ```bash
   export GEMINI_API_KEY="your_real_gemini_api_key"
   mvn spring-boot:run
   ```

   Or use a dotenv runner/IDE run configuration to load the root `.env` file. Set `GEMINI_API_KEY` in that run configuration.
3. Visit [http://localhost:8080]([http://localhost:8080](https://pagebrief-d8zv.onrender.com/)).

The server and frontend run together; no separate Node frontend server is required. The JSON endpoint is `POST /api/summarize` with `{"url":"https://example.com/article"}`.

## Deploy on Render

1. Push the repository to GitHub.
2. In Render, create a **New + → Blueprint** and select the repository. Render reads `render.yaml` and builds the included Dockerfile.
3. In the service environment settings, set `GEMINI_API_KEY` to your Google AI Studio key. Do not put the key in source control or in frontend JavaScript.
4. Deploy. Render will provide the public HTTPS URL.

The included Render service uses the free plan where available; free instances may sleep while idle. Provider plans and availability can change.

## Notes

- This basic scraper reads server-delivered HTML; pages that require JavaScript rendering, block requests, or require login may not work.
- Scraping is limited to public HTTP/HTTPS pages, does not follow redirects, and caps text sent to Gemini. Never paste private URLs or secrets.
- Gemini API usage is subject to Google's current free-tier quotas and terms.

