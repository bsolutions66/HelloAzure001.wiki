```markdown

sequenceDiagram
  autonumber
  participant User
  participant Client
  participant API as Server API
  participant DB as Database
  participant Channel
  participant Worker as Calc Worker
  participant CalcAPI as Calc API

  User->>Client: Enters Data
  Client->>API: POST /documents

  API->>DB: Persist Document    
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
    Worker->>DB: Persist Calculation Result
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