# java-quest

Gamifizierte Webanwendung für die Lehre von Java-Grundlagen: Stack/Heap-Visualisierung, Quiz mit Ranglisten und Avatar-Progression. Projektarbeit, FH Dortmund.

## Voraussetzungen für die lokale Entwicklung

Für den lokalen Start der gesamten Anwendung werden benötigt:

- Docker Desktop
- Docker Compose
- Git

Eine separate Installation von Node.js oder Java ist für den Docker-Start nicht erforderlich. Der Frontend-Container verwendet Node.js, der Backend-Container Java 21.

## Anwendung lokal starten

Im Projektverzeichnis `java-quest` zuerst die Umgebungsvariablen bereitstellen:

```powershell
Copy-Item .env.example .env
```

Danach die Anwendung mit Docker Compose starten:

```powershell
docker compose up --build
```

Docker startet PostgreSQL, das Spring-Boot-Backend und das Vite-Frontend. Die Dienste bleiben im Vordergrund aktiv und können mit `STRG+C` beendet werden. Alternativ kann der Start im Hintergrund erfolgen:

```powershell
docker compose up --build -d
```

Zum Beenden aller Dienste:

```powershell
docker compose down
```

## Verfügbare Dienste

| Dienst | Adresse bzw. Port |
| --- | --- |
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8080 |
| Health-Endpunkt | http://localhost:8080/api/health |
| PostgreSQL | `localhost:5432` |

Mit folgendem Befehl kann der Health-Endpunkt zusätzlich geprüft werden:

```powershell
Invoke-RestMethod http://localhost:8080/api/health
```
