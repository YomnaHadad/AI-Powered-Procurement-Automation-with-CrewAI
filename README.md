# AI-Powered Procurement Automation with CrewAI

This notebook demonstrates an advanced AI agent-based system built with **CrewAI** to automate the process of product procurement. The system orchestrates a crew of specialized AI agents to perform tasks ranging from generating search queries to compiling a comprehensive procurement report.

## Project Overview

The goal of this project is to streamline the procurement process for a hypothetical company, GazSaf, by automating product research, data collection, and report generation. The system focuses on finding the best value for a given product across various e-commerce platforms.

## Key Components:

### 1. Search Query Recommender Agent (Agent 1)

*   **Role:** Generates diverse and specific search queries for a given product.
*   **Goal:** To provide a list of suggested search queries to be passed to a search engine, ensuring wide coverage of available products.
*   **Task:** `search_queries_recommendation_task` - Takes `product_name`, `website_list`, `country_name`, and `no_keywords` as input to generate a JSON output of recommended queries.

### 2. Search Engine Agent (Agent 2)

*   **Role:** Executes search queries and collects web results.
*   **Goal:** To search for products based on the suggested queries and filter results.
*   **Tools:** Utilizes `tavily-python` for robust web searching.
*   **Task:** `search_engine_task` - Processes a list of queries, ignores suspicious links, and filters results based on a confidence score (`score_th`), outputting a JSON object of search results.

### 3. Web Scraping Agent (Agent 3)

*   **Role:** Extracts detailed product information from web pages.
*   **Goal:** To parse e-commerce product pages and extract structured data.
*   **Tools:** Employs `scrapegraph-py` for efficient web scraping.
*   **Task:** `scraping_task` - Takes product page URLs and a list of required fields to extract information, outputting a JSON object containing detailed product specifications, prices, and agent recommendations.

### 4. Procurement Report Author Agent (Agent 4)

*   **Role:** Generates a professional procurement report.
*   **Goal:** To compile all collected data into a well-structured and visually appealing HTML report.
*   **Task:** `procurement_report_author_task` - Receives structured product details and generates an HTML report formatted with Bootstrap CSS, including an executive summary, methodology, findings, analysis, recommendations, and conclusion.

## Technologies Used:

*   **`crewai`**
*   **`litellm`**
*   **`agentops`**
*   **`tavily-python`**
*   **`scrapegraph-py`**
*   **`Pydantic`**

## Setup and Execution:

1.  **API Keys:** Ensure `HUGGINGFACEHUB_API_TOKEN`, `AGENTOPS_API_KEY`, `TAVILY_API_KEY`, and `SCRAPE_API_KEY` .
2.  **Running the Crew:** The `GazSaf_crew` is initialized with all agents and tasks, set to process sequentially. It can be executed by calling `kickoff_async` (or `kickoff`) with the necessary input parameters.

## Output:

The notebook generates intermediate JSON files in the `./ai-agent-output` directory for each step (e.g., `step_1_SugggestedSearchQueries.json`, `step_2_Search_results.json`, `step_3_searchResults.json`) and a final `step_4_Final_HTML.html` procurement report.

This system provides a robust and scalable solution for automating complex procurement tasks, leveraging the power of AI agents and specialized tools.
```
