# Canva Automation Project (AI Agent Workflow System)

## 🚀 Overview

This project is part of a **GIAIC class assignment** where I implemented an AI-powered automation system using the **Canva MCP Server**.

The system transforms AI into a **content production agent** capable of generating, selecting, and exporting professional social media designs from structured inputs.

It demonstrates the shift from manual design workflows → **AI-driven agentic workflows**.

---

## 🧠 Core Concept

This project is based on the **Agent Factory philosophy**, where AI systems behave like digital employees (Digital FTEs).

Instead of using tools manually, we design **AI workflows that execute tasks autonomously**.

### Key Idea:
Human defines intent → AI executes → Human verifies (10–80–10 model)

---

## 📁 Project Structure

```text
C:\Users\laptop world\Desktop\canva\
├── .gemini/              # Local configuration and AI environment settings
├── outputs/              # Final generated outputs and documentation
│   ├── design_specs.md   # Design requirements + generated specs
│   └── linkedin_post.txt # AI-generated LinkedIn post output
├── prompts/              # Master prompt system for generation logic
│   └── master_prompt.md
├── skills/               # Modular AI agent skills
│   ├── design_skill.md
│   └── linkedin_skill.md
├── .gitignore            # Files excluded from version control
└── README.md             # Project documentation

⚙️ Workflow Architecture
1️⃣ Specification Layer

Design requirements are defined in:
outputs/design_specs.md

2️⃣ Generation Layer

AI generates multiple design candidates using:

mcp_canva_generate-design
3️⃣ Selection & Conversion Layer

Best design is selected and converted into a Canva project:

mcp_canva_create-design-from-candidate
4️⃣ Verification Layer

Export capabilities are checked using:

mcp_canva_get-export-formats
5️⃣ Export Layer

Final asset is exported:

mcp_canva_export-design
6️⃣ Documentation Layer

Final output links are stored in:
outputs/design_specs.md

💡 Key Learnings
🔹 AI is becoming an execution system

Not just generating content — but running full workflows.

🔹 Markdown is critical for AI systems

It acts as the instruction layer for AI agents.

🔹 MCP enables tool interoperability

Different tools like AI + Canva can work as a unified system.

🔹 Structured workflows > random prompting

Clear instructions produce consistent and scalable outputs.

📌 Generated Design Details
Campaign: LinkedIn Promotion
Design Title: AI-powered Canva Automation System
Edit URL: https://www.canva.com/d/8sq6M4gcRoumIEs
Exported PNG: Generated via MCP automation pipeline
🚀 Impact

This system replaces manual design workflows with an AI agent pipeline that can:

Generate content ideas
Create structured LinkedIn posts
Produce multiple design variations
Export final assets automatically
🧠 Final Insight

We are moving from:

Software Tools → AI Agent Systems

Where humans no longer just use tools — they design systems that tools execute automatically.

🏷️ Tags

#AI #AgentFactory #CanvaMCP #Automation #GIAIC #AIEngineering #PromptEngineering #FutureOfWork #DigitalFTE