# Hiper Chat Local

## Arquitetura do Sistema (AWS EC2 t2.medium + ALB + Disaster Recovery)

```mermaid
flowchart TB
    Users["Usuários Web<br/>(HTTP / WebSockets)"] --> ALB["Application Load Balancer (ALB)<br/>Multi-AZ | Health Check: /health<br/>Idle Timeout: 120s–300s"]

    subgraph VPC ["VPC AWS - Duas Instâncias t2.medium (30 GB EBS cada)"]
        subgraph AZ1 ["Availability Zone A"]
            EC2_1["EC2 #1 - t2.medium (Primária)<br/>• chat-app (:3000)<br/>• kafka + zookeeper + kafka-exporter (:9308)<br/>• prometheus (:9090) + grafana (:3001)<br/>• PostgreSQL Ativo (:5432)"]
        end

        subgraph AZ2 ["Availability Zone B"]
            EC2_2["EC2 #2 - t2.medium (Secundária)<br/>• chat-app (:3000)<br/>• kafka + zookeeper + kafka-exporter (:9308)<br/>• prometheus (:9090) + grafana (:3001)<br/>• PostgreSQL Standby / Failover (:5432)"]
        end
    end

    ALB -->|":3000"| EC2_1
    ALB -->|":3000"| EC2_2
    EC2_2 -->|"DATABASE_URL via IP Privado (:5432)"| EC2_1
    EC2_2 -.->|"Failover / Contingência em caso de queda da EC2 #1"| EC2_2
```

## Como Executar

### Execução Local
1. Pare e remova os containers antigos:
   ```bash
   docker compose down
   ```
2. Suba a arquitetura completa:
   ```bash
   docker compose up --build -d
   ```

### Execução na AWS (Duas Instâncias EC2 `t2.medium` com 30 GB EBS + ALB)
1. **EC2 #1 (PostgreSQL Primário):**
   * Copie `.env.example` para `.env` e configure `INSTANCE_NAME=ec2-1` e `DATABASE_URL=postgres://chatuser:chatpassword@postgres:5432/chatdb`.
   * No Security Group da EC2 #1, libere a porta `5432` apenas para o IP privado da EC2 #2.
   * Suba os containers: `docker compose up --build -d`.
2. **EC2 #2 (Réplica / Failover):**
   * Copie `.env.example` para `.env` e configure `INSTANCE_NAME=ec2-2` e `DATABASE_URL=postgres://chatuser:chatpassword@<IP_PRIVADO_EC2_1>:5432/chatdb`.
   * Suba os containers: `docker compose up --build -d`.
3. **Application Load Balancer (ALB):**
   * Crie um Target Group na porta `3000` com Health Check em `/health` registrando as duas instâncias EC2.
   * Associe o Target Group a um ALB Internet-facing em duas Availability Zones e ajuste o *Idle timeout* (120s–300s) para WebSockets.
4. **Disaster Recovery (DR):**
   * Em caso de falha na EC2 #1, altere `DATABASE_URL` na EC2 #2 para `postgres://chatuser:chatpassword@postgres:5432/chatdb` e execute `docker compose up -d chat-app`.

## URLs e Acessos

- **Chat Web:** `http://<DNS-DO-ALB>` ou `http://localhost:3000`
- **Health Check (ALB):** `http://<DNS-DO-ALB>/health`
- **API de Logins Registrados (PostgreSQL):** `http://<DNS-DO-ALB>/api/logins` ou `http://localhost:3000/api/logins`
- **Grafana Dashboard:** `http://<IP-EC2>:3001` ou `http://localhost:3001` (Usuário: `admin` | Senha: `admin`)
- **Prometheus:** `http://<IP-EC2>:9090` ou `http://localhost:9090`
- **PostgreSQL:** `localhost:5432` (Database: `chatdb` | Usuário: `chatuser` | Senha: `chatpassword`)

## Matriz RACI da Equipe

| Atividade | Cristiano | Gabrieli | Nathan | Patric |
|:---:|:---:|:---:|:---:|:---:|
| Desenvolvimento da aplicação | A/R | I | I | I |
| Configuração do Docker | C | I | A/R | C |
| Implementação do Terraform (IaC) | I | C | A/R | C |
| Deploy na nuvem | C | I | A/R | C |
| Implementação de mensageria ou serverless | R | I | C | A |
| Configuração de logs e métricas | C | I | C | A/R |
| Criação do dashboard | I | C | C | A/R |
| Testes de funcionamento e integração | R | A | C | C |
| Testes de disponibilidade e escalabilidade | C | I | A/R | R |
| README e documentação técnica | C | A/R | C | C |
| Registro de logs, eventos e evidências | I | A | C | R |
| Preparação dos slides | C | A/R | C | C |
| Apresentação e revisão final | R | A | R | R |
