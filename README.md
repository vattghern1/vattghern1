## About me

I'm a student working on personal and team software projects. I've built APIs for payments and lending, packaged multi-service applications with Docker, and integrated local language models into apps.

## Tech Stack

**Languages**

![Java](https://img.shields.io/badge/Java-30363D?logo=openjdk&logoColor=F0A460)
![Python](https://img.shields.io/badge/Python-30363D?logo=python&logoColor=FFD866)

**Backend & data**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-30363D?logo=springboot&logoColor=83D472)
![Spring Security](https://img.shields.io/badge/Spring%20Security-30363D?logo=springsecurity&logoColor=83D472)
![REST APIs](https://img.shields.io/badge/REST%20APIs-30363D)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-30363D?logo=postgresql&logoColor=84B6F4)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-30363D?logo=apachekafka&logoColor=E6EDF3)

**Infrastructure & tooling**

![Linux](https://img.shields.io/badge/Linux-30363D?logo=linux&logoColor=FFD866)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-30363D?logo=docker&logoColor=64B5F6)
![Bash](https://img.shields.io/badge/Bash-30363D?logo=gnubash&logoColor=83D472)
![Git](https://img.shields.io/badge/Git-30363D?logo=git&logoColor=F08878)
![CI/CD](https://img.shields.io/badge/CI%2FCD-30363D)
![JUnit](https://img.shields.io/badge/JUnit-30363D?logo=junit5&logoColor=83D472)

**Local AI**

![Spring AI](https://img.shields.io/badge/Spring%20AI-30363D?logo=spring&logoColor=83D472)
![Ollama](https://img.shields.io/badge/Ollama-30363D?logo=ollama&logoColor=E6EDF3)
![RAG](https://img.shields.io/badge/RAG-30363D)

## Projects

### [mini-wallet](https://github.com/vattghern1/mini-wallet)

A personal project that models an electronic wallet with four services behind an API gateway. It handles top-ups and transfers with a double-entry ledger, prevents duplicate operations on retries, and updates transaction statements asynchronously through Kafka.

### [Credit Cabinet](https://github.com/vattghern1/credit-cabinet)

An Alfa-Bank hackathon prototype where entrepreneurs can compare financing options, submit applications, and track their progress. A local AI assistant explains product terms and application fields.

**My role** — I connected a local Qwen model to the Java backend with Spring AI and Ollama to power the in-app assistant. I also built the application API and background processing, integrated the Python scoring service, and set up Docker Compose.

### [Alfa Course Assistant](https://github.com/vattghern1/alfa-tg-botik)

A team hackathon project with a Telegram bot and Mini App for entrepreneurs. It answers questions using Alfa Course materials, helps users build action plans, and sends scheduled reminders.

**My role** — I connected the local language model to the Java backend with Spring AI and Ollama, using retrieved course materials to ground the assistant's answers. I also built the services for business profiles, plans, and reminders that the bot and Mini App share.
