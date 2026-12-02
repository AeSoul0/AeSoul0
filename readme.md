<div align="center">

```text
    _    _____ ____              _ 
   / \  | ____/ ___|  ___  _   _| |
  / _ \ |  _| \___ \ / _ \| | | | |
 / ___ \| |___ ___) | (_) | |_| | |
/_/   \_\_____|____/ \___/ \__,_|_|
```

### Samuele Arabia · ÆSoul

***Embedded & Avionics SW Engineer · V&V @ ALTEN (ECSS/PUS) · Sapienza Rocket Team avionics***

[Portfolio](https://aesoul0.com) · [LinkedIn](https://www.linkedin.com/in/samuele-arabia-3aa255302/) · [CV](https://aesoul0.com/CV.pdf)

</div>

---

Real-time software for systems that cannot be debugged in the field: satellite on-board software and rocket avionics. Verification first, everywhere — ECSS at work, CI-gated pipelines in my own projects.

## Now

- **Embedded SW Engineer, ALTEN** — V&V of satellite on-board software against ECSS standards, including PUS.
- **Avionics Software Engineer, Sapienza Rocket Team** — C++/FreeRTOS firmware on RP2350 for real-time flight-data acquisition; ADC and GNSS sensor integration; firmware support for the Controls team's Kalman filter.
- **B.Sc. Computer and Control Engineering, Sapienza University of Rome** (expected March 2027).

## Focus

| Domain | Technologies |
|---|---|
| **Core** | Python, C/C++ |
| **Space — embedded & avionics** | ECSS, PUS, V&V, hardware-in-the-loop, Catch2 · C, C++17, FreeRTOS, STM32, RP2350 · ADC/GNSS acquisition, serial protocols, Kalman filter integration |
| **AI** | Pydantic AI, LLM agent orchestration, RAG, local inference (Ollama), pgvector |
| **Web** | Python, FastAPI, TypeScript, Next.js, Astro, PostgreSQL, Redis, MongoDB |
| **Tooling** | Git, CMake, Linux, Docker, GitHub Actions, CI/CD |

## Selected projects

**Telemetry Core** · *C++, CMake, ARM Cortex-M4, FreeRTOS*
Embedded telemetry platform for STM32. Event-driven producer-consumer architecture, designed verification-first: full business logic runs as a FreeRTOS simulation on PC, so the hardware port touches the transport layer only. Hardware bring-up in progress.

**ÆHub** · *Python, FastAPI, Pydantic AI, Next.js, PostgreSQL/pgvector, Redis, Tauri*
Local-first agent OS for tool-using LLM agents. Every model-proposed action passes a tool gateway enforcing policy, schema, budgets and human approval, with hash-chained audit and crash-resumable runs. 998 passing tests, 89% coverage, security scanning gated in CI.

**CodeForge** · *Astro, Fastify, MongoDB, TypeScript*
Portfolio platform generating technical documentation from repository context. Live at [aesoul0.com](https://aesoul0.com).

**NL-to-SQL** · *Python, FastAPI, Ollama, MariaDB*
Microservices turning natural language into schema-constrained SQL via a locally hosted model.

More at [aesoul0.com](https://aesoul0.com).

## Where I'm heading

- **From verifying to designing on-board software** — flight software design for space systems, ECSS end to end.
- **From filters to flight code** — implementing state estimation (Kalman) on real avionics hardware.
- **Systems engineering for space missions** — requirements, verification planning, mission lifecycle.
- **ML on sensor and telemetry data** — where my embedded and agent work converge.

## Contact

Open to collaborations on embedded, space and scientific-software projects.
[aesoul0.com](https://aesoul0.com) · [LinkedIn](https://www.linkedin.com/in/samuele-arabia-3aa255302/)
