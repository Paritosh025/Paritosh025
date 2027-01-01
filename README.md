# Hi, I'm Paritosh 👋

**AI Engineer | Agentic AI & LLM Systems | RAG & NLP**

I'm a Master's student in Data Science at TU Dortmund. I work on different kinds of AI agents, from multi-agent trip planners to secure RAG assistants, and I want to keep building in this field. I'm also a co-author of an ICPR 2024 paper on text generation.

📍 Dortmund, Germany. **Open to internships and working student roles in AI and LLM engineering.**

[![Portfolio](https://img.shields.io/badge/Portfolio-222222?logo=githubpages&logoColor=white)](https://paritosh025.github.io/portfolio/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/paritosh-sharma-ai) [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:paritoshsharma025@gmail.com)

## Featured projects

### ✈️ [TripPolicy Copilot](https://github.com/Paritosh025/trippolicy-copilot): multi-agent travel policy assistant (2026)

AI agents that plan business trips and catch policy violations before booking, not after the money is spent.

- Flight, hotel, weather and policy agents run in parallel, and a manager approves every trip
- An n8n workflow emails the manager every policy violation and saves each decision in an audit log
- Detected policy violations: **29% → 100%** on a live 10-trip benchmark
- Planning time **52% lower**, cost per trip **33% lower**, 68 automated tests

`LangGraph` `MCP` `n8n` `Corrective RAG` `FastAPI` `PostgreSQL` `ONNX Runtime` `AWS`

### 🔐 [NeedToKnow](https://github.com/Paritosh025/needtoknow-ai): secure enterprise RAG assistant (2026)

Gives employees cited answers from company documents while keeping restricted files out of reach.

- Permissions are checked inside every search: **0 leaks in 660** retrieved passages
- **29 of 29** test questions answered correctly, typically in **2.4 seconds**
- Guardrails against prompt injection and masking of personal data
- **169 automated tests** and security scans (Bandit, pip-audit) run in CI on every change

`AWS Bedrock` `LangGraph` `Pinecone` `Guardrails` `Docker` `GitHub Actions`

### 🌱 [Plant Species Classifier](https://github.com/Paritosh025/plant-species-classifier): deep learning model comparison (2025)

Compares five image models on 12 plant seedling species.

- Fine-tuned models reach **96.6% to 97.9% accuracy** on 713 unseen test images, against 87.4% for a custom CNN
- EfficientNet-B0 nearly matches ViT-B/16 with over **20 times fewer parameters** and runs about **6 times faster** on a CPU
- Grad-CAM heatmaps show that the model focuses on the leaves, not the background

`PyTorch Lightning` `Vision Transformer` `EfficientNet` `Transfer Learning`

## Research

- 📄 **[AI Based Story Generation](https://doi.org/10.1007/978-3-031-78128-5_3)**, ICPR 2024, Springer LNCS. We fine-tuned GPT-2 on 12 novels and compared it with an LSTM, using a human survey and GPT-4o as a judge.
- 🩻 **Research Intern, IIT Patna (2023).** Built an automatic radiology report generator: prepared 7,470 chest X-rays and 3,955 reports, and trained an encoder-decoder model with attention (CheXNet image features, GRU decoder) in TensorFlow/Keras, with the data split by patient. Later fixed the loss masking (78% of the training targets were padding) and added beam search, raising BLEU-1 from 0.19 to 0.41 on 350 test patients.

## Skills

| Area | Tools |
|---|---|
| **Agentic AI & LLMs** | LangGraph, LangChain, Multi-Agent Systems, RAG, MCP, OpenAI API, AWS Bedrock, Guardrails, LLM Evaluation, LangSmith, Prompt Engineering |
| **Machine Learning & NLP** | PyTorch, TensorFlow, Hugging Face Transformers, Computer Vision, scikit-learn, ONNX Runtime |
| **Backend & Cloud** | FastAPI, REST APIs, PostgreSQL, Pinecone, Docker, Linux, Git, GitHub Actions, CI/CD, pytest, AWS (S3, ECR, EC2) |
| **Data Science** | Pandas, NumPy, Statistical Modeling, Simulation-Based Inference, Model Evaluation |
| **Programming** | Python, SQL, C/C++, JavaScript |

## Education

- **M.Sc. Data Science**, TU Dortmund University (2024 to present)
- **B.Tech Computer Science and Engineering**, IIIT Una (2020 to 2024)
