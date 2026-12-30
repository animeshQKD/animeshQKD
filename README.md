# Animesh Sinha Roy

Applied AI engineer: LLM agents, RAG and evaluation. Remote from Bengaluru, India.
Physicist (PhD 2018) and Senior Postdoctoral Research Fellow at the Raman Research Institute.

Between November and December 2026 I built and published the six apps below. Each is a free
Hugging Face Space with its code on GitHub. Where an app was measured on data held out while
building it, the result was published as it came out, weak numbers included; the full method
is in each repository's README.

## Projects

| Project | What it does | Measured |
| --- | --- | --- |
| **Government Bid Checker** · [Space](https://huggingface.co/spaces/animeshQKD/gov-bid-checker) · [code](https://github.com/animeshQKD/gov-bid-checker) | Reads a US federal services solicitation (SAM.gov API or upload) and checks a small business's eligibility row by row, quoting the source. Code, not the model, sets every verdict and the bid summary. Two MCP tools. | 20 held-out solicitations (2026-12-27), 4 refused by the app's size limits. On the 16 read: 103 of 251 criteria found (41 %), 111 of 167 rows were criteria (66 %), 216 of 309 verdicts right (70 %), 26 of 48 summaries right (54 %). |
| **Tender Eligibility Checker** · [Space](https://huggingface.co/spaces/animeshQKD/tender-eligibility-checker) · [code](https://github.com/animeshQKD/tender-eligibility-checker) · [article](https://huggingface.co/blog/animeshQKD/bid-or-no-bid-a-tender-checker-where-code-not-the) | The same approach for Indian GeM services bids, with an Excel compliance matrix and an MCP tool. | 12 held-out bids (2026-12-12): 115 of 176 criteria found (65 %), 118 of 194 rows were criteria (61 %), 269 of 345 verdicts right (78 %), "Met" wrongly given 13 times of 345 (3.8 %), 29 of 36 summaries right (81 %). |
| **traceground** · [PyPI](https://pypi.org/project/traceground/) · [Space](https://huggingface.co/spaces/animeshQKD/traceground) · [code](https://github.com/animeshQKD/traceground) · [article](https://huggingface.co/blog/animeshQKD/traceground-what-a-model-free-check-catches-in-rea) | Python package (MIT) that lists every number, quote, value or tool-call argument in an AI answer that its sources or tool trace don't support. No model involved, so the same input always gives the same verdict. | RAGTruth test split, 2,675 answers: 7 of 172 high-severity findings were false alarms (4 %). Final test of 0.2.0: 249 of 282 planted errors caught (88 %), but false alarms on 20 of 62 correct answers (32 %). |
| **Understand Your Health Insurance** · [Space](https://huggingface.co/spaces/animeshQKD/understand-your-health-insurance) · [code](https://github.com/animeshQKD/understand-your-health-insurance) | Answers questions about an Indian health insurance policy wording, citing the exact clause, with every amount, date and percentage checked against it. Hindi, Bengali, Marathi and Telugu as well as English. | 124 of 150 answers passed (2026-11-27) and 15 of 16 (2026-12-01) on questions written for measuring; both sets were then used to fix the app. |
| **Ask Your Quantum Physics Research Papers** · [Space](https://huggingface.co/spaces/animeshQKD/ask-quantum-physics-papers) · [code](https://github.com/animeshQKD/ask-quantum-physics-papers) | RAG over uploaded papers: two-column layout and equations read with PyMuPDF, search with Qdrant, and every sentence cites a passage that a checker verifies. | 44 test questions over 81 arXiv papers (2026-11-16): 43 answers passed every check, 33 cited the expected passage or the one next to it. |
| **Quantum Information Agent** · [Space](https://huggingface.co/spaces/animeshQKD/quantum-information-agent) · [code](https://github.com/animeshQKD/quantum-information-agent) | LangGraph agent for photonic quantum information. The model never computes a number: 32 physics tools do, and an answer checker compares the text with the tool results. Also an MCP server. | 694 tests and 30 analytic checks on the physics tools. |

## How I work

- **Measure on held-out data.** Right answers are written and frozen before the app is run on
  them, and the numbers are published as measured; a set later used for fixes is no longer called
  held out.
- **Let code decide what must be right.** Models read and propose; code computes numbers and
  verdicts, and model-free checks flag what the sources don't support.
- **Run on free or low-cost models** (Hugging Face Inference Providers, Groq), with daily caps;
  the two bid checkers and the insurance app delete uploads after reading them and log nothing of them.

## Skills

LangGraph, smolagents, LlamaIndex, MCP, Gradio, Qdrant, PyMuPDF, Tesseract OCR · Python,
PyTorch, TensorFlow, fine-tuning (LoRA, QLoRA, DPO) · pytest, GitHub Actions, PyPI, Hugging Face
Spaces.

Contact: [animesh.iitm09@gmail.com](mailto:animesh.iitm09@gmail.com) · [Hugging Face](https://huggingface.co/animeshQKD)
