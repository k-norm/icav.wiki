# ICAV — Product Info

## Persona

**Name:** Kimberly Black

**Occupation:** Manager of Parks and Recreation Services

**Background:** Kimberly specializes in managing her region's park and recreation services, which includes natural parks, recreational facilities, sports facilities, and other adjacent public infrastructure. Her primary goal is to ensure the welfare of her constituents by maintaining access to quality recreational facilities for youth and adults alike. She is highly data-literate and frequently uses visualization tools — primarily to present findings to her superiors, who are not.

**Primary Goal:** As Manager of Parks and Recreation Services, Kimberly needs to assess the state of public infrastructure across regions and determine where funding should be allocated, and why.

**Pain Points:**

- Finds it difficult to present complex data in a form her higher-ups can digest
- Wants to avoid manually parsing thousands of rows of spreadsheet data
- Needs a quick regional overview, including comparisons with other regions, to identify where her area leads or lags

---

## Product Description

ICAV is a data dashboard and visualization tool that provides users like Kimberly with easily digestible charts and maps for those who are less data-literate.

The application is built on MariaDB, Spring Boot, and TypeScript/React. It ingests public Statistics Canada data on publicly owned culture, recreation, and sport facilities, processes it, and outputs interactive visualizations. Planned visualizations include stacked bar charts detailing facility conditions by province, and bubble scatter plots size-encoded by accessibility score and poor condition rating.

---

## Project Pitch

### Problem

Every year, billions of dollars are allocated towards public infrastructure. In 2025 alone, this amount reached $30.4 billion. Despite this investment, funding is frequently mismanaged and misaligned with actual community needs — in large part because the underlying datasets are complicated, voluminous, and nearly impossible for non-specialists to read and interpret.

### Solution

ICAV acts as a bridge between complex data and accessible insight. Using data from Statistics Canada on publicly owned culture, recreation, and sport facilities, ICAV generates clear, interactive visualizations representing facility physical conditions and accessibility rankings across Canada.

This tool enables regional planners, public economists, operations analysts, and policy makers to present evidence in a digestible format — creating stronger alignment between community needs and funding decisions.