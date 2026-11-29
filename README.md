## About me

I'm a student working on personal and team software projects. I've built APIs for payments and lending, packaged multi-service applications with Docker, and integrated local language models into apps.

## Tech Stack

<table>
  <tr>
    <td width="400" align="center" valign="top">
      <strong>Backend &amp; data</strong><br><br>
      <img width="112" height="24" alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-30363D?logo=springboot&amp;logoColor=83D472">
      <img width="136" height="24" alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-30363D?logo=springsecurity&amp;logoColor=83D472">
      <img width="80" height="24" alt="REST APIs" src="https://img.shields.io/badge/REST%20APIs-30363D"><br>
      <img width="109" height="24" alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-30363D?logo=postgresql&amp;logoColor=84B6F4">
      <img width="124" height="24" alt="Apache Kafka" src="https://img.shields.io/badge/Apache%20Kafka-30363D?logo=apachekafka&amp;logoColor=E6EDF3">
      <img width="78" height="24" alt="Flyway" src="https://img.shields.io/badge/Flyway-30363D?logo=flyway&amp;logoColor=F08878">
    </td>
    <td width="400" align="center" valign="top">
      <strong>Infrastructure &amp; tooling</strong><br><br>
      <img width="145" height="24" alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-30363D?logo=docker&amp;logoColor=64B5F6">
      <img width="68" height="24" alt="Linux" src="https://img.shields.io/badge/Linux-30363D?logo=linux&amp;logoColor=FFD866">
      <img width="71" height="24" alt="nginx" src="https://img.shields.io/badge/nginx-30363D?logo=nginx&amp;logoColor=83D472"><br>
      <img width="52" height="24" alt="Git" src="https://img.shields.io/badge/Git-30363D?logo=git&amp;logoColor=F08878">
      <img width="52" height="24" alt="CI/CD" src="https://img.shields.io/badge/CI%2FCD-30363D">
      <img width="66" height="24" alt="JUnit" src="https://img.shields.io/badge/JUnit-30363D?logo=junit5&amp;logoColor=83D472">
    </td>
  </tr>
  <tr>
    <td width="400" align="center" valign="top">
      <strong>Languages &amp; scripting</strong><br><br>
      <img width="64" height="24" alt="Java" src="https://img.shields.io/badge/Java-30363D?logo=openjdk&amp;logoColor=F0A460">
      <img width="80" height="24" alt="Python" src="https://img.shields.io/badge/Python-30363D?logo=python&amp;logoColor=FFD866">
      <img width="40" height="24" alt="SQL" src="https://img.shields.io/badge/SQL-30363D"><br>
      <img width="66" height="24" alt="Bash" src="https://img.shields.io/badge/Bash-30363D?logo=gnubash&amp;logoColor=83D472">
      <img width="85" height="24" alt="PowerShell" src="https://img.shields.io/badge/PowerShell-30363D">
    </td>
    <td width="400" align="center" valign="top">
      <strong>Local AI</strong><br><br>
      <img width="95" height="24" alt="Spring AI" src="https://img.shields.io/badge/Spring%20AI-30363D?logo=spring&amp;logoColor=83D472">
      <img width="80" height="24" alt="Ollama" src="https://img.shields.io/badge/Ollama-30363D?logo=ollama&amp;logoColor=E6EDF3">
      <img width="49" height="24" alt="Qwen" src="https://img.shields.io/badge/Qwen-30363D"><br>
      <img width="40" height="24" alt="RAG" src="https://img.shields.io/badge/RAG-30363D">
      <img width="92" height="24" alt="pgvector" src="https://img.shields.io/badge/pgvector-30363D?logo=postgresql&amp;logoColor=84B6F4">
    </td>
  </tr>
</table>

## Projects

### [mini-wallet](https://github.com/vattghern1/mini-wallet)

A personal project that models an electronic wallet with four services behind an API gateway. It handles top-ups and transfers with a double-entry ledger, prevents duplicate operations on retries, and updates transaction statements asynchronously through Kafka.

### [Credit Cabinet](https://github.com/vattghern1/credit-cabinet)

An Alfa-Bank hackathon prototype where entrepreneurs can compare financing options, submit applications, and track their progress. A local AI assistant explains product terms and application fields.

**My role** — I connected a local Qwen model to the Java backend with Spring AI and Ollama to power the in-app assistant. I also built the application API and background processing, integrated the Python scoring service, and set up Docker Compose.

### [Alfa Course Assistant](https://github.com/vattghern1/alfa-tg-botik)

A team hackathon project with a Telegram bot and Mini App for entrepreneurs. It answers questions using Alfa Course materials, helps users build action plans, and sends scheduled reminders.

**My role** — I connected the local language model to the Java backend with Spring AI and Ollama, using retrieved course materials to ground the assistant's answers. I also built the services for business profiles, plans, and reminders that the bot and Mini App share.
