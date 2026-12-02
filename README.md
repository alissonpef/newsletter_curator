<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: MIT][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Newsletter Curator (Hermes)</h1>

  <p>
    <strong>Clean-architecture newsletter curation pipeline that ingests IMAP emails, synthesizes digests via Ollama, indexes chunks in ChromaDB, and exports PDF, audio, and Kindle editions.</strong>
  </p>

  <p>
    <a href="#about-the-project">About</a>
    &middot;
    <a href="#built-with">Tech Stack</a>
    &middot;
    <a href="#getting-started">Getting Started</a>
    &middot;
    <a href="#usage">Usage</a>
    &middot;
    <a href="#project-structure">Project Structure</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#environment-variables">Environment Variables</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

Newsletter Curator (Hermes) is structured around Clean Architecture (`core`, `use_cases`, and `infra/adapters`). It fetches allowed newsletter emails over IMAP, strips tracking and boilerplate HTML with BeautifulSoup, enriches market tickers using `yfinance`, and generates structured daily digests through a local Ollama LLM.

Processed articles are embedded and stored in ChromaDB for semantic search, compiled into PDFs via `fpdf2`, narrated to MP3 via `edge-tts`, and optionally delivered to a Kindle address over SMTP. A FastAPI + Jinja2 web interface exposes the daily editorial dashboard and vector search.

![Newsletter Curator Dashboard](assets/newsletter-curator.png)

### Built With

- [![Python][python-shield]][python-url]
- [![FastAPI][fastapi-shield]][fastapi-url]
- [![Ollama][ollama-shield]][ollama-url]
- [![ChromaDB][chroma-shield]][chroma-url]
- [![pytest][pytest-shield]][pytest-url]
- [![Ruff][ruff-shield]][ruff-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

- Python 3.11+ and `uv`
- Local [Ollama](https://ollama.com/) instance with chat and embedding models pulled (e.g., `qwen3:4b` and `nomic-embed-text`)

### Installation

```bash
git clone https://github.com/alissonpef/newsletter_curator.git
cd newsletter_curator

# Copy environment template
cp .env.example .env

# Install dependencies including dev extras
uv sync --all-extras --dev
```

### Environment Variables

| Variable | Description | Required |
| :--- | :--- | :--- |
| `IMAP_HOST` / `IMAP_PORT` / `IMAP_USE_SSL` | IMAP server connection settings | Yes |
| `IMAP_USERNAME` / `IMAP_PASSWORD` | IMAP credentials for reading newsletters | Yes |
| `IMAP_MAILBOX` / `IMAP_SEARCH_STRATEGY` | Mailbox name and search mode (`UID`) | No |
| `NEWSLETTER_ALLOWED_SENDERS` | Comma-separated list of allowed sender addresses | Yes |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USE_SSL` | SMTP server settings for Kindle delivery | No |
| `SMTP_USERNAME` / `SMTP_PASSWORD` / `KINDLE_ADDRESS` | SMTP credentials and target Kindle email | No |
| `OLLAMA_BASE_URL` / `OLLAMA_CHAT_MODEL` / `OLLAMA_TIMEOUT_SECONDS` | Ollama endpoint, model name, and timeout | Yes |
| `CHROMA_PERSIST_DIR` / `CHROMA_EMBEDDING_MODEL` | ChromaDB storage directory and embedding model | Yes |
| `WEB_HOST` / `WEB_PORT` / `WEB_DEFAULT_DAYS_BACK` | FastAPI server bind address, port, and lookback window | No |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

```bash
# Run daily curation pipeline via CLI (optional date: YYYY-MM-DD or DD/MM/YY)
PYTHONPATH=src uv run python -m hermes.cli

# Start the FastAPI web dashboard
PYTHONPATH=src uv run python -m hermes.main

# Run unit tests
uv run pytest tests/

# Lint and format check
uv run ruff check .
uv run ruff format . --check
```

Convenience scripts `./hermes_run.sh` and `./hermes_web.sh` are also available on Linux to ensure Ollama is running before starting the CLI or web server.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Structure

```text
├── assets/                     # Dashboard preview image
├── src/hermes/
│   ├── core/                   # Domain entities, interfaces, and digest document builder
│   ├── infra/
│   │   ├── adapters/           # IMAP, Ollama, ChromaDB, FPDF, edge-tts, yfinance, Kindle
│   │   ├── web/                # FastAPI server and routes
│   │   └── container.py        # Dependency injection container
│   ├── templates/              # Jinja2 HTML templates (dashboard, search)
│   ├── use_cases/              # process_daily, search_knowledge, send_to_kindle
│   ├── web/static/             # CSS and JS assets
│   ├── cli.py                  # CLI pipeline entrypoint
│   └── main.py                 # Web server entrypoint
├── tests/                      # Unit tests for core and use cases
├── .env.example                # Environment variables template
├── hermes_run.sh               # Linux CLI runner with Ollama check
├── hermes_web.sh               # Linux web server runner with Ollama check
├── LICENSE                     # MIT License
├── pyproject.toml              # Project metadata, dependencies, pytest & Ruff config
└── README.md                   # Project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

Contributions are welcome. Follow the workflow below:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Run tests and linter checks to ensure everything passes
4. Commit your changes (`git commit -m 'feat: add xyz support'`)
5. Push to the branch (`git push origin feature/your-feature`)
6. Open a **Pull Request**

### Contributors

<a href="https://github.com/alissonpef/newsletter_curator/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=alissonpef/newsletter_curator" alt="Project Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the **MIT** License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contact

**Álisson Pereira Ferreira**

- Email: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repository: [https://github.com/alissonpef/newsletter_curator](https://github.com/alissonpef/newsletter_curator)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/newsletter_curator.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/newsletter_curator/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/newsletter_curator.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/newsletter_curator/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/newsletter_curator.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/newsletter_curator/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/newsletter_curator.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/newsletter_curator/issues
[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[python-shield]: https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[fastapi-shield]: https://img.shields.io/badge/FastAPI-0.116+-009688?style=for-the-badge&logo=fastapi&logoColor=white
[fastapi-url]: https://fastapi.tiangolo.com/
[ollama-shield]: https://img.shields.io/badge/Ollama-Local%20LLM-000000?style=for-the-badge
[ollama-url]: https://ollama.com/
[chroma-shield]: https://img.shields.io/badge/ChromaDB-Vector%20Store-FF6F00?style=for-the-badge
[chroma-url]: https://www.trychroma.com/
[pytest-shield]: https://img.shields.io/badge/pytest-8.x-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white
[pytest-url]: https://docs.pytest.org/
[ruff-shield]: https://img.shields.io/badge/Linter-Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black
[ruff-url]: https://docs.astral.sh/ruff/
