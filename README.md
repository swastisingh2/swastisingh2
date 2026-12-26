### Hi, I'm Swasti

I build software and ML systems, mostly to understand how things really work. Lately that means fine-tuning language models, testing whether generated data can fix a classifier's weak spots, and putting LLMs inside apps that real people use.

- Things I keep thinking about: when parameter-efficient fine-tuning is enough, why validation gains vanish on the test set, and how to see what a model is actually paying attention to.
- Off the clock: anime, cooking something I've never made before, writing poems and dancing.

<br>

#### Built

**[Animify](https://github.com/swastisingh2/Animify)**: describe an animation in plain English, watch it render, then keep editing it in the same chat. An LLM writes Manim code and a queue-backed worker turns it into video. Made with my best friends. [How it works →](https://github.com/swastisingh2/Animify/blob/main/ARCHITECTURE.md)
<sub>React · AWS Lambda · SQS · S3 · Manim · OpenAI</sub>

**[MedSync](https://github.com/swastisingh2/medsync)**: a medication app for older adults and the people who look after them, with barcode entry, recurring reminders, offline drug interaction checks and an AI assistant.
<sub>React Native · Expo · SQLite · Firebase · Gemini</sub>

**[YourCart](https://github.com/swastisingh2/yourcart-meal-planner)**: a meal planner that checks recipes against your pantry and tells you what's missing.
<sub>React · TypeScript · Express · Prisma · PostgreSQL</sub>

<br>

#### Experiments

**[How much of BERT do you need to fine-tune?](https://github.com/swastisingh2/skill-extraction-peft)**
Four fine-tuning strategies, two models, four data sizes and three seeds, on pulling skills out of job postings. A LoRA adapter training 0.28% of the weights came within half a point of full fine-tuning.
<sub>Transformers · PEFT · Slurm</sub>

**[Can generated images fix a classifier's blind spot?](https://github.com/swastisingh2/brainMRI-classification-diffusion)**
We fine-tuned Stable Diffusion with LoRA to make extra training images aimed at the class a classifier got wrong most. It didn't help. Image quality mattered more than targeting, and a gain on validation disappeared on the test set.
<sub>PyTorch · Diffusers · Grad-CAM</sub>

<br>

#### Tools

Python · PyTorch · Hugging Face · TypeScript · React · React Native · Node · PostgreSQL · AWS · Docker

<br>

<sub>[swastisingh.com](https://swastisingh.com) · [LinkedIn](https://www.linkedin.com/in/swastisingh)</sub>
