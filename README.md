# LandGuide — land-plot intelligence for Georgia

**Enter a 10-digit cadastral code, get the plot's zoning, its K1/K2/K3 building coefficients, and cited answers to legal questions from the real Batumi zoning regulation.**

🔗 **Live demo:** [landguide-frontend.vercel.app](https://landguide-frontend.vercel.app) · Frontend code: [landguide-frontend](https://github.com/keteone-dv/landguide-frontend)

---

## The problem

Before buying or building on a plot in Georgia, you need to know what you are allowed to build there. That information is spread across the public registry, municipal zoning maps and long legal PDFs in Georgian. LandGuide puts it behind one search and explains the rules in plain language, with a citation for every legal claim.

## How it works

The backend is a **LangGraph** graph of small "desks". Only two of them are LLM agents; everything that must be exact (plot lookup, coefficient math, input validation) is plain deterministic code, so the model never invents a number or a plot's legal status.

![Agent graph](proptech_agent/graph_diagram.png)

| Desk | Kind | What it does |
|---|---|---|
| `validate_and_lookup` | function | Checks the cadastral code format and finds the plot |
| `tier_dispatch` | function | Routes to the Regular or Pro path |
| `regular_formatter` | function | Builds the free plot summary |
| `pro_data_engine` | function | Calculates K1/K2/K3 and validates zoning inputs |
| `rag_answer_agent` | **agent** | Answers the legal question from the regulation corpus, with `[BAT-n]` citations |
| `grounding_check` | function | Rejects the answer if any cited article does not exist in the corpus |
| `compliance_critic` | **agent** | Reviews the answer; can send it back for a rewrite (max 3 bounces) |
| `not_covered_fallback` | rule | Honest fallback when the regulation is silent or review keeps failing |

Legal answers therefore pass **two gates**: a deterministic grounding check, then an LLM critic.

## Real data

- **Regulation corpus:** extracted from the official Batumi municipal zoning regulation PDF (32 articles, real page numbers, Georgian text) by `ingest_pdf.py` into `legal_corpus.json`.
- **Plot records:** a mock cadastral database for the MVP. Most Regular-plan fields overlap the public NAPR registry, so a real integration is the next step.

## Testing

Beyond the six end-to-end scenarios in `main.py`, `test_edge_cases.py` covers boundary inputs, forced critic rejections, Georgian-language questions, empty inputs and thread isolation. The edge-case round found and fixed real bugs, for example:

- only the **first** citation in a multi-topic answer was being checked (fixed: every citation is now captured and grounded);
- an off-by-one range check accepted a 100% building footprint;
- when the critic exhausted its retries, users were told the regulation was silent even though it wasn't.

Full write-up, including the known non-determinism of an LLM-as-judge critic: [TESTING.md](proptech_agent/TESTING.md).

## Tech stack

Python 3.13 · LangGraph · LangChain · OpenAI (`gpt-4o-mini`) · FastAPI · pdfplumber · Streamlit · Next.js (frontend) · Render + Vercel

## Run locally

```bash
cd proptech_agent
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # add your OPENAI_API_KEY

python main.py                  # run the six demo scenarios
uvicorn api:app --reload        # API at http://127.0.0.1:8000/docs
streamlit run streamlit_app.py  # local UI
```

More detail on the architecture and requirements mapping: [proptech_agent/README.md](proptech_agent/README.md).

## Next steps

- Replace the mock plot database with real registry data
- Add a labelled evaluation set for the legal chat (answer accuracy and citation correctness)
- Run the tests automatically on every push with GitHub Actions

---

Final project of EduCity's 3-month programming course. Idea, architecture, backend, agents, frontend and design by [Ketevan Davitadze](https://www.linkedin.com/in/ketevan-davitadze-8507a2330).
