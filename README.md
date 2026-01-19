# 🤖 BUBU - AI Job Buddy

BUBU is an advanced **Multi-Agent Career Engine** designed to automate the job search and profile optimization process. By leveraging the **Model Context Protocol (MCP)** and **LLM Orchestration**, BUBU analyzes candidate resumes against specific job descriptions to provide a fit score, gap analysis, and verified live job opportunities.



## 🚀 Core Features
* **Multi-Agent Orchestration**: Specialized agents for data extraction, market research, and strategic analysis.
* **MCP Live Scraping**: Connects to a dedicated scraping server to pull real-time job data from LinkedIn and Naukri.
* **Deep Gap Analysis**: Identifies Hard Skill and Experience gaps with specific upskilling recommendations.
* **Automated Dashboarding**: Syncs every analysis to Google Sheets for long-term career tracking.
* **Personalized Outreach**: Generates tailored cover letters and emails candidate reports via Gmail.

## 🛠️ Technical Stack
- **Backend**: n8n (Self-Hosted), Node.js.
- **AI Models**: OpenAI GPT-4o / GPT-4.1-Nano.
- **Search Infrastructure**: MCP Client, SerpAPI, SearchApi.
- **Frontend**: React/Vite (deployed via Replit/Lovable).

## 🏗️ Workflow Architecture
1. **Webhook Trigger**: Receives Resume (PDF) and Job Description via Multipart Form Data.
2. **Data Extraction**: LLM extracts structured JSON from raw resume text.
3. **Market Research**: AI Agent utilizes MCP tools and SerpAPI to find 6 verified job links.
4. **Analysis Prep**: Custom JavaScript cleans and formats the AI output into a web-ready JSON object.
5. **Response**: Delivers a 100% success-mapped response to the frontend for real-time display.

## 🔧 Installation Notes
- Ensure your n8n instance has `N8N_BLOCK_ENV_VARS_FROM_EXPRESSIONS=false` for tool access.
- The MCP server must be hosted on a dedicated VPS (e.g., Hostinger) to handle long-running scraping tasks.
