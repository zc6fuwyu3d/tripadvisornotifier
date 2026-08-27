# Tripadvisor notifier Tool

## 🚀 Overview

A notifier built around tripadvisor data, powered by the ProxyScrape API for reliable proxy rotation and resilient network calls.


## 🔑 Keywords

- tripadvisor notifier
- tripadvisor analytics
- tripadvisor tool
- proxyscrape api
- web data

## 🔧 Configuration

1. Get your ProxyScrape API access from [ProxyScrape](https://scraperapi.enricho.io)
2. Copy `.env.example` to `.env`
3. Add your `PROXYSCRAPE_API_KEY` to the `.env` file

## ✨ Features

- Built around tripadvisor tripadvisor data
- Automatic proxy rotation via the ProxyScrape API
- Export options to JSON/CSV
- Configurable rate limiting and retry logic
- Async/await with aiohttp

## 🛠️ Tech Stack

- Python 3.8+
- [ProxyScrape API](https://api.proxyscrape.com) — proxy list & account endpoints
- requests, beautifulsoup4
- python-dotenv

## 📦 Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd tripadvisornotifier

# Install dependencies
pip install -r requirements.txt
```

## 📄 License

MIT License - see the [LICENSE](LICENSE) file for details

## 🔗 Resources

- [ProxyScrape API Docs](https://docs.proxyscrape.com)
- [ProxyScrape](https://scraperapi.enricho.io)
- [tripadvisor Website](https://tripadvisor.com)

## ⭐ Support

If this project helps you, please consider giving it a star!

---
Built with ❤️ using [ProxyScrape](https://scraperapi.enricho.io)