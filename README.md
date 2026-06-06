# ResearchMind: Multi-Agent AI Research System

ResearchMind is an AI-powered research assistant that automates the process of gathering information, extracting insights, generating structured reports, and evaluating the quality of the generated content. The system leverages a multi-agent architecture where specialized agents collaborate to perform distinct stages of the research workflow.

**Live Demo:** https://researchmind-ai-agent.streamlit.app/

## Features

* Automated web research using real-time search capabilities.
* Content extraction from relevant online resources.
* Structured report generation with clear sections and supporting information.
* Automated critique and quality assessment of generated reports.
* Interactive Streamlit interface for an intuitive user experience.
* Modular architecture that separates responsibilities across multiple agents.

## System Workflow

The research pipeline consists of four stages:

1. **Search Agent**

   * Retrieves recent and relevant information related to the user's query.
   * Uses Tavily Search to collect reliable sources.

2. **Reader Agent**

   * Identifies useful resources from the search results.
   * Extracts and cleans textual content from selected webpages.

3. **Writer Chain**

   * Synthesizes the gathered information into a well-structured research report.
   * Organizes findings into coherent sections.

4. **Critic Chain**

   * Reviews the generated report.
   * Provides feedback, highlights strengths, identifies areas for improvement, and assigns an overall score.

## Technology Stack

* **Python**
* **Streamlit**
* **LangChain**
* **Mistral AI**
* **Tavily Search API**
* **BeautifulSoup**
* **Requests**

## Project Structure

```text
ResearchMind-A_Multi_Agent_AI_System/
│
├── app.py              # Streamlit application entry point
├── agents.py           # Agent and chain definitions
├── pipeline.py         # Research workflow orchestration
├── tools.py            # Search and scraping utilities
├── requirements.txt    # Project dependencies
├── .gitignore
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/manishmahara23/ResearchMind-A_Multi_Agent_AI_System.git
cd ResearchMind-A_Multi_Agent_AI_System
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

**Windows**

```bash
venv\Scripts\activate
```

**macOS/Linux**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root and add the following variables:

```env
TAVILY_API_KEY=your_tavily_api_key
MISTRAL_API_KEY=your_mistral_api_key
```

## Running the Application

Start the Streamlit application using:

```bash
streamlit run app.py
```

The application will be available locally at:

```text
http://localhost:8501
```

## Use Cases

* Preliminary literature exploration.
* Technology trend analysis.
* Market and industry research.
* Educational research assistance.
* Rapid synthesis of information from multiple sources.

## Future Improvements

* Source citation management.
* Support for additional language models.
* Export options such as PDF and DOCX.
* Multi-document knowledge integration.
* Enhanced evaluation metrics for generated reports.

## License

This project is intended for educational and portfolio purposes. Feel free to explore, modify, and extend the system for learning and experimentation.
