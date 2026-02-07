```mermaid


sequenceDiagram
    autonumber

    participant Client
    participant DomainService as Domain Service
    participant Preparation
    participant ServiceBus as Service Bus
    participant CalculationService as Calculation Service

    Client->>DomainService: Start async calculation
    DomainService->>Preparation: Prepare calculation
    Preparation->>ServiceBus: Publish calculation command
    DomainService-->>Client: 202 Accepted (calculationId)

    Note over Client,DomainService: Client switches to polling

    loop Poll calculation status
        Client->>DomainService: Get calculation status
        DomainService-->>Client: Status (Pending / Running)
    end

    ServiceBus->>CalculationService: Consume calculation command
    CalculationService->>CalculationService: Execute calculation
    CalculationService->>DomainService: Update calculation result/status

    Client->>DomainService: Get calculation status
    DomainService-->>Client: Status = Completed + Result

```