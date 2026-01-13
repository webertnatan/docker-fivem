# 🚀 GitOps FiveM com Jenkins + Docker Compose

Este projeto implementa um **fluxo GitOps** para **deploy automático de um servidor FiveM**, utilizando **Jenkins**, **Docker Compose** e **Webhooks Git**.

Sempre que houver um **push na branch `master`**, o Jenkins é notificado via webhook, executa o pipeline e realiza o deploy automaticamente no servidor.

---

## 🧱 Arquitetura

```text
┌──────────────┐
│   GitHub     │
│  (Repo Git)  │
└─────┬────────┘
      │ push (master)
┌─────▼────────┐
│   Webhook    │
└─────┬────────┘
┌─────▼────────┐
│   Jenkins    │  CI/CD
│ (Controller) │
└─────┬────────┘
┌─────▼────────┐
│ Jenkins Agent│  (Host)
│  Docker CLI  │
└─────┬────────┘
┌─────▼────────┐
│ Docker       │
│ Compose      │
└─────┬────────┘
┌─────▼────────┐
│ FiveM + MySQL│
└──────────────┘
```

---

## 📂 Estrutura do Projeto

```bash
/fivem
├── docker-compose.yaml
├── .env
├── apache/
├── fxserver/
├── resources/
├── start/
└── Jenkinsfile
```

---

## 🔐 Variáveis de Ambiente (.env)

O arquivo `.env` é utilizado pelo Docker Compose e **não deve ser versionado**.

Exemplo:

```env
steamKey=XXXXXXX
licenseKey=YYYYYYY
MYSQL_ROOT_PASSWORD=strongpassword
MYSQL_DATABASE=fivem
MYSQL_USER=fivem
MYSQL_PASSWORD=fivem123
```

---

## ⚙️ Jenkins Agent (Host)

O Jenkins **não executa Docker dentro do container**, ele utiliza:

* Jenkins Controller (Docker)
* Jenkins Agent rodando diretamente no host

Processo do agent:

```bash
/usr/bin/java -jar /opt/ci/jenkins/agent/agent.jar \
  -url http://JENKINS_URL \
  -secret ******** \
  -name Fivem \
  -workDir /workspace
```

📌 O workspace real do deploy é:

```
/fivem
```

---

## 📜 Jenkinsfile (Resumo do Fluxo)

O pipeline executa:

1️⃣ Para containers antigos
2️⃣ Pull da imagem no Harbor
3️⃣ Sobe banco de dados (MySQL)
4️⃣ Sobe Apache + FiveM

Fluxo resumido:

```groovy
pipeline {
  agent { label 'Fivem' }

  stages {
    stage('Preparar host') {
      steps {
        sh 'docker compose -f /fivem/docker-compose.yaml down'
      }
    }

    stage('Pull da imagem') {
      steps {
        sh 'docker pull 192.168.0.104:80/fivem/fivem-server:latest'
      }
    }

    stage('Deploy MySQL') {
      steps {
        sh 'docker compose -f /fivem/docker-compose.yaml up -d mysql'
      }
    }

    stage('Deploy Apache e FiveM') {
      steps {
        sh 'docker compose -f /fivem/docker-compose.yaml up -d apache fivem'
      }
    }
  }
}
```

---

## 🔔 Webhook Git (GitOps)

### URL do Webhook

```text
http://JENKINS_IP:PORT/github-webhook/
```

### Configurações

* Content type: `application/json`
* Trigger: `Push events`
* SSL verification:

  * ❌ Disable (HTTP / IP)
  * ✅ Enable (HTTPS com certificado válido)

---

## ✅ Como validar o GitOps

1️⃣ Faça uma alteração no repositório
2️⃣ Commit + push para `master`
3️⃣ Verifique:

* Webhook → `200 OK`
* Jenkins Job iniciado automaticamente

---

## 🧪 Comandos Úteis

```bash
# Ver containers
 docker ps

# Logs do FiveM
 docker compose -f /fivem/docker-compose.yaml logs -f fivem

# Logs do MySQL
 docker compose -f /fivem/docker-compose.yaml logs -f mysql
```

---

## 🛡️ Boas Práticas GitOps

✔ Jenkinsfile versionado
✔ Deploy somente via Git
✔ Sem acesso manual ao servidor
✔ `.env` fora do repositório
✔ Agent separado do Controller

---

## 📌 Próximos Passos

* HTTPS no Jenkins
* Branch protection (`master`)
* Pipeline com rollback
* Healthcheck pós-deploy
* Monitoramento (Prometheus / Grafana)

---

🔥 **Git é a única fonte da verdade.**

Qualquer mudança no servidor deve vir do repositório, isso.
