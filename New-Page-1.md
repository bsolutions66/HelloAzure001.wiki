```mermaid

sequenceDiagram
  autonumber
  actor User
  box Root Scope
    participant Client
    participant API as Server API
    participant Database@{ "type" : "database" }
    participant Channel@{ "type" : "queue" }
    participant Worker as Calc Worker
  end

  box rgb(238, 232, 170) Calculation Scope
     participant Calc as Calculation Orchestrator
     participant CalcAPI as Calc API
  end

  User->>Client: Enters Data
  Client->>API: POST /documents

  API->>Database: Persist Document    
  API->>Channel: Enqueue Calc-Request
  API-->>Client: [HTTP 202 Accepted]

  Channel->>Worker: Dequeue Calc-Request

  alt New request for same DocumentId
      Worker->>Worker: Cancel running calculation
  end

  Worker->>Worker: Debounce (e.g. 500ms)
  Worker->>CalcAPI: POST /calculate

  alt HTTP 200 OK
    CalcAPI-->>Worker: Calculation Result
    Worker->>Database: Persist Calculation Result
  end

  loop Polling bis Ergebnis verfügbar
    Client->>API: Status anfragen
      alt Ergebnis noch nicht fertig
        API-->>Client: Status = läuft
      else Ergebnis fertig
        API-->>Client: Ergebnis
      end
  end

```