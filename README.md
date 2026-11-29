<div align="center">

<img src="https://img.shields.io/badge/OFICINA%20PRO-SaaS%20ERP%20%26%20FISCAL-2563EB?style=for-the-badge&logo=car&logoColor=white" alt="Oficina Pro Banner" />

# 🚗 Oficina Pro — Plataforma SaaS de Gestão Automotiva & Emissão Fiscal

**ERP Multi-Tenant completo para oficinas mecânicas e centros automotivos.**  
Do check-in com fotos no pátio Kanban até a aprovação via WhatsApp, emissão de NF-e/NFC-e/NFS-e e cobrança recorrente automatizada.

<p align="center">
  <a href="https://oficina.alexsoares.tech/" target="_blank">
    <img src="https://img.shields.io/badge/Acessar_Sistema-oficina.alexsoares.tech-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Acessar Sistema" />
  </a>
  <a href="#-instalação-e-execução-local">
    <img src="https://img.shields.io/badge/Docs-Instalação_Local-0F172A?style=for-the-badge&logo=bookstack&logoColor=white" alt="Instalação Local" />
  </a>
  <a href="#-deploy-em-produção-vps-ubuntu--nginx--pm2">
    <img src="https://img.shields.io/badge/Deploy-VPS_Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Deploy VPS" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/Prisma_ORM-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Asaas_API-v3-0030B9?style=flat-square" alt="Asaas API v3" />
  <img src="https://img.shields.io/badge/DevNota-v2_Fiscal-16A34A?style=flat-square" alt="DevNota v2" />
</p>

