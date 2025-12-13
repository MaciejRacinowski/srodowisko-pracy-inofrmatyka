```mermaid
graph TD
  subgraph Uzytkownicy
    Kibic[Kibic]
    Klub[Klub]
    Organizator[Organizator]
    Admin[Administrator / Redaktor]
  end

  subgraph Frontend["Frontend (RESPONSYWNY)"]
    FE[Frontend]
  end

  Kibic --> FE
  Klub --> FE
  Organizator --> FE
  Admin --> FE

  FE -->|REST API| BE

  subgraph BackendGroup["Backend API"]
    BE[Backend]
    Panel[Panel administracyjny]
  end

  Admin --> Panel
  Panel --> BE

  BE --> DB[(PostgreSQL / MySQL)]
  BE --> Import[Import CSV / JSON]
  BE --> External[Zewnętrzne API]

  Import --> DB
  External --> DB

  DB --> Generator[Generator tabel ligowych]


