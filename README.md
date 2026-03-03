# Internal Ops Knowledge Copilot

AI-powered Internal Operations Knowledge Copilot built using n8n and Google Gemini to deliver instant, policy-aligned answers from SOPs, escalation rules, tariffs, and internal playbooks.

---

## 🚀 Overview

Internal Ops Knowledge Copilot is designed to reduce dependency on individual team members by providing fast, consistent, and structured responses to operational queries.

The system captures incoming questions, validates user permissions, classifies intent, retrieves relevant knowledge, and generates grounded responses using LLM technology. High-confidence answers are delivered instantly, while low-confidence or high-risk queries are automatically escalated.

---

## 🎯 Problem Statement

Operations teams often rely heavily on specific individuals for:
- SOP clarifications
- Escalation rules
- Tariff lookups
- Internal playbook guidance

This creates bottlenecks, delays, and knowledge silos.

---

## 💡 Solution

This workflow automates operational knowledge retrieval using:

- n8n for workflow automation  
- Google Gemini for LLM-based intent classification and response generation  
- Vector embeddings for semantic understanding  
- Role-Based Access Control (RBAC)  
- Confidence-based escalation logic  
- Google Sheets logging for audit tracking  

---

## 🏗️ Architecture Flow

1. Webhook Trigger – Capture user query  
2. Authentication & RBAC Check – Validate department and access level  
3. Query Classification – Detect intent (SOP, escalation, tariff, playbook)  
4. Query Pre-processing – Clean and normalize input  
5. Embedding Generation – Convert query to vector  
6. LLM Answer Generation – Generate structured response  
7. Confidence Check – Evaluate reliability  
8. Escalation Logic – Trigger email/Jira/Slack if needed  
9. Logging & Analytics – Store query, response, confidence  
10. Response Delivery – Return formatted response  

---

## ✨ Key Features

- Role-Based Access Control (RBAC)
- AI Intent Classification
- Semantic Vector Search
- Grounded LLM Responses
- Confidence-based Escalation
- Audit Logging & Analytics
- Optional Automation (Jira / Slack / Email)

---

## 🛠️ Tech Stack

- n8n (Workflow Automation)
- Google Gemini (LLM & Embeddings)
- Google Sheets (Logging)
- Webhooks
- Jira / Slack (Optional escalation)

---

## 📂 Project Structure
