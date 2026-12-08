# Computer Science Capstone ePortfolio

Archive of my computer science capstone ePortfolio: the enhancement narratives, a code review video, a self-assessment, and the early prototypes that became [**Ultron**](https://github.com/robertogeffrard/ultron), my local AI voice assistant.

**Live portfolio site:** https://robertogeffrard.github.io

## Contents
| Path | What it is |
|---|---|
| `index.html` | Original ePortfolio landing page |
| `self-assessment.pdf` | Professional self-assessment |
| `assets/CS_Resume.pdf` | Resume |
| `artifacts/Narrative 1–3.docx` | Enhancement narratives (software design, algorithms & data structures, databases) |
| `code-review/link` | Code review walkthrough video |
| `artifacts/ProjectUltronv1–v3/` | My voice-assistant prototypes: assistant loop, tool calling, conversation memory |
| `artifacts/Project Ultron original/` | Starting point, built on a vendored copy of [OpenAI Whisper](https://github.com/openai/whisper) (MIT license) for speech recognition |

## Evolution of Project Ultron
1. **v1:** a basic voice loop with Whisper speech-to-text and simple tools
2. **v2:** real-time speech-to-text and a cleaner assistant/tool split
3. **v3:** a conversation memory module
4. **Today:** a rebuild as a Home Assistant + Ollama + FastAPI architecture, now in its [own repo](https://github.com/robertogeffrard/ultron)
