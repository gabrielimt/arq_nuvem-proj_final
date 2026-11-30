# Passo a Passo: Configuração do Application Load Balancer (ALB)

Este guia detalha como configurar um **Application Load Balancer (ALB)** na AWS para distribuir o tráfego HTTP e **WebSockets (Socket.io)** entre duas instâncias EC2 `t2.medium` (30 GB EBS cada), utilizando o endpoint `/health` e mantendo o PostgreSQL centralizado na EC2 #1 com contingência na EC2 #2.

---

## 1. Ajuste Prévio nos Security Groups

Antes de criar o ALB, configure os Security Groups na mesma VPC das instâncias:

### Security Group do ALB (`sg-chat-alb`)
* **Inbound rules:**
  * `HTTP` (porta `80`) com origem `0.0.0.0/0` (ou `HTTPS` na porta `443` caso utilize certificado no ACM).
* **Outbound rules:**
  * `All traffic` (ou `TCP` porta `3000` para o Security Group das instâncias EC2).

### Security Group das Instâncias EC2 (`sg-chat-ec2`)
* **Inbound rules:**
  * `TCP` porta `3000` com origem no Security Group **`sg-chat-alb`** (garantindo que o acesso externo passe pelo load balancer).
  * `SSH` (porta `22`) restrito ao seu IP para administração.
  * **Apenas na EC2 #1 (PostgreSQL Primário):** `TCP` porta `5432` com origem no **IP privado da EC2 #2** (ou no próprio `sg-chat-ec2`).

---

## 2. Criar o Target Group (Porta `3000` + `/health`)

1. No Console da AWS, acesse **EC2 > Target groups** e clique em **Create target group**.
2. Em **Basic configuration**:
   * **Choose a target type:** `Instances`
   * **Target group name:** `tg-hiper-chat-3000`
   * **Protocol : port:** `HTTP` e porta `3000`
   * **VPC:** selecione a **mesma VPC** das duas instâncias `t2.medium`
3. Em **Health checks**:
   * **Health check protocol:** `HTTP`
   * **Health check path:** `/health`
   * **Advanced health check settings** (recomendado para testes/ambiente acadêmico):
     * **Healthy threshold:** `2`
     * **Unhealthy threshold:** `3`
     * **Timeout:** `5` segundos
     * **Interval:** `15` segundos
     * **Success codes:** `200`
4. Clique em **Next**, selecione a **EC2 #1** e a **EC2 #2**, clique em **Include as pending below** e depois em **Create target group**.

---

## 3. Criar o Application Load Balancer (ALB)

1. Acesse **EC2 > Load balancers** e clique em **Create load balancer**.
2. Em **Application Load Balancer**, clique em **Create**.
3. Em **Basic configuration**:
   * **Load balancer name:** `alb-hiper-chat`
   * **Scheme:** `Internet-facing`
   * **IP address type:** `IPv4`
4. Em **Network mapping**:
   * Selecione a **mesma VPC** das instâncias.
   * Marque **ao menos duas Availability Zones** (incluindo as AZs da EC2 #1 e da EC2 #2) e escolha uma subnet pública por AZ.
5. Em **Security groups**:
   * Remova o grupo padrão (se selecionado) e marque **`sg-chat-alb`**.
6. Em **Listeners and routing**:
   * **Listener:** `HTTP : 80`
   * **Default action:** **Forward to** > `tg-hiper-chat-3000`
7. Clique em **Create load balancer** e aguarde o status mudar de *Provisioning* para **Active**.

---

## 4. Ajustar o Idle Timeout para WebSockets (Socket.io)

Como conexões WebSocket permanecem abertas por períodos maiores que requisições HTTP comuns, aumente o *Idle timeout* do ALB:

1. Selecione `alb-hiper-chat` em **Load balancers** e abra a aba **Attributes**.
2. Clique em **Edit**.
3. Em **Idle timeout**, altere de `60` para **`120`** ou **`300`** segundos.
4. *(Opcional)* Se desejar manter o mesmo cliente direcionado preferencialmente à mesma instância durante a sessão, acesse **Target groups > `tg-hiper-chat-3000` > Attributes > Stickiness** e habilite *Load balancer generated cookie*.
5. Clique em **Save changes**.

---

## 5. Validação e Teste de Failover

* **Status dos alvos:** vá em **Target groups > `tg-hiper-chat-3000` > Targets** e verifique se **EC2 #1** e **EC2 #2** estão como **`Healthy`**.
* **Endpoints pelo DNS do ALB:** utilize o **DNS name** do load balancer para testar:
  * `http://<DNS-DO-ALB>` — interface do chat.
  * `http://<DNS-DO-ALB>/health` — resposta `200 OK` com o nome da instância que atendeu a requisição.
  * `http://<DNS-DO-ALB>/api/logins` — consulta aos logins registrados no PostgreSQL, exibindo `instance_name` (`ec2-1` ou `ec2-2`).
* **Simulação de Disaster Recovery (DR):**
  1. Interrompa o `chat-app` (ou simule falha) na **EC2 #1** e valide que o ALB continua roteando requisições para a **EC2 #2**.
  2. Caso o PostgreSQL da EC2 #1 fique indisponível, atualize no `.env` da **EC2 #2** a variável `DATABASE_URL` para `postgres://chatuser:chatpassword@postgres:5432/chatdb` e rode `docker compose up -d chat-app` para assumir o banco local.