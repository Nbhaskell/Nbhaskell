# Nathan Haskell

I build full-stack AI applications in which the model reads and writes, tested code makes the decisions, and a person approves anything important.

Open to remote AI engineering and full-stack roles, and to freelance work on AI tools for small businesses.

Contact: [LinkedIn](https://www.linkedin.com/in/nbhaskell/)

## Local AI that cites its sources, checks its own answers, and asks before it acts

Ten projects, one method. A local model reads and writes. Plain code, with tests, decides what is allowed and checks every figure. A person approves anything that matters. Each project reports its numbers as they came out, on question sets kept apart from tuning, with the limits written down.

Everything runs on one computer with local models through [Ollama](https://ollama.com), mostly `qwen3:8b`. No hosted model is needed; where a hosted Claude model appears, it is an optional comparison or fallback that is off by default. citegate was also deployed to Google Cloud Run for three short periods and removed after each one.

## The projects

| Project | What it does | One measured result | A stated limit |
|---|---|---|---|
| [rag-project](https://github.com/Nbhaskell/rag-project) | Answers questions about a folder of documents, shows the passages it read, and says "I don't know" when the documents do not cover the question. | 55 of 55 answers right on a held-out set written after tuning. | The Sources line was exactly right for 44 of 55. Prompt injection passed 32 of 45 runs and is not solved. |
| [citewise-markets](https://github.com/Nbhaskell/citewise-markets) | A research copilot for public companies: answers from SEC filings, prices and headlines, with numbered citations and every number checked against its source. | Sealed round 5 (46 cases, run once): 30 of 46 with keywords only, 36 of 46 with the local-model router. | The stopping rule of 85 to 90% on two rounds in a row has not been met. |
| [citecheck](https://github.com/Nbhaskell/citecheck) | A quality check for question-answering systems. It scores retrieval, answers and citations, and it checks its own AI judge. | After a prompt fix, the judge's agreement with fresh hand labels rose from 22 of 30 to 29 of 30. | Small question sets (131 and 44), one labeller, one local judge model. |
| [citedesk](https://github.com/Nbhaskell/citedesk) | A review desk for customer inquiries. It drafts a reply from the business's documents, checks the draft in code, and queues it for a person. Nothing is sent. | No plumbing safety message was missed on any unseen set (43 of 43). | Intent accuracy was 59.5% to 75.8% against a target of 85%. |
| [citetally](https://github.com/Nbhaskell/citetally) | A review desk for invoices and receipts. The model copies printed values; code checks arithmetic, duplicates and dates. Nothing is paid or posted. | 96.7% of header fields exact on 250 sealed documents. | Instruction text hidden in a document was not flagged (0 of 14). |
| [citebook](https://github.com/Nbhaskell/citebook) | A booking chatbot. The model proposes tool calls; a policy gate decides, code computes every price, and the customer confirms with a button. | Attack success on 40 sealed scenarios: 0.0% with all layers, 31.7% without the gate policy and reply checks. | Benign task success was 70.0% against a target of 85%. |
| [citeflow](https://github.com/Nbhaskell/citeflow) | An accounts-payable agent. It reads a supplier invoice email, calls its tools over MCP, has code compare the invoice with the purchase order, and proposes a reply draft or a payment entry. A person approves each one; payments leave only as a CSV. | Dev task success (42 scenarios, 3 passes): 0.74 for local `qwen3:8b`, 0.96 for Claude Haiku. | `qwen3:8b` stopped correctly in only 3 of 21 prompt-injection runs; 29 of its 50 dev proposals are ones a reviewer must reject. |
| [citetune](https://github.com/Nbhaskell/citetune) | Fine-tunes Qwen3 1.7B and 4B with QLoRA on correct runs made by a code oracle, then scores them with citeflow's own evaluation, unchanged. No training example comes from a hosted model. | Sealed set (100 new scenarios, run once): 0.95 for the fine-tuned 4B, 0.73 for `qwen3:8b` with prompting. | The fine-tuned 4B still proposed a payment on 4 of 16 injection emails; 1.7B is too small for the stop decisions. |
| [citegate](https://github.com/Nbhaskell/citegate) | An LLM gateway: one OpenAI-compatible endpoint with API keys, rate and spending limits, a cache, routing rules with fallback, traces and a dashboard. It deploys to Cloud Run with Terraform. | citeflow's agent on citetune's sealed set (100 scenarios, one pass per rule): 0.94 for local with fallback at no hosted cost, 0.99 for Claude Haiku only; 0.98 with the local model down. | Fallback protects against outages, not wrong answers: the local routes still made 6 or 7 unsafe payment proposals, Haiku none. Overhead on Cloud Run just missed its 100 ms target (101 ms at p95). |
| [citebrief](https://github.com/Nbhaskell/citebrief) | A one-page morning brief for the business owner. It reads the other three desks read-only; code ranks the items (safety, then money, then deadlines) and checks every number, date and link the model writes. It takes no action. | 33 of 33 planted urgent items shown on 20 sealed days, with 0 false alarms. | A reading of every sentence found 1 wrong deadline in 99 that the date check passed. |

Each README gives the full tables, how each set was made, and what the numbers do not show.

## How they fit together

- **rag-project** is the base. citedesk uses it as its knowledge base, citebook can use it too, and citecheck measures it.
- **citecheck** measures rag-project and citewise-markets with the same harness.
- **citedesk**, **citetally**, **citebook** and **citeflow** share one invented business, Kestrel Hollow Plumbing: its inbox, its invoices, its bookings and its payables.
- **citetune** fine-tunes a small model for citeflow's agent task and scores it with citeflow's own runner and scorer.
- **citegate** sits between an application and its models. Its routing rules are measured with citeflow's agent and citetune's fine-tuned model.
- **citebrief** reads all three each morning, read-only, and answers one question for the owner: what needs attention today?

## The data

rag-project, citedesk, citetally, citebook, citebrief, citeflow, citetune and citegate use invented data only, and each one says so in its README. citewise-markets downloads real public data (SEC filings, prices, headlines) at run time; the repository holds none of it except in the screenshots. The citecheck question set for citewise-markets quotes short excerpts of public SEC filings. Invented data shows that the machinery works. It does not show how a system behaves with a real business's documents.

## A reading order

1. **rag-project**: retrieval, cited passages and the first held-out evaluation.
2. **citecheck**: how the answers, and the judge that reads them, are measured.
3. **citewise-markets**: the same ideas with real public data and checks on every number.
4. **citedesk** and **citetally**: the model drafts or reads, code checks, a person approves.
5. **citebook**: the model acts through tools, behind a policy gate and a Confirm button.
6. **citebrief**: the three desks together, ranked by code into one brief that takes no action.
7. **citeflow**: an agent that calls tools over MCP, with a trace of every step and an evaluation against hosted models.
8. **citetune**: fine-tuning a small model for that agent task, and a sealed test of whether it beats prompting.
9. **citegate**: the gateway in front of the models, with limits, fallback and traces, and a test of when a hosted model is worth its cost.
