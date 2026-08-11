# VaultSeek

Role-aware conversational search over private company documents. Vector retrieval plus RBAC so each role only sees permitted knowledge.

**Stack:** FastAPI · Streamlit · RAG · RBAC policies

## Quick start

```bash
cd workspace-data
pip install -r requirements.txt
uvicorn main:app --reload
# in another terminal
streamlit run ui.py   # if present
```
