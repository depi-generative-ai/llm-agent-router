# 🤖 Simple Agent Workflow Controller

A lightweight, pure Python implementation of an AI agent routing and execution system. This project demonstrates how to build a dynamic, state-based LLM agent that processes natural language requests, categorizes them, and executes iterative analytical workflows on CSV datasets.

Powered by the local **Phi-3.5-mini-instruct** model using 4-bit quantization, making it capable of running on consumer hardware (e.g., Google Colab free tier).

## ✨ Features
- **Natural Language Router:** A "Boss" Agent translates casual human queries (e.g., *"Check our company spending"*) into strict internal workflow paths.
- **State-Machine Execution Controller:** A dynamic prompt controller that ensures the LLM strictly follows a sequential, predefined checklist without infinite loops or skipping steps.
- **JSON-Enforced Output:** Utilizes robust prompt engineering and Regex matching to parse structured JSON outputs reliably from small LLMs.
- **Dynamic Context Generation:** Generates real-world data insights on the fly by granting the Agent access to actual Python tools (like loading DataFrames and computing averages).

## 📂 Project Structure
* `clean_agent_workflows.ipynb`: The main Jupyter Notebook containing the full implementation (`setup`, `brain`, `router`, and `worker` agents).
* `explain_like_im_5.md`: A beginner-friendly breakdown explaining the code architecture line-by-line as if explaining it to a 5-year-old. Perfect for studying Agent Architecture!
* `data/`: (Recommended) A directory to hold your sample dataset CSVs like `employees.csv` and `sales_dataset.csv`.

## 🚀 Getting Started

### Prerequisites
You need a CUDA-capable GPU to run the LLM smoothly. This runs perfectly on the free tier of Google Colab (T4 GPU).

Install the required packages:
```bash
pip install -r requirements.txt
```

### Running the Project
1. Clone the repository.
2. Open `clean_agent_workflows.ipynb` in Google Colab or your local Jupyter environment.
3. Update the `model_path` variable to point to your local download of `Phi-3.5-mini-instruct`.
4. Run the cells sequentially. 
5. Test the router agent using the `fullsystem(user_query)` function at the bottom of the notebook!

## 🧠 Example Usage
```python
fullsystem('I need to analyze our sales and send an email to the manager')
```
**Output trace:**
```text
🔄 Processing request: "I need to analyze our sales and send an email to the manager"
📍 Mapped to Workflow: sales_analysis_email
Starting Sales Analysis with Email Notifications...

=========== STEP 1 ===========
🤖 Agent Action JSON: {"next_action": "load_data"}
[... Loads Data ...]

=========== STEP 2 ===========
🤖 Agent Action JSON: {"next_action": "analysis"}
[... Calculates DataFrame describe() statistics ...]

=========== STEP 3 ===========
🤖 Agent Action JSON: {"next_action": "generate_insight"}
{'num_records': 50, 'total_revenue': 34514.0}

=========== STEP 4 ===========
🤖 Agent Action JSON: {"next_action": "send_email"}
📧 Sending email to manager with sales insights...

=========== STEP 5 ===========
🤖 Agent Action JSON: {"next_action": "Finish"}
✅ Workflow is finished.
```