[Sobre](#-sobre-o-projeto) •
[Funcionalidades](#-principais-funcionalidades) •
[Arquitetura](#-arquitetura-do-sistema) •
[Stack](#-stack-tecnológica) •
[Instalação](#-instalação-e-execução-local) •
[Deploy VPS](#-deploy-em-produção-vps-ubuntu--nginx--pm2) •
[Autor](#-autor)

</div>

---

## 📋 Sobre o Projeto

O **Oficina Pro** nasceu para eliminar planilhas soltas, orçamentos informais e a burocracia fiscal no dia a dia das oficinas mecânicas. Projetado desde a base como um **SaaS Multi-Tenant**, o sistema isola completamente os dados de cada oficina enquanto oferece uma operação integrada ponta a ponta:

- **Operação Visual em Tempo Real:** Controle completo do pátio em formato Kanban, com rastreamento de placa, atribuição de mecânicos e anexos de fotos/vídeos de vistoria.
- **Transparência com o Cliente:** Link exclusivo de acompanhamento (`/acompanhamento/:token`) enviado em 1 clique pelo WhatsApp, aumentando a taxa de aprovação de orçamentos.
- **Motor Fiscal Nativo (DevNota v2):** Emissão independente de **NF-e**, **NFC-e**, **NFS-e** e **Notas de Devolução**, além de entrada automática de estoque via XML de compra e exportação em lote (ZIP) para contadores.
- **Monetização & Governança SaaS (Asaas v3):** Gestão autônoma de assinaturas com período de teste de 30 dias, checkout transparente (PIX com QR Code dinâmico, Cartão em até 12x e Boleto), cotas mensais de notas fiscais, limites de usuários e painel exclusivo do Super Admin (`/console`).

---

## ✨ Principais Funcionalidades

### 🔧 Operação & Pátio da Oficina
| Módulo | Recursos Principais |
| :--- | :--- |
| **Pátio Kanban (Tempo Real)** | Fluxo visual em 5 etapas (*Entrada*, *Diagnóstico*, *Aguard. Aprovação*, *Em Reparação* e *Pronto*), busca automática por placa, filtros por status/mecânico e aba unificada de **Histórico & Finalizados**. |
| **Check-in com Vistoria** | Registro de quilometragem, nível de combustível, relato do cliente e upload de até 10 fotos/vídeos de avarias direto na entrada do veículo. |
| **Orçamentos & PDF** | Montagem rápida de peças e mão de obra, geração de PDF profissional da Ordem de Serviço em 1 clique e modal pós-finalização com atalho direto para emissão fiscal. |
| **Portal do Cliente** | Página pública responsiva via token seguro para o proprietário acompanhar etapas, fotos técnicas e valores sem precisar criar conta. |

### 🧾 Módulo Fiscal Completo (DevNota v2)
- Emissão independente por Ordem de Serviço: **NF-e** (peças), **NFC-e** (consumidor) e **NFS-e** (mão de obra/serviços).
- **Pré-visualização (Pré-DANFE)** antes da transmissão oficial à SEFAZ.
- **Devolução de Compras** vinculada a fornecedores.
- **Importação de XML de Entrada (NF-e de Compra)** com cadastro/atualização automática de peças, NCM, CFOP, CSOSN e saldo em estoque.
- **Central Fiscal** com consulta de status via webhook e **exportação mensal em ZIP** (XMLs + PDFs) pronta para envio à contabilidade.

### 👥 CRM, Estoque & Financeiro
- **Prontuário Automotivo (CRM):** Histórico completo de OS por cliente/placa, galeria consolidada de fotos/vídeos, consulta automática de **CEP + Código IBGE (ViaCEP)**, indicador de prontidão para NF-e, alertas automáticos de **revisão preventiva (+6 meses / +10.000 km)** com disparo via WhatsApp e importação/exportação em Excel (`.xlsx`).
- **Estoque, Serviços & Fornecedores:** Controle de estoque mínimo, margem de lucro automática, tributação por peça (`NCM`, `CEST`, `CFOP`, `CSOSN`), ranking de fornecedores e **Monitor de Peças Defeituosas / Garantias** com cálculo de prejuízo.
- **Financeiro:** Baixa de pagamentos vinculada ao fechamento da OS, fluxo de caixa e proteção contra entrega sem acerto financeiro.

### 💳 Assinaturas SaaS & Painel Master (Asaas v3)
- **Checkout Transparente:** Pagamentos via **PIX** (QR Code base64 + Copia e Cola + polling automático de confirmação + fallback oficial `/billingInfo`), **Cartão de Crédito** (1x no mensal ou até 12x no anual) e **Boleto Bancário**.
- **Motor de Travas SaaS (`SubscriptionLockInterceptor`):**
  - Período **Trial de 30 dias** com gestão liberada e emissão fiscal reservada aos planos fiscais.
  - Controle automático de **cota mensal de notas fiscais** e **limite de usuários ativos** por plano.
  - **Banner contextual** (`SubscriptionBanner`) com avisos de vencimento, atraso e uso de cota ($\ge 80\%$).
  - **Paywall pós-expiração** que redireciona o administrador direto para regularização em `/admin/assinatura` sem perda de dados.
- **Console Super Admin (`/console`):** Gestão dinâmica de planos/preços, visualização de oficinas e leads, extensão de trial e auditoria de faturas.

---

## 🏗 Arquitetura do Sistema

```mermaid
flowchart LR
    subgraph Client["🌐 Frontend (React + Vite + Tailwind)"]
        LP["Landing Page / Portal Cliente"]
        APP["Painel Oficina (Lazy Routes)"]
        SA["Console Super Admin (/console)"]
    end

    subgraph Infra["☁️ VPS Ubuntu"]
        NGX["Nginx Reverse Proxy\nHTTPS + Timeout 90s"]
        API["NestJS API (PM2)\nGuards + SubscriptionLock"]
        DB[("PostgreSQL\nPrisma ORM")]
    end

    subgraph External["🔌 Integrações Externas"]
        ASAAS["Asaas API v3\nPIX / Cartão / Boleto"]
        DEVNOTA["DevNota API v2\nNF-e / NFC-e / NFS-e"]
        VIACEP["ViaCEP\nEndereço + IBGE"]
        WPP["WhatsApp\nLinks & Recall"]
    end

    Client -->|HTTPS| NGX
    NGX -->|/api/*| API
    NGX -->|Static dist/| Client
    API <--> DB
    API <-->|Checkout + Webhooks| ASAAS
    API <-->|Emissão + Callback| DEVNOTA
    Client -->|Consulta CEP| VIACEP
    Client -->|Deep Link| WPP
```

### 🔒 Controle de Acesso (RBAC Multi-Tenant)

| Perfil (`Role`) | Escopo de Acesso |
| :--- | :--- |
| **`SUPER_ADMIN`** | Acesso exclusivo ao `/console`: gestão de planos, oficinas (tenants), extensões de trial e monitoramento global de faturas. |
| **`ADMIN`** | Controle total da oficina: pátio, equipe/permissões, financeiro, estoque, emissão fiscal, configurações e gestão da assinatura (`/admin/assinatura`). |
| **`RECEPTIONIST`** | Atendimento, check-in, CRM de clientes, orçamentos e acompanhamento conforme permissões atribuídas pelo administrador. |
| **`MECHANIC`** | Quadro operacional focado nas próprias OS, diagnósticos técnicos, mídias e aba *Meus Serviços Realizados*. |

---

## 🛠 Stack Tecnológica

| Camada | Tecnologias |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite 8 (Code-Splitting com `React.lazy` & `Suspense`), Tailwind CSS, React Router, Lucide Icons, SheetJS (`xlsx`), React Portals |
| **Backend** | NestJS, TypeScript, Prisma ORM, JWT Authentication, Axios, Interceptors & Guards customizados |
| **Banco de Dados** | PostgreSQL (Multi-tenant isolado por `workshopId`) |
| **Integrações** | Asaas API v3 (Pagamentos & Assinaturas), DevNota API v2 (Documentos Fiscais), ViaCEP |
| **Infraestrutura** | Ubuntu VPS, Nginx (Reverse Proxy + SSL/Certbot), PM2 Process Manager |
| **UX & Responsividade** | Layout híbrido adaptativo (*Cards* sem scroll lateral em telas `< xl` / *Tabelas* completas em desktop largo) |

---

## 📁 Estrutura do Monorepo

```text
Oficina/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma              # Modelagem multi-tenant (OS, Fiscal, Billing, Estoque, CRM)
│   │   ├── migrations/                # Histórico versionado de migrations
│   │   └── seed-billing.ts            # Seed dos planos SaaS, Super Admin e vínculo de Trial
│   └── src/
│       ├── main.ts                    # Bootstrap NestJS + CORS + Porta configurável
│       └── modules/
│           ├── auth/                  # Autenticação JWT, login de oficina e sys-auth (/console)
│           ├── billing/               # AsaasApiService, BillingService, Webhooks e Locks SaaS
│           ├── catalog/               # Peças, Serviços, Estoque, Fornecedores e Defeitos
│           ├── customers/             # CRM, Veículos, Prontuário e Alertas de Revisão
│           ├── fiscal/                # Integração DevNota v2, XML de entrada e ZIP contador
│           ├── service-orders/        # Kanban, Check-in, Orçamentos, Mídias e Portal Público
│           └── settings/              # Dados da oficina e certificado/configurações fiscais
│
└── frontend/
    ├── src/
    │   ├── App.tsx                    # Roteamento com React.lazy, ProtectedLayout e Paywall
    │   ├── components/                # Modais (Orçamento, Fiscal, XML, Baixa), Banner e Header
    │   ├── contexts/                  # AuthContext, SubscriptionContext e ToastContext
    │   ├── utils/                     # Gerador de PDF da OS e máscaras de entrada
    │   └── pages/
    │       ├── LandingPage.tsx        # Página comercial pública
    │       ├── admin/                 # Kanban, Clientes, Estoque, Financeiro, Fiscal e Assinatura
    │       ├── mechanic/              # Visão operacional do mecânico
    │       ├── client-portal/         # Acompanhamento público por token
    │       └── super-admin/           # Console Master (/console)
    └── vite.config.ts
```

---

## 🚀 Instalação e Execução Local

### Pré-requisitos
- **Node.js** `v20+`
- **pnpm** ou **npm**
- **PostgreSQL** `v14+`
- Contas de teste (Sandbox) na **Asaas** e **DevNota** (para testar pagamentos e emissão fiscal)

### 1. Clonar o repositório
```bash
git clone https://github.com/AlexJSMartins/Oficina.git
cd Oficina
```

### 2. Configurar variáveis de ambiente

<details>
<summary><strong>📄 Exemplo de <code>backend/.env</code> (clique para expandir)</strong></summary>

```env
# Servidor e Banco de Dados
PORT=3001
DATABASE_URL="postgresql://usuario:senha@localhost:5432/oficina_db?schema=public"
JWT_SECRET="sua_chave_jwt_segura_aqui"

# Integração Fiscal (DevNota v2)
DEVNOTA_API_KEY="seu_token_devnota"
DEVNOTA_BASE_URL="https://api.devnota.com.br"
DEVNOTA_ENVIRONMENT="sandbox"
DEVNOTA_CALLBACK_URL="https://seu-dominio-ou-ngrok/api/fiscal/webhook"

# SaaS / Super Admin (/console) e Comercial
SUPER_ADMIN_EMAIL="admin@oficinapro.com"
SUPER_ADMIN_PASSWORD="SuaSenhaForte@2026"
COMMERCIAL_WHATSAPP="5517999999999"

# Gateway de Pagamentos (Asaas v3)
# Sandbox: https://api-sandbox.asaas.com/v3 | Produção: https://api.asaas.com/v3
ASAAS_BASE_URL="https://api-sandbox.asaas.com/v3"
ASAAS_API_KEY="$aact_hmlg_sua_chave_asaas_aqui"
ASAAS_WEBHOOK_TOKEN="seu_token_secreto_webhook_asaas"
```

</details>

<details>
<summary><strong>📄 Exemplo de <code>frontend/.env</code> (clique para expandir)</strong></summary>

```env
VITE_API_URL="http://localhost:3001"
```

</details>

> [!IMPORTANT]
> Nunca versione arquivos `.env` no Git. Certifique-se de manter credenciais sensíveis (`ASAAS_API_KEY`, `DEVNOTA_API_KEY`, `JWT_SECRET`) exclusivamente no backend.

### 3. Subir o Backend (NestJS + Prisma)
```bash
cd backend
pnpm install
npx prisma generate
npx prisma migrate dev
npx ts-node prisma/seed-billing.ts
pnpm run start:dev
```

### 4. Subir o Frontend (React + Vite)
Em outro terminal:
```bash
cd frontend
pnpm install
pnpm run dev
```

A aplicação estará disponível em `http://localhost:5173` (Frontend) e `http://localhost:3001` (API).

---

## 🌐 Deploy em Produção (VPS Ubuntu + Nginx + PM2)

### Atualização completa na VPS
```bash
# 1. Puxar a versão mais recente
cd /var/www/oficina/Oficina
git pull origin main

# 2. Atualizar Backend, Migrations e Build
cd /var/www/oficina/Oficina/backend
npm install
npx prisma generate
npx prisma migrate deploy
npx ts-node prisma/seed-billing.ts   # Necessário na 1ª implantação dos planos SaaS
npm run build
pm2 restart oficina-backend --update-env

# 3. Compilar Frontend (servido estaticamente pelo Nginx)
cd /var/www/oficina/Oficina/frontend
npm install
npm run build
```

> [!TIP]
> Se o deploy alterar **apenas arquivos dentro de `frontend/`**, basta rodar `git pull origin main` e `npm run build` na pasta `frontend/` — não é necessário recompilar o backend nem reiniciar o PM2.

### Configuração Recomendada de Nginx & Webhooks

<details>
<summary><strong>⚙️ Snippet Nginx (Timeout de 90s para Checkout & Emissão Fiscal)</strong></summary>

Adicione dentro do bloco `location /api/` no arquivo `/etc/nginx/sites-available/oficina.alexsoares.tech`:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:5000/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;

    # Evita 504 Gateway Timeout em transmissões SEFAZ ou checkout Cartão/PIX
    proxy_connect_timeout 90s;
    proxy_send_timeout 90s;
    proxy_read_timeout 90s;
}
```

Valide e recarregue:
```bash
sudo nginx -t && sudo systemctl reload nginx
```

</details>

---

## 🗺 Roadmap

- [x] Gestão de Pátio Kanban, Check-in com Mídias e Portal Público do Cliente
- [x] CRM Automotivo com Alertas de Revisão e Importação/Exportação Excel
- [x] Módulo Fiscal Independente (NF-e, NFC-e, NFS-e, Devolução e XML de Entrada)
- [x] Assinaturas Recorrentes Asaas (PIX, Cartão e Boleto) + Motor de Travas SaaS
- [x] Otimização de Performance com `React.lazy` e Responsividade Mobile/Tablet
- [ ] Página `/perfil` com autogerenciamento de senha e exclusão/anonimização segura de conta (LGPD)
- [ ] Notificações automatizadas de status via WhatsApp Cloud API

---

## 👨‍💻 Autor & Contato

Desenvolvido por **Alex Soares** — Engenharia de Software & Soluções Full-Stack.

<p align="left">
  <a href="https://alexsoares.tech" target="_blank">
    <img src="https://img.shields.io/badge/Portf%C3%B3lio-alexsoares.tech-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfólio" />
  </a>
  <a href="https://wa.me/5517991093927" target="_blank">
    <img src="https://img.shields.io/badge/WhatsApp-(17)%2099109--3927-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" />
  </a>
  <a href="mailtoalexsoares848@gmail.comm">
    <alexsoares848@gmail.comshields.io/badge/E--mail-Enviar%20E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" />
  </a>
  <a href="https://linkedin.com/in/alexjsmartins" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-alexjsmartins-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/AlexJSMartins" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-AlexJSMartins-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

- **Portfólio:** [alexsoares.tech](https://alexsoares.tech)
- **Telefone / WhatsApp:** [(17) 99109-3927](https://wa.me/5517991093927)
- **E-mail:** [alexsoares848@gmail.com](mailto:alexsoares848@gmail.com)
- **Sistema em Produção:** [oficina.alexsoares.tech](https://oficina.alexsoares.tech/)

---

<div align="center">
  <sub>© 2026 Alex Soares • Todos os direitos reservados.</sub>
</div>