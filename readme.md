# 📊 Zabbix & Grafana — Distributed Monitoring Stack

> Stack completa de observabilidade distribuída com Zabbix, 
> Grafana e Zabbix Proxy, orquestrada via Docker Compose.

**Stack:** Zabbix 7.0 · Grafana · Docker · MySQL · SQLite3

---

## 🎯 Contexto

Na minha experiência administrando ambientes corporativos, 
o monitoramento distribuído sempre foi 
um desafio real — coletar métricas de redes segmentadas 
sem sobrecarregar o servidor central. Este lab simula 
exatamente esse cenário, aplicando conceitos de 
observabilidade moderna com as ferramentas mais usadas 
no mercado.

---

## 📸 Dashboard em Ação

Dashboard com Panel Repeat — CPU e Memória de múltiplos
hosts comparados em tempo real via variável `$host`:

![Grafana Dashboard](docs/dashboard.jpg)

---

## 🏗️ Arquitetura
```
┌─────────────────────────────────────────┐
│           REDE PRINCIPAL                │
│                                         │
│  ┌──────────────┐    ┌───────────────┐  │
│  │ Zabbix Server│◄───│    Grafana    │  │
│  │   (MySQL)    │    │  (Dashboard)  │  │
│  └──────┬───────┘    └───────────────┘  │
│         │ via Proxy Protocol            │
│  ┌──────▼───────┐                       │
│  │ Zabbix Proxy │                       │
│  │  (SQLite3)   │                       │
│  └──────┬───────┘                       │
│         │                               │
│  ┌──────▼───────┐                       │
│  │ Zabbix Agent2│                       │
│  │  (Containers)│                       │
│  └──────────────┘                       │
└─────────────────────────────────────────┘
```

---

## 🚀 Funcionalidades Implementadas

**Monitoramento Distribuído**
Zabbix Proxy em modo ativo com SQLite3 — simula coleta 
em redes isoladas (cenário matriz/filial) com resiliência 
e baixa latência.

**LLD — Low-Level Discovery**
Descoberta automática de interfaces de rede e containers 
Docker ativos via Zabbix Agent 2.

**Alertas e Notificações**
Trigger Actions configuradas com fluxo de notificação 
para administradores.

**Dashboards Dinâmicos no Grafana**
- Variables `$host` — dashboards que se adaptam ao 
  servidor selecionado
- Panel Repeat — comparação automática de performance 
  entre múltiplos hosts
- Métricas em tempo real: CPU, Memória e status de 
  containers Docker

---

## 🛠️ Tech Stack

| Componente | Tecnologia |
|:---|:---|
| Orquestração | Docker & Docker Compose |
| Monitoramento | Zabbix 7.0 |
| Proxy | Zabbix Proxy (Active/SQLite3) |
| Coleta | Zabbix Agent 2 |
| Visualização | Grafana |
| Banco (Server) | MySQL |
| Banco (Proxy) | SQLite3 |

---

## 🚦 Como Rodar
```bash
# 1. Clonar o repositório
git clone https://github.com/marioedvianna/lab-zabbix-grafana.git
cd lab-zabbix-grafana

# 2. Copiar e configurar as variáveis de ambiente
cp .env.example .env
# Edite o .env com suas senhas

# 3. Subir a stack
docker-compose up -d

# 4. Acessar os serviços
# Zabbix:  http://localhost:8080  (Admin / zabbix)
# Grafana: http://localhost:3000  (admin / admin)
```

---

## ⚠️ Observações

- **Credenciais:** copie `.env.example` para `.env` e 
  defina suas senhas antes de subir a stack.
- **Grafana:** dashboards persistem via volume Docker 
  — não se perdem ao recriar os containers.
- **Zabbix:** após subir a stack, adicione os hosts 
  manualmente na interface web apontando para 
  `linux-host1` e `linux-host2`.

---

## 📁 Estrutura do Repositório
```
lab-zabbix-grafana/
├── docker-compose.yml       # Orquestração da stack
├── .env.example             # Variáveis de ambiente (modelo)
├── .gitignore               # Credenciais bloqueadas
├── docs/
│   └── dashboard.jpg        # Screenshot do dashboard
└── README.md
```

---

## 👤 Autor

**Mario Vianna**
Analista de Infraestrutura | Suporte N2/N3
[LinkedIn](https://linkedin.com/in/mario-vianna) · 
[GitHub](https://github.com/marioedvianna)
```