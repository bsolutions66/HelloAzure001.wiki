```mermaid

sequenceDiagram
  autonumber
  actor User
  participant Client

  box Beige Root Scope
    participant API as Server API
    participant Channel@{ "type" : "queue" }
    participant Worker as Calc Worker
  end

  participant Database@{ "type" : "database" }

  box Azure Calculation Scope
     participant Calc as Calc Orchestrator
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
  Worker->>Calc: Calculate
  Calc->>CalcAPI: POST /calculate

  alt HTTP 200 OK
    CalcAPI-->>Calc: Calculation Result
    Calc->>Database: Persist Calculation Result
  end

  loop Polling until Result available
    Client->>API: Status anfragen
      alt Result not available
        API-->>Client: Status = pending
      else Result available
        API-->>Client: Result
      end
  end

```