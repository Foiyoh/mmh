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
