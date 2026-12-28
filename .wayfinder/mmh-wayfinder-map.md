---
name: wayfinder
description: Wayfinder map for MMH project
---
## Destination
Ein vollständig funktionaler Prototyp einer lokalen KI‑gestützten Web‑Applikation (Java 25 Spring Boot 4.x, Angular TS, PostgreSQL, Docker‑Compose, Ollama‑Integration) inklusive täglichem Aktien‑ und ETF‑Bericht, Portfolio‑Monitoring und politischer Nachrichten‑Analyse.

## Notes
* Tech‑Stack: Java 25 Spring Boot 4.x, Spring AI, Ollama (lokal auf Host, URL konfigurierbar), Angular (Material oder eigene Komponenten), PostgreSQL (Docker‑Compose).  
* Ziel ist kein kommerzieller Betrieb – kostenfreie lokale Ressourcen, optional später eigener Home‑Server.  
* Alle Datenquellen sollen kostenlos zugänglich sein.  
* Der KI‑Job soll konfigurierbar gestartet werden (z. B. 30 Minuten vor Marktöffnung), mit Möglichkeit, die Zeit und Modelle dynamisch zu ändern.  
* Front‑End‑Navigation/Design wird später prototypisch entwickelt.  
* Trade‑Republic‑API‑Integration ist aus Scope heraus.

## Decisions so far

## Not yet specified
* Auswahl der KI‑Modelle (z. B. Llama‑2‑7B, GPT‑4‑o‑mini, etc.) – Forschungs‑Ticket.
* Architektur‑Diagramm des gesamten Systems (Backend, Frontend, DB, Scheduler, Ollama) – Forschungs‑Ticket.
* Spezifische Datenquellen für Aktien‑/ETF‑Daten (z. B. Yahoo Finance, Alpha‑Vantage, etc.) – Forschungs‑Ticket.
* Struktur und Spezifikation des täglichen Berichts (Tabellen, Felder, JSON‑Schema) – Forschungs‑Ticket.
* Design‑Prototyp für Front‑End‑Navigation (Tabs, Komponenten, Layout) – Prototyp‑Ticket.
* Konfigurations‑Management (Zeitplan, Modell‑URL, Auth‑Keys) – Forschungs‑Ticket.

## Out of scope
* Trade‑Republic oder andere Broker‑APIs.
* Mobile‑App oder responsive‑Design‑Optimierung (noch nicht geplant).
* Echtzeit‑Streaming oder Live‑Trade‑Ausführung.
* Skalierung auf mehrere Benutzer (Multi‑Tenant).
## Additional Decisions

- **Tech Stack Finalization**: Adopt Spring Boot 4.x with Java 25, Spring AI, Ollama (Docker container, URL configurable).
- **Database Schema**: PostgreSQL with tables: `reports`, `portfolio`, `stocks`, `etfs`, `news`, `config` (JSON). Primary keys and indexes defined.
- **Scheduler**: Spring `@Scheduled` bean runs daily at `09:30 CET` (30 min before market open) or configurable via `config.schedule.time`.
- **Configuration Management**: `application.yml` + environment variables; optional `dotenv` for local dev. Secrets stored in local `.env` and injected.
- **Data Sources**: Use Yahoo Finance (`yfinance` API wrapper) for price/history; Alpha‑Vantage free tier for dividends and quarterly reports; News via NewsAPI (free tier) for political impact.
- **Frontend**: Angular 15+, Material Design, component‑driven UI. REST endpoints exposed by Spring Boot.
- **Docker Compose**: Compose file defines services: `backend`, `frontend`, `db`, `ollama`. Compose version 3.9.
- **API Endpoints**: `/api/reports`, `/api/portfolio`, `/api/news`, `/api/config`.
