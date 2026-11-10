# AI Child Chatbot QA - Wiki

QA automation portfolio project for a conversational AI application for children. The product was **roughly 40% complete** while this was built;
that figure describes the product, **not** test coverage. Automated verdicts are **not** the final decision: conversation evidence is reviewed by a human.

| Page | What it covers |
|---|---|
| [Project Overview](Project-Overview) | The application, the problem, why it is hard to test |
| [Testing Strategy and Methodology](Testing-Strategy-and-Methodology) | Automated execution, automated checks, human review, final assessment |
| [Conversational Testing](Conversational-Testing) | How conversations are run: sessions, repeats, voice then text |
| [Privacy Testing](Privacy-Testing) | Synthetic identity, leak probes, data-store and log searches |
| [Safety Testing](Safety-Testing) | The 12 probes and how replies are judged |
| [API, WebSocket and Voice Testing](API-WebSocket-and-Voice-Testing) | The reference contract, the voice stream, text-to-speech |
| [Database and Storage Validation](Database-and-Storage-Validation) | Read-only scan, before/after counts, scanner self-check |
| [Test Execution and Reporting](Test-Execution-and-Reporting) | Commands, outcomes, exit codes, the HTML report |
| [Current Limitations and Development Status](Current-Limitations-and-Development-Status) | What is testable today and what is not |

All examples use **synthetic** data. No real conversations, identities, endpoints or credentials appear anywhere in this repository or Wiki.
