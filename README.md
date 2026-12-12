# Parallel Workflow Implementation Using LangGraph

**Developed by: Saisowmya Neela**

## 📌 Project Overview
This project demonstrates how to implement parallel workflows using LangGraph. It evaluates an article simultaneously based on three parameters: language quality, depth of knowledge, and clarity of thoughts. The individual feedback and scores are combined to generate a final evaluation.

## 🎯 Problem Statement
Executing multiple independent tasks sequentially can be time-consuming. This project uses LangGraph to execute multiple evaluation tasks simultaneously and combine their results efficiently.

## ⚙️ Technologies Used
- Python
- LangChain
- LangGraph
- Groq LLM
- Pydantic

## 🏗️ Workflow Architecture
1. LLM Initialization
2. Article Input
3. Structured Output
4. State Definition
5. Parallel Evaluation
   - Language Evaluation
   - Knowledge Evaluation
   - Clarity Evaluation
6. Final Evaluation
7. Graph Compilation

## 🔄 Parallel Workflow
Three independent evaluation nodes execute simultaneously:
- **Language Evaluation:** Evaluates language quality.
- **Knowledge Evaluation:** Evaluates depth of knowledge.
- **Clarity Evaluation:** Evaluates clarity of thoughts.

Their results are passed to the final evaluation node.

## 📊 Score Calculation
Final Score = (Language Score + Knowledge Score + Clarity Score) / 3

## 📚 Libraries Used
- `langchain`
- `langchain-groq`
- `langgraph`
- `pydantic`
- `typing`

## 🚀 Conclusion
This project demonstrates how LangGraph enables parallel execution of independent tasks and combines their outputs into a final result. It provides practical understanding of workflow orchestration, structured outputs, state management, and LLM integration.

## 🔮 Future Scope
- Add more evaluation parameters.
- Support multiple document formats.
- Generate detailed evaluation reports.
- Develop a user-friendly interface.
