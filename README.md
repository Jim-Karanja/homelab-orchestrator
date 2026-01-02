![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=for-the-badge&logo=ansible&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
## 🏗 System Infrastructure

```mermaid
graph TD
    subgraph Internet_Local_Network [External Access]
        User((User/Browser))
    end

    subgraph Docker_Host [Ubuntu Server - Homelab Host]
        
        subgraph Ingress_Layer [Traffic Control]
            NPM[Nginx Proxy Manager]
        end

        subgraph Monitoring_Stack [Observability & SRE Layer]
            PROM[(Prometheus)]
            GRAF[Grafana]
            NODE[Node Exporter]
            BLACK[Blackbox Exporter]
        end

        subgraph Apps_Layer [Services]
            PIH[Pi-hole]
            HOME[Homepage]
            PORT[Portainer]
        end

        subgraph Storage_Layer [Data Persistence]
            VOL[(Docker Volumes)]
        end
    end

    %% Traffic Flow
    User -->|Port 80/443| NPM
    NPM -->|Reverse Proxy| GRAF
    NPM -->|Reverse Proxy| PIH
    NPM -->|Reverse Proxy| HOME
    NPM -->|Reverse Proxy| PORT

    %% Metrics Collection
    PROM -->|Scrapes Metrics| NODE
    PROM -->|Probes Uptime| BLACK
    BLACK -->|HTTP Probe| PIH
    BLACK -->|HTTP Probe| HOME
    
    %% Visualization
    GRAF -->|SQL/PromQL| PROM

    %% Persistence
    GRAF -.-> VOL
    PROM -.-> VOL
    PORT -.-> VOL

    %% Styling
    style NPM fill:#2ecc71,stroke:#fff,color:#fff
    style PROM fill:#e67e22,stroke:#fff,color:#fff
    style GRAF fill:#f1c40f,stroke:#fff,color:#000
    style Docker_Host fill:#f9f9f9,stroke:#333,stroke-dasharray: 5 5
