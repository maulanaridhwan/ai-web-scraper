# 🤖 AI Web Scraper

AI Web Scraper is a Streamlit-based web application designed to scrape
website content and extract specific information using Artificial
Intelligence (AI) powered by Ollama.

## 📌 Project Description

This project allows users to:

-   Input a website URL\
-   Scrape HTML content using Selenium WebDriver\
-   Extract and clean the `<body>` content from HTML\
-   Parse and extract specific information using the **Llama 3.1** AI
    model via **Ollama**

The application is ideal for automated data extraction from websites,
enhanced by AI-driven content understanding.

## ✨ Features

-   **Simple Web Interface 🖥️**\
    Built with Streamlit for an intuitive and user-friendly UI

-   **Automated Web Scraping 🌐**\
    Uses Selenium with ChromeDriver to access and scrape web pages

-   **Content Cleaning 🧹**\
    Removes `<script>` and `<style>` elements using BeautifulSoup

-   **AI-Powered Parsing 🧠**\
    Utilizes Ollama with the Llama 3.1 model to extract specific
    information from content

-   **Content Chunking 📄**\
    Splits DOM content into chunks for efficient AI processing

## 🧰 Prerequisites

Before running this project, ensure you have:

-   Python 3.7 or later\
-   ChromeDriver (matching your installed Google Chrome version)\
-   Ollama installed and running (with the `llama3.1` model available)

## ⚙️ Installation

### Clone the repository

``` bash
git clone https://github.com/username/ai-web-scraper.git
cd ai-web-scraper
```

### Create a virtual environment (optional but recommended)

``` bash
python -m venv venv
venv\Scripts\activate      # Windows
# or
source venv/bin/activate   # macOS/Linux
```

### Install dependencies

``` bash
pip install -r requirements.txt
```

### Download ChromeDriver

1.  Visit **ChromeDriver Downloads**
2.  Download the version matching your Google Chrome installation
3.  Place `chromedriver.exe` in the project root directory

### Install and run Ollama

1.  Visit the **Ollama website** and follow the installation
    instructions
2.  Pull the required model:

``` bash
ollama pull llama3.1
```

## 🚀 Usage

Run the Streamlit application:

``` bash
streamlit run main.py
```

Open your browser and navigate to the displayed URL\
(usually `http://localhost:8501`)

1.  Enter the website URL you want to scrape\
2.  Click the **Scrape** button\
3.  The app will display the cleaned DOM content\
4.  Enter a parsing description in the provided textarea\
5.  Click **Parse DOM Content**\
6.  The AI-parsed results will be displayed on the screen

## 📂 Project Structure

``` text
ai-web-scraper/
│
├── main.py            # Streamlit application entry point
├── scrape.py          # Web scraping, content extraction, and cleaning logic
├── parse.py           # AI-powered content parsing using Ollama
├── requirements.txt   # Python dependencies
├── chromedriver.exe   # ChromeDriver executable
└── README.md          # Project documentation
```

## 📦 Dependencies

-   **streamlit** -- Web framework for Python\
-   **selenium** -- Browser automation for web scraping\
-   **beautifulsoup4** -- HTML parsing and cleaning\
-   **langchain** -- Framework for building AI-powered applications\
-   **langchain_ollama** -- LangChain integration with Ollama\
-   **lxml, html5lib** -- HTML parsers for BeautifulSoup\
-   **python-dotenv** -- Environment variable management

## ⚠️ Notes

-   Ensure ChromeDriver matches your installed Google Chrome version\
-   Ollama must be running in the background for AI parsing to work\
-   For dynamic websites, the scraper waits **10 seconds** to allow
    content to load

## 📄 License

This project is licensed under the **MIT License**.\
See the `LICENSE` file for more details 📜
