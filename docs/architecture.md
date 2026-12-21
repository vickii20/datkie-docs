# Datkie Architecture (Simple Guide)

**Live Product:** [https://datkie.site](https://datkie.site)

Datkie is designed around one simple rule: **real math in Python, plain-English explanations from AI, and private storage per user.**

---

## 1. System Overview

```mermaid
flowchart LR
    U["User Browser (datkie.site)"] -->|"1. Sign in (Email or Google)"| AUTH["Authentication & Sessions"]
    U -->|"2. Upload CSV / XLSX / JSON"| API["Datkie Web Server"]
    API -->|"3. Guardrail check on Focus question"| PIPE["10-Agent Analysis Pipeline"]
    PIPE -->|"Real numbers & charts"| PY["Python & ML Engine"]
    PIPE -->|"Plain-English insights"| AI["AI Language Layer"]
    PIPE -->|"4. Live progress stream"| U
    API -->|"User accounts & run summaries"| DB["Cloud Database (Postgres)"]
    API -->|"Private reports & charts"| ST["Private Cloud Storage"]
```

---

## 2. The 10-Agent Pipeline

When you click **Run analysis**, 10 specialized agents run in sequence and stream live status updates back to Studio:

```mermaid
flowchart TD
    L["Lead: Super Agent (AI) — Understands business type & sets goals"]
    A1["1. Coordinator Agent (AI) — Picks primary metric & workflow order"]
    A2["2. Data Collection Agent (AI) — Labels columns & spots missing data"]
    A3["3. Data Cleaning Agent (Python) — Fixes dates, money & duplicates"]
    A4["4. Data Analysis Agent (Python) — Computes exact KPIs & segments"]
    A5["5. Pattern Detection Agent (Python + ML) — Finds anomalies, clusters & trends"]
    A6["6. Visualization Agent (Python) — Generates labeled PNG charts"]
    A7["7. Report Generation Agent (AI) — Writes clear findings & summary"]
    A8["8. Quality Check Agent (AI + Python) — Scores accuracy & verifies numbers"]
    A9["9. Recommendation Agent (AI) — Suggests practical next actions"]
    END["Final Brief: Super Agent Synthesis (AI) — Bottom line & confidence"]

    L --> A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8 --> A9 --> END

    classDef ai fill:#EDE9FE,stroke:#7C3AED,color:#3B0764
    classDef py fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef lead fill:#065F46,stroke:#10B981,color:#ECFDF5

    class L,END lead
    class A1,A2,A7,A8,A9 ai
    class A3,A4,A5,A6 py
```

### AI vs. Python/ML Split
- **4 Python & ML Engine Agents** (`Data Cleaning`, `Data Analysis`, `Pattern Detection`, `Visualization`) compute all statistics, run machine-learning models (`IsolationForest`, `KMeans`, `PCA`, `RandomForest`, linear trend regression), and render charts.
- **6 AI Language Agents** (`Super Agent`, `Coordinator`, `Data Collection`, `Report Generation`, `Quality Check`, `Recommendation`) frame the business problem, label columns, verify logical consistency, and write plain-English recommendations based strictly on the Python-computed numbers.

---

## 3. How Google Sign-In Works

1. You click **Continue with Google** on [datkie.site](https://datkie.site).
2. Datkie sends you to **Supabase Auth**, which sends you to **Google**.
3. You choose your Gmail account; **Google** verifies who you are and sends a temporary code back to **Supabase**.
4. **Supabase** confirms the code with Google and passes a one-time code to Datkie (`/auth/callback`).
5. **Datkie** retrieves your verified name & email, creates or updates your account, sets a secure HTTP-only session cookie, and opens `/studio`.

---

## 4. Safety, Guardrails & Data Privacy

- **AI Product Guardrails:** Before spending any AI tokens, Datkie checks that the user's **Focus** question and **Business type** are genuinely about business data analysis — blocking off-topic prompts and prompt-injection attempts.
- **Strict User Isolation:** Every run, chart, and downloadable file belongs strictly to the signed-in user who uploaded it.
- **One-Click Deletion:** Clicking **Delete from server** removes the raw upload, cleaned dataset, charts, and report files from both local temporary storage and private cloud storage.
