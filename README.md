## Hi, I'm Swasti

I'm a master's student in Computer Science at Purdue. Most of my time goes into research on diffusion models for brain MRI: using them to generate training data for tumor classifiers, and to edit tumors so we can see what a classifier is actually paying attention to.

Before Purdue I studied Computer Science and Data Science at UW–Madison, did research on mixture-of-experts models, and worked as a software engineer at AidenAI building LLM agents and document pipelines.

I like building things people actually use, and I like problems where the path isn't obvious at the start. Away from the keyboard I write poems and dance.

**Interested in:** generative models · interpretability · medical imaging · efficient fine-tuning · LLM agents

<br>

### Research

**[Diffusion augmentation and counterfactuals for brain tumor MRI](https://github.com/swastisingh2/brainMRI-classification-diffusion)**
Can synthetic images aimed at a classifier's mistakes fix them? We fine-tuned Stable Diffusion 1.5 with LoRA on tumor slices, tested three augmentation strategies against standard augmentation, and used tumor-masked edits to probe what drives predictions. Keeping the tumor intact in generated images mattered more than targeting, and edits confined to the tumor flipped predictions far less often than unrestricted ones.
`PyTorch` `Diffusers` `LoRA` `Grad-CAM`

**[Parameter-efficient fine-tuning for skill extraction](https://github.com/swastisingh2/skill-extraction-peft)**
Classifier-only, partial, full and LoRA fine-tuning of BERT and JobBERT on SkillSpan, from 10% to 100% of the training data. Rank-8 LoRA trains 0.28% of the parameters and reached 57.6 span F1 against 58.0 for full fine-tuning.
`Transformers` `PEFT` `seqeval` `Slurm`

<br>

### Building

**[MedSync](https://github.com/swastisingh2/medsync)**: medication manager for seniors and their caregivers, with barcode entry, reminders, drug interaction checks and an AI assistant.
`React Native` `Expo` `Firebase` `Gemini`

**[YourCart](https://github.com/swastisingh2/yourcart-meal-planner)**: meal planner that suggests recipes from what's already in your pantry.
`React` `TypeScript` `Express` `Prisma` `PostgreSQL`

**[Animify](https://github.com/swastisingh2/Animify)**: describe an animation in plain English and get a rendered video back, then keep refining it in the same chat. Built with my best friends.
`React` `AWS Lambda` `SQS` `S3` `Manim` `OpenAI`

<br>

### Industry

**AidenAI**: built a document intelligence platform for insurance paperwork (Textract OCR, LLM extraction and human review for low-confidence fields), and earlier a multi-agent system that turns plain-English requests into low-code UI components.
**Amazon Shopbop** (capstone): StyleSync, a product ranking and discovery app on AWS Lambda, API Gateway and DynamoDB.

<br>

### Tools

**ML:** PyTorch, Hugging Face (Transformers, PEFT, Diffusers), scikit-learn, Weights & Biases
**LLM systems:** LangGraph, LangChain, MCP, RAG
**Software:** Python, TypeScript, Java, SQL, React, React Native, Node.js, FastAPI, PostgreSQL
**Infra:** AWS, Docker, Kafka, Slurm

<br>

[swastisingh.com](https://swastisingh.com) · [LinkedIn](https://www.linkedin.com/in/swastisingh)
