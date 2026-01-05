# **🔍 n8n-Signalling-Facult-Detection-Agent**

A real-time, event-driven AI watchdog system that monitors local logs for railway signalling infrastructure. It automatically detects faults, analyses induction loop coil breakpoints, and generates engineering reports.

![n8n Workflow](https://github.com/JackyZhiJie/n8n-Signalling-Facult-Detection-Agent/blob/b79f30e94a00f76cb769753750a155ee7597780f/Railway%20Signalling%20Fault%20Detection.jpg)

## **🎯 Project Overview**

To minimise downtime by automating the analysis of complex binary and text logs. This agent replaces manual log reviews with an "Always-On" intelligent observer that can identify anomalies in images, PDFs, and spreadsheet data instantly.

### **✨ Key Features**

* **📂 Multi-Format Support:** Intelligently handles ```.jpg```, ```.png```, ```.pdf```, ```.xls```, and ```.csv```.  
* **👁️ Computer Vision:** Uses **Gemma 3 (4b)** to analyse visual log data (screenshots/graphs).
* **📉 Statistical Analysis:** Uses **Llama 3.2 (1B)** to parse CSV logs, identifying specific fault entries and "abnormal" no-fault data.  
* **🚨 Instant Alerting:** Converts analysis into text files (.txt) and emails them to the engineering team immediately.

## **🛠️ Technical Workflow**
```
    A[📂 Local File Trigger\] --> B(📖 Read File)  
    B --> C{🔀 Switch Format}  
    C --> Images: D[👁️ Vision Agent - Gemma 3]  
    C --> PDF: E[📄 Document Agent - Llama 3.2]  
    C --> CSV/XLS: F[📊 Data Agent - Llama 3.2]  
    D & E & F --> G[📧 Gmail Alert]  
    D & E & F --> H[💾 Save Report]
```
### **Node Configuration**

| Node Type | Function | Configuration Details |
| :---- | :---- | :---- |
| **Local File Trigger** | Watcher | **Trigger On:** Folder changes (add/change/unlink) **Path:** ../demo-data/local-file-trigger |
| **Switch** | Logic | **Rules:** Routes based on file extension (jpg, png, pdf, xls, csv) |
| **Vision Agent** | Processor | **Model:** Gemma 3:4b **Prompt:** "What's in the image?" (Analyses visual voltage drops) |
| **Sheet AI Agent** | Processor | **Model:** Llama 3.2:1b **Prompt:** "List ALL fault entries... Find abnormal data... Provide action items." |
| **Gmail** | Output | Sends email with subject "New Log" and the AI-generated analysis as body |




### **AI Agent Directives**

#### **1\. Spreadsheet Agent (CSV/XLS)**

Designed to act as a **Signalling Fault Analyst**.

* **Task:** Analyse full CSV logs.  
* Output:
  1\. List all fault entries.  
  2\. Identify abnormalities in "No fault" entries.  
  3\. Provide actionable resolution items.

#### **2\. Vision Agent (Images)**

* **Task:** "What's in the image?"  
* **Model:** Gemma 3:4b (Multimodal).  
* **Use Case:** Reading visual graphs of induction loop voltage drops.

## **📊 Performance Metrics**

This workflow is optimised for local privacy and edge computing capabilities.

* **Host Machine:** Ryzen 5 4650U Pro (CPU Only)  
* **Average Runtime:** \~4 minutes 33 seconds (Full deep-dive analysis)  
* **Token Throughput:** \~3,016 tokens generated per report  
* **Privacy:** **100% Offline Capable** (Data stays local until email dispatch)

## **⚙️ Setup & Requirements**

### **Prerequisites**

1. **n8n:** Installed via Docker or npm with access to the local filesystem.  
2. **Ollama:** Running locally with the required models pulled.  
   ollama pull llama3.2:1b  
   ollama pull gemma3:4b

3. **Permissions:**  
   * Ensure n8n has read/write access to the watched folder path.  
   * Gmail OAuth2 Credentials.

### **Installation**

1. Open your n8n instance.  
2. Import the Railway Signalling Fault Detection.json file.  
3. Configure the **Local File Trigger** node to point to your actual log directory.  
4. Update the **Gmail** node credentials.  
5. Activate the workflow\!

**Note:** This project is part of the AI Research Initiative focusing on Local LLM Ecosystems.
