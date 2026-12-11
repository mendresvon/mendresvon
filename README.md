# Von Breznev A. Mendres 馬盛中

Computer Science student at STUST in Tainan, Taiwan. Class of 2027, ranked #1 in an all-Mandarin CS program.

[Portfolio](https://von-mendres-portfolio.vercel.app) · [Resume](https://von-mendres-portfolio.vercel.app/resume) · [LinkedIn](https://www.linkedin.com/in/vonmendres/) · [Email](mailto:mendresvon@gmail.com)

I like building things end to end: models and the apps that serve them, web backends and the pipelines that deploy them, and firmware for small robots and sensors.

## Selected work

**[PatternLab](https://github.com/mendresvon/patternlab-public)** · Undergraduate thesis, 2026\
Finds Mandarin-to-English transfer errors in learner writing and explains each one in English and Traditional Chinese. RoBERTa-base with a BiLSTM-Attention head for detection, LoRA-tuned Qwen3.5-4B for explanations, served from Cloud Run.

**[Causal ablation study](https://github.com/mendresvon/multimodal-causal-ablation-public)** and **[neuron feature mapping](https://github.com/mendresvon/neuron-feature-mapping-public)** · NCKU summer research, 2026\
Two interpretability studies on multimodal emotion recognition with Prof. Kun-Chan Lan. Probe-selected audio neurons drove predictions in 12/12 within-model tests but did not transfer across models (0/6). The follow-up, on whether anger neurons encode loudness, came back negative.

**[FilmFolio](https://github.com/mendresvon/FilmFolio)** · Full-stack app, 2025\
A movie watchlist with TMDB search. React on Vercel, a Dockerized Express API on Cloud Run deployed by GitHub Actions, and a Redis cache in front of TMDB.

**[Dorm IoT](https://github.com/mendresvon/dorm-iot)** · IoT final project, 2026\
RFID door access and room lighting for a dorm. ESP32 firmware talks MQTT to an Express backend that logs entries, emails parents, and drives a live dashboard.

**[AGV line follower](https://github.com/mendresvon/agv-line-follower)** · Intelligent Robotics team project, 2026\
Arduino Uno firmware for a line-following vehicle with a 200 Hz PD steering loop, junction handling, and ultrasonic obstacle bypass in progress.

## Stack

- **Languages:** Python, C/C++, JavaScript, TypeScript, SQL
- **AI / ML:** PyTorch, Hugging Face Transformers, LoRA, fastai, OpenCV
- **Web & backend:** React, Node.js, Express, FastAPI, MongoDB, Redis
- **Cloud & DevOps:** Docker, GCP Cloud Run, GitHub Actions, Linux, Git
- **Embedded & IoT:** ESP32, Arduino, MQTT
