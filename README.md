# Cold-Chain Logistics AI-Assistant

An AI copilot that helps control tower operators and dispatchers monitor refrigerated shipments, check cold-chain compliance, and get answers in plain language instead of manually digging through databases, dashboards, and SOP documents.

## The Problem
When a temperature drift happens, a dispatcher has to query databases, check dashboards, search frequently updated SOPs, and then decide on an escalation. This manual process is slow, and in cold-chain logistics, delays mean spoiled cargo.

## The Solution
A conversational agent that combines three sources in one answer:
- **Fleet telemetry** (shipment location, cargo type, current temperature) from MS SQL Server
- **Compliance SOPs** (temperature limits, Tier 1 / Tier 2 escalation rules) from a Pinecone vector index
- **Weather data** from an external REST API

Example: *"Is Shipment A42 on track?"* → the agent fetches telemetry, checks the SOP temperature range, and replies with a cited answer.

## Architecture
User → Streamlit Frontend → LangGraph Orchestrator → Tools → (SQL Server | Pinecone | Weather API)

- **Presentation Tier:** Stateless Streamlit app
- **Orchestration Engine:** LangGraph ReAct agent for intent detection, multi-step tool selection, and answer synthesis
- **Data Tier:** Database views and read-only role wrappers that isolate the LLM from raw data

## Key Features
- Natural language queries over telemetry, SOPs, and weather
- Cited answers with visible tool inputs and raw outputs
- Graceful degradation: reports missing/stale data instead of hallucinating
- Self-correction: retries with a simplified SQL query on errors

## Security & Governance
- Agent reads only from the read-only view `FDE_VIEWS.VW_ACTIVE_FLEET`; direct access to the raw table is denied
- Least-privilege SQL login (`USR_FDE_RO`) with no write or schema permissions, except `INSERT` on the audit table
- Every agent step is logged to the append-only `FDE_VIEWS.AgentAuditLog` table
- Only port 8501 is public; SQL Server (port 1433) accepts traffic only from the app node

## Tech Stack
Python · LangGraph · Streamlit · MS SQL Server (Docker) · Pinecone · AWS EC2

## Project Structure
```
├── data/
│   ├── policy/       # Compliance SOP (Markdown)
│   ├── raw/          # Fleet dataset (CSV)
│   └── Source/       # Dataset source link
├── docs/             # TDD and presentation
├── scripts/          # Data ingestion and DB security setup
├── src/              # Agent tools, orchestrator, Streamlit UI
├── .streamlit/       # Streamlit config
└── requirements.txt
```

## Getting Started

### Prerequisites
- Python 3.10+
- Docker
- A Pinecone account (API key)
- An LLM API key
- VS Code with the **SQL Server (mssql)** extension (to run SQL scripts)

### 1. Clone and install
```bash
git clone https://github.com/DesaleShweta/<repo-name>.git
cd <repo-name>
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/Mac
pip install -r requirements.txt
```

### 2. Configure environment variables
Copy `.env.example` to `.env` and fill in your own keys and database credentials.

### 3. Start SQL Server and load data
```bash
docker run -v mssql_data:/var/opt/mssql \
  -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=<YourStrongPassword>" \
  -p 1433:1433 \
  --name legacy-mssql \
  -d mcr.microsoft.com/mssql/server:2022-latest

python scripts/ingest_legacy_data.py
```
Verify: `SELECT COUNT(*) AS total_rows FROM dbo.TBL_SC_FLEET_HIST_RAW;`

### 4. Ingest SOPs into Pinecone
```bash
python scripts/ingest_sop_pinecone.py
```

### 5. Set up security (view + read-only role)
Run `scripts/setup_security_and_view.sql` as the `sa` user. Then connect as `USR_FDE_RO` and verify:
```sql
-- Should work
SELECT TOP 5 * FROM FDE_VIEWS.VW_ACTIVE_FLEET;
-- Should fail (access denied)
SELECT TOP 5 * FROM dbo.TBL_SC_FLEET_HIST_RAW;
```

### 6. Create the audit log table
Run as `sa`:
```sql
CREATE TABLE FDE_VIEWS.AgentAuditLog (
    LogID INT IDENTITY(1,1) PRIMARY KEY,
    Timestamp DATETIME DEFAULT GETDATE(),
    SessionID VARCHAR(50),
    NodeExecuted VARCHAR(50),
    ToolName VARCHAR(100),
    Content NVARCHAR(MAX)
);
GRANT INSERT ON FDE_VIEWS.AgentAuditLog TO USR_FDE_RO;
```

### 7. Run the app
```bash
streamlit run src/ui.py
```
Open http://localhost:8501

## Example Questions
- *Find any active shipments near Los Angeles (Latitude ~33.8, Longitude ~-118.1). Check the local weather there, and tell me if the current cargo temperature violates the SOP for fresh perishables.* (multi-tool reasoning)
- *I'm a new dispatcher on the night shift. Can you quickly explain the difference between a Tier 1 and Tier 2 escalation?* (SOP-only answer)

## Deployment (AWS EC2)
- **Data Node:** Ubuntu EC2 (private subnet) running SQL Server in Docker
- **App Node:** Ubuntu EC2 (public subnet) running Streamlit as a `systemd` service on port 8501
- App node needs the Microsoft ODBC Driver 18 (`msodbcsql18`) and `unixodbc-dev`

## Dataset
Source: [add dataset link here]

## Acknowledgements
Built while following [YouTube tutorial name](add-link-here).