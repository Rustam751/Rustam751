# Rustam (Russ) Mukhtarov

ML engineer in San Francisco. I work on 3D medical imaging and on LLM systems that have to show where an answer came from.

M.S. in Artificial Intelligence & Data Science, San Francisco State University, expected May 2027.

[Website](https://mukhtarov.dev) · [LinkedIn](https://www.linkedin.com/in/russmukhtar/) · rustam@mukhtarov.dev

## Now

- **M.S. thesis:** a 3D segmentation and centerline pipeline for micro-CT scans of the human fallopian tube (PyTorch, MONAI, VTK, 3D Slicer). The repository is private until the thesis is submitted.
- **Memory Hub:** a self-hosted AI assistant with long-term memory. A local model on my own GPU handles private topics, and only open content reaches the Claude API. Private repository.

## Projects

**[RAG Document Assistant](https://github.com/Rustam751/rag-document-assistant)** · [demo page](https://rag.mukhtarov.dev)

Answers questions about PDFs with a citation for every claim (file, page, quote) and abstains when the documents lack the answer. On a 20-question benchmark: 0.87 retrieval hit rate and 100% abstention on unanswerable questions. FastAPI, ChromaDB, Claude, 29 offline tests, CI, Docker Compose.

**[Medical Image Classifier API](https://github.com/Rustam751/medical-image-classifier)** · [demo page](https://classifier.mukhtarov.dev)

A FastAPI and PyTorch service that returns a predicted class, the full probability breakdown and a Grad-CAM explanation for an uploaded scan. 94.1% accuracy and 0.94 macro-F1 on a reproducible synthetic 3-class benchmark. Not for clinical use. Docker, 20 tests, CI.

**[Job Search Agent](https://github.com/Rustam751/job-search-agent)** · [demo page](https://jobs.mukhtarov.dev)

A pipeline of Python and Claude Code workflows that finds ML roles and drafts tailored résumés, cover letters and form answers. A deterministic guard rejects any number, skill or date the master résumé does not contain, and nothing is submitted without a recorded human approval.

## Open source

- **Home Assistant core** (11 merged): fixed the ElevenLabs options flow resetting voice settings on every save, Hue scene transitions on V1 bridges, and the syslog auth facility.
- **actual-ai** (13 merged): fixed requests failing on current Claude models and tightened validation of LLM replies (invented rule names, unchecked category ids).
- **Home Assistant documentation** (97 merged): corrections checked against the integrations' code.
- Also merged in 3D Slicer, Actual Budget and WuzAPI. Open: MONAI, whatsmeow and two 3D Slicer bug fixes.

[All 126 merged pull requests](https://github.com/search?q=author%3ARustam751+is%3Apr+is%3Amerged+-user%3ARustam751&type=pullrequests), since November 2026.

## Earlier work

- **[DroneX](https://github.com/keremtatlici/dronehunter_teknofest2023):** led the AI and software team for UAV object detection (YOLO v4 Tiny, DroneKit, Gazebo). 1st place at the International UAV Competition.
- **[Alzheimer's PET classification](https://github.com/Abdoul1996/Alzheimer_Classification):** fine-tuned VGG16, InceptionV3 and ResNet50 on PET scans, up to 95% accuracy.
- **[DriveShare](https://github.com/Rustam751/driveshare-app):** designed and built the website for a peer-to-peer driveway parking concept from an HCI course. It presents the idea, the user research and the prototypes (Next.js, TypeScript, Tailwind). [Project site](https://driveshare.mukhtarov.dev)

## Skills

- **ML:** PyTorch, MONAI, scikit-learn, OpenCV, YOLO, TensorFlow
- **LLM:** Claude API, Ollama, RAG, ChromaDB, structured outputs, LLM evaluation, agents
- **Engineering:** Python, FastAPI, Docker, GitHub Actions, pytest, SQL, SQLite, Linux, Slurm, TypeScript, Next.js
