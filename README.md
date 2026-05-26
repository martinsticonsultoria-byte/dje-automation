
# Automação de comunicação DJE — Monitoramento do Domicílio Judicial Eletrônico (DJE)

<div align="center">

![n8n](https://img.shields.io/badge/n8n-Workflow-EA4B71?style=flat-square&logo=n8n)
![CNJ](https://img.shields.io/badge/API-CNJ%20Oficial-1A3A5C?style=flat-square)
![OAuth2](https://img.shields.io/badge/Auth-OAuth2-43A047?style=flat-square)
![Google Sheets](https://img.shields.io/badge/Storage-Google%20Sheets-34A853?style=flat-square&logo=googlesheets)
![Status](https://img.shields.io/badge/Status-MVP%20Funcional-brightgreen?style=flat-square)

**Monitoramento automatizado do DJE via APIs oficiais do CNJ**  
*O sistema detecta, registra em banco de dados e geera alerta via e-mail, sobre notificação de intimações judiciais — sem necessidade de acesso manual ao sistema DJE e sem risco de perder prazos judiciais*

</div>

---

## O problema: 

Com a obrigatoriedade do DJE para empresas (Resoluções CNJ 455/2022 e 569/2024), todas as citações e intimações passaram a ser centralizadas em um único portal digital.

Isso criou um novo risco operacional para escritórios de advocacia e departamentos jurídicos das empresas:

| Risco | Impacto |
|---|---|
| Acesso manual recorrente ao portal | Dependência humana diária |
| Leitura acidental do inteiro teor / ou não leitura | Início automático do prazo processual |
| Falha no acompanhamento | Multa de até **5% do valor da causa** |
| Instabilidades do portal | Janelas de monitoramento perdidas |

**Antes da automação:**
```
Acesso manual → autenticação por certificado digital → verificação individual → planilha manual
```

**Com a automação:**
```
Agendamento → OAuth CNJ → captura automática → deduplicação → alerta por e-mail
```

---

## Como Funciona

<img width="837" height="251" alt="image" src="https://github.com/user-attachments/assets/f0931588-b031-4df2-bcbd-778ef7761f49" />

<img width="584" height="178" alt="image" src="https://github.com/user-attachments/assets/602ae3b5-6675-464d-a23f-2e8daaec6e34" />
<img width="707" height="328" alt="image" src="https://github.com/user-attachments/assets/dee2dc44-a9df-4496-946c-482c3fcf8f45" />


O workflow foi desenvolvido integralmente em n8n e executa as seguintes etapas:

```
Autenticação OAuth (SSO PJe)
        ↓
Recuperação do Tenant ID
        ↓
Consulta às Comunicações DJE
        ↓
Normalização e Enriquecimento dos Dados
        ↓
Verificação de Idempotência
        ↓
Persistência em Google Sheets
        ↓
Geração de Relatório HTML
        ↓
Envio Automatizado por E-mail
```

### Detalhe de cada etapa

**1. Autenticação OAuth**  
Autenticação automática no SSO do PJe via fluxo `client_credentials`, sem interação manual.

**2. Recuperação do Tenant**  
Consulta ao endpoint `/eu` para identificar o `tenantId` do cliente autenticado.

**3. Captura de Comunicações**  
Acesso ao endpoint `/api/v1/comunicacoes` da API oficial do CNJ para leitura de todas as intimações pendentes.

**4. Idempotência**  
Cada comunicação recebe uma chave única composta por `tenantId + numeroComunicacao`, garantindo que nenhum alerta seja disparado em duplicidade.

**5. Persistência auditável**  
Todos os registros são gravados em Google Sheets com data/hora de detecção, criando um histórico rastreável.

**6. Alerta por e-mail**  
Relatório HTML responsivo com número do processo, assunto, tipo da ação e prazo de ciência, enviado automaticamente via Gmail API.

---

## Diferenciais Técnicos

Diferente de soluções baseadas em scraping ou leitura de Diário Oficial:

- **Integração oficial via API CNJ** — sem automação de browser, sem risco de bloqueio
- **OAuth2 com client credentials** — autenticação segura e renovável automaticamente
- **Arquitetura auditável** — cada comunicação registrada com timestamp e rastreabilidade
- **Idempotência nativa** — zero alertas duplicados por execução
---

## Stack Técnica

| Camada | Tecnologia |
|---|---|
| Orquestração | n8n |
| Autenticação | OAuth2 Client Credentials |
| APIs | CNJ / PJe (STG/HML → PRD) |
| Persistência | Google Sheets |
| Notificação | Gmail API |
| Lógica customizada | JavaScript (Function nodes) |

---

## Estrutura do Repositório

```
automacao-dje/
├── workflow/
│   └── PDPJ-V1_RC_n8n.json       # Workflow importável no n8n
├── docs/
│   └── images/                    # Screenshots e diagramas
└── README.md
---

## Status e Roadmap

### MVP Atual — Funcional ✅

- [x] Autenticação OAuth automática
- [x] Captura de comunicações via API oficial
- [x] Deduplicação por chave composta
- [x] Persistência em Google Sheets
- [x] Geração e envio de relatório por e-mail

### Próximas Fases

**Fase 2 — Robustez Operacional**

**Fase 3 — Plataforma multi-funcional e escalável**
---

## Público-Alvo

**Escritórios de Advocacia**  
Alto volume processual com necessidade de monitoramento contínuo e redução de risco operacional.

**Jurídicos Corporativos**  
Empresas com obrigação de uso do DJE, múltiplos CNPJs e exigências de compliance.

**Legaltechs**  
Plataformas que precisam de integração oficial com o ecossistema CNJ via API.

---

## Segurança

O arquivo JSON do workflow foi desenvolvido para ambiente de homologação (STG/HML). Para uso em produção:

- Externalizar credentials para variáveis de ambiente do n8n
- Implementar vault seguro para o segredo OAuth
- Configurar autenticação mTLS completa com certificado digital A1
- Habilitar logs de auditoria por execução

---

## Autor
```
<div align="center">
  <sub>
    Desenvolvido por
    <a href="https://www.linkedin.com/in/eduardo-marafiga-9b2ab58a/">
      Eduardo Martins
    </a>
  </sub>
</div>

=======
# dje-automation
Monitoramento automatizado do Domicílio Judicial Eletrônico via APIs oficiais do CNJ. Detecta, registra e notifica intimações judiciais via n8n, OAuth2, Google Sheets e Gmail — sem acesso manual, sem risco de prazo perdido.

