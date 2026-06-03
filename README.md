# 📰 newsletter@pradeeshs.me

## 🚀 Project Overview

An end-to-end automated news aggregation and newsletter generation system. This project automatically curates the latest Artificial Intelligence news from trusted technology sources, analyzes and ranks the top stories using a Large Language Model, and delivers a beautifully formatted daily HTML digest directly from a custom domain (`newsletter@pradeeshs.me`).

By eliminating manual curation, this workflow ensures you never miss critical AI updates.

---

## 🛠 Tech Stack

![n8n](https://img.shields.io/badge/n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![API](https://img.shields.io/badge/NewsAPI-1A1A1A?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq_(Llama_3.3_70B)-f55036?style=for-the-badge)
![Resend](https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white)

*   **Automation Platform:** n8n
*   **Data Source:** NewsAPI (tracking OpenAI, Anthropic, DeepMind, etc.)
*   **LLM / AI Analysis:** Groq API (Llama 3.3 70B Versatile)
*   **Data Processing:** JavaScript
*   **Email Delivery:** Resend API (Custom Domain)

---

## ⚙️ Workflow Architecture

![Workflow Diagram](screenshots/workflow.png)

### How it works:
1.  **Schedule Trigger:** Automatically runs every morning.
2.  **News Collection:** Scrapes real-time AI news via NewsAPI from sources like TechCrunch, Reuters, and The Verge.
3.  **Data Preprocessing (JavaScript):** Parses metadata and constructs optimized prompts for the AI.
4.  **AI Analysis (Groq LLM):** Filters out minor updates, deduplicates stories, and ranks the **Top 5 most important** AI developments.
5.  **Data Structuring:** LangChain output parser ensures the API returns predictable, reliable JSON.
6.  **HTML Generation:** A custom JavaScript node dynamically builds a responsive HTML newsletter.
7.  **Email Delivery:** The Resend API securely dispatches the final email from `newsletter@pradeeshs.me`.

---

## 🌟 Key Features

*   **Zero-Touch Automation:** Runs entirely unattended on a daily schedule.
*   **Intelligent Noise Filtering:** The LLM actively ignores minor bug fixes, duplicate stories, and promotional content.
*   **Custom Domain Sending:** Powered by DNS-verified modern email infrastructure instead of a generic Gmail account.
*   **Structured Outputs:** Uses strict LLM output parsing to prevent malformed generated newsletters.

---

## 📬 Sample Output

![Email Output](screenshots/email-output.png)