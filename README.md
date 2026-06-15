# 🚀 Canva Automation Project (Agentic Workflow System)

This project demonstrates an **AI-driven automation system** built using the **Canva MCP Server**. It shifts content production from manual design processes to **automated agentic workflows**.

---

## 🎨 Generated Design Preview

![LinkedIn Square Post](design..png)

*Automated via AI agent workflow.*

---

## 📖 Overview

As part of a **GIAIC class assignment**, this project showcases how an AI agent can act as a **full-scale design studio**. The agent manages the end-to-end process: generating, selecting, and exporting professional social media assets from structured inputs.

### 🧠 Core Philosophy
We are moving from **software tools** to **AI Agent Systems**, where humans design systems that AI tools execute autonomously—the **10–80–10 agentic model**.

---

## 🏗️ Project Structure

```text
├── .gemini/              # Local AI environment and settings
├── outputs/              # Final generated assets
│   ├── design_specs.md   # Design requirements and metadata
│   └── design..png       # Final generated LinkedIn post image
├── prompts/              # Master prompt logic
│   └── master_prompt.md
├── skills/               # Modular agent skill definitions
│   ├── design_skill.md
│   └── linkedin_skill.md
├── .gitignore            # Version control exclusions
└── README.md             # Project documentation
```

---

## ⚡ Workflow Architecture

| Step | Action | Tool |
| :--- | :--- | :--- |
| **1. Specification** | Define requirements in `design_specs.md` | Manual |
| **2. Generation** | Create multiple design candidates | `mcp_canva_generate-design` |
| **3. Conversion** | Select candidate & create editable project | `mcp_canva_create-design-from-candidate` |
| **4. Verification** | Validate export formats | `mcp_canva_get-export-formats` |
| **5. Export** | Final asset export | `mcp_canva_export-design` |
| **6. Documentation** | Log links in `design_specs.md` | Manual |

---

## 🔗 Design Resources

| Asset | Link |
| :--- | :--- |
| **Edit/View Design** | [Canva Design Editor](https://www.canva.com/d/8sq6M4gcRoumIEs) |

---

## 💡 Key Learnings

*   **Execution Systems:** AI is no longer just for text—it's for running full-scale, automated execution pipelines.
*   **Structured Prompting:** Clear, modular prompting ensures consistent results, far superior to random, open-ended requests.
*   **Tool Interoperability:** Integrating AI with platforms like Canva enables unified, multi-platform workflows.

---

## 🏷️ Tags
#AI #AgentFactory #CanvaMCP #Automation #GIAIC #AIEngineering #PromptEngineering #FutureOfWork #DigitalFTE
