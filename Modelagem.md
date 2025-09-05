## 1. Propósito da Modelagem

Esta seção oferece um **esboço integrador** do sistema, antecipando seu aspecto arquitetural, como os componentes se encaixam e como os requisitos se materializam em **casos de uso, dados, interfaces e processos**. O objetivo é reduzir ambiguidades, orientar decisões de design e facilitar a comunicação entre stakeholders técnicos e não técnicos. &#x20;


## 2. Escopo e Fronteira do Sistema

* **Nome do sistema:** Justiça Simples
* **Fronteira:** serviço de tradução/simplificação jurídica acessível inicialmente via WhatsApp (Evolution API) e, futuramente, PWA/mobile.
* **Atores externos:** Usuário final (cidadão), Defensoria/ONG parceira (operador institucional), Provedores de OCR/TTS/LLM, Portais/Jurisdições (TJs/TRTs/INSS), Plataforma WhatsApp (Evolution API), Serviço de armazenamento seguro (BD/objeto).
* **Visão de alto nível do fluxo:** Usuário envia documento/número de processo → sistema extrai texto (OCR) → simplifica (LLM) → estrutura saída → gera áudio (TTS) → devolve texto/áudio → registra logs/métricas. &#x20;


## 3. Modelo de Contexto (Diagrama de Contexto)

```mermaid
flowchart LR
  U[Usuário] -- WhatsApp --> GS[(Gateway WhatsApp/Evolution API)]
  GS --> API[API Justiça Simples]
  API --> OCR[Serviço OCR]
  API --> LLM[Serviço LLM]
  API --> TTS[Serviço TTS]
  API --> DB[(Base de Dados / Storage Seguro)]
  API <---> JUR[(Portais/Jurisdições: TJ/TRT/INSS)]
  ONG[Defensoria/ONG] --> API
  U <-- WhatsApp (texto/áudio) --> GS
```
<img width="1042" height="453" alt="image" src="https://github.com/user-attachments/assets/99068cfc-9977-4b36-b273-cd742f36880f" />

**Racional:** delimita o sistema como **“caixa-preta”**, enfatizando fluxos com atores e integrações.&#x20;


## 4. Modelo de Casos de Uso

### 4.1 Diagrama de Casos de Uso (visão resumida)

```mermaid
usecaseDiagram
actor "Usuário" as A1
actor "Defensoria/ONG" as A2
actor "Portais/Jurisdições" as A3
actor "WhatsApp/Evolution API" as A4
A1 -- (Enviar Documento/Nº Processo)
A1 -- (Receber Explicação em Texto)
A1 -- (Receber Explicação em Áudio)
A1 -- (Configurar Preferências)
A2 -- (Acompanhar Assistidos - Painel)
A3 -- (Fornecer Andamentos)
A4 -- (Entregar/Receber Mensagens)
(Enviar Documento/Nº Processo) --> (Processar OCR/Consulta Andamento)
(Processar OCR/Consulta Andamento) --> (Simplificar Linguagem)
(Simplificar Linguagem) --> (Gerar Áudio TTS)
```

**Observações:**

* Casos de uso são **textuais** por definição; o diagrama é apenas visão de conjunto. A escrita deve considerar estilo “essencial”, “caixa-preta” e foco no **objetivo do ator**.&#x20;

### 4.2 Caso de Uso Crítico (Completo) — **Simplificar Documento Jurídico**

* **Atores principais:** Usuário (A1).
* **Pré-condições:** Usuário autenticado (mínimo: validação de telefone) e consentimento LGPD.
* **Cenário de sucesso principal:**

  1. Usuário envia PDF/imagem/texto via WhatsApp.
  2. Sistema recebe e valida formato; registra pedido.
  3. Sistema executa OCR (se aplicável) e extrai texto.
  4. Sistema aplica prompt/heurística e submete a LLM.
  5. Sistema estrutura resposta em blocos: “O que aconteceu / O que significa / O que fazer agora”.
  6. Sistema devolve **texto** ao usuário.
  7. Opcionalmente, o usuário solicita **áudio**; sistema gera TTS e envia **nota de voz**.
* **Cenários alternativos/exceção (exemplos):**

  * 4a. OCR falha → sistema solicita novo envio (qualidade) ou oferece tentativa de leitura manual.
  * 5a. LLM indisponível → fallback para fila assíncrona e notificação de indisponibilidade.
  * 7a. TTS indisponível → instruir leitura em voz do dispositivo (fallback).
* **Restrições/Observações:** Inserir **disclaimer** de que não há consultoria jurídica personalizada.&#x20;


## 5. Modelo de Sequência (Fluxo principal do MVP)

```mermaid
sequenceDiagram
  participant U as Usuário
  participant WA as WhatsApp/Evolution
  participant API as API Justiça Simples
  participant OCR as OCR
  participant LLM as LLM
  participant TTS as TTS
  participant DB as BD/Storage

  U->>WA: Envia PDF/imagem ou nº de processo
  WA->>API: Webhook de mensagem
  API->>DB: Loga requisição
  alt Documento
    API->>OCR: Extrair texto
    OCR-->>API: Texto extraído
  else Nº de processo
    API->>API: Consulta portal/Jurisdição
  end
  API->>LLM: Solicita simplificação (prompt + parâmetros)
  LLM-->>API: Resposta estruturada (texto)
  API->>DB: Armazena resultado temporário
  API-->>WA: Devolve texto ao usuário
  opt Usuário solicita áudio
    API->>TTS: Gerar áudio
    TTS-->>API: Áudio (mp3/ogg)
    API-->>WA: Envia nota de voz
  end
```
<img width="1242" height="775" alt="image" src="https://github.com/user-attachments/assets/65ff5062-5723-4310-9c77-28202c0292d7" />

**Notas:** sequência cobre **happy path** e alternativas mínimas.&#x20;


## 6. Modelo de Classes (Esboço lógico — domínio e aplicação)

```mermaid
classDiagram
  class Requisicao {
    +id: UUID
    +usuarioId: UUID
    +tipoEntrada: Enum(PDF,IMG,TEXTO,NUMPROC)
    +status: Enum(RECEBIDA,PROCESSANDO,CONCLUIDA,ERRO)
    +criadoEm: datetime
    +atualizadoEm: datetime
  }
  class Documento {
    +id: UUID
    +requisicaoId: UUID
    +nomeArquivo: string
    +mimeType: string
    +uriStorage: string
    +extraido: bool
  }
  class Andamento {
    +id: UUID
    +requisicaoId: UUID
    +numeroProcesso: string
    +origem: string
    +conteudo: text
  }
  class Resultado {
    +id: UUID
    +requisicaoId: UUID
    +texto: text
    +blocoOcorreu: text
    +blocoSignifica: text
    +blocoFazerAgora: text
    +uriAudio: string?
  }
  class PreferenciaUsuario {
    +usuarioId: UUID
    +saidaTexto: bool
    +saidaAudio: bool
    +idioma: string
  }

  Requisicao "1" -- "0..1" Documento
  Requisicao "1" -- "0..1" Andamento
  Requisicao "1" -- "1" Resultado
  PreferenciaUsuario "1" -- "0..*" Requisicao
```

**Observação:** modelo lógico mínimo para o MVP; passível de refinamento conforme evolução de casos de uso.&#x20;


## 7. Modelo de Componentes (Arquitetura Lógica)

```mermaid
flowchart TB
  subgraph Interface
    WA[WhatsApp/Evolution Connector]
    PWA[PWA/App (futuro)]
  end

  subgraph Aplicacao
    API[API FastAPI]
    JOBS[Worker/Jobs (OCR/LLM/TTS)]
    AUTH[Auth/Consentimento]
    LOGS[Observabilidade/Logs]
  end

  subgraph Servicos
    OCR[OCR Service]
    LLM[LLM Provider]
    TTS[TTS Provider]
    JUR[Conector Portais/Jurisdições]
  end

  subgraph Dados
    DB[(Postgres/Supabase)]
    OBJ[(Object Storage)]
  end

  WA-->API
  PWA-->API
  API-->AUTH
  API-->JOBS
  JOBS-->OCR
  JOBS-->LLM
  JOBS-->TTS
  API-->JUR
  API-->DB
  JOBS-->OBJ
  API-->LOGS
```

**Racional:** separação de **interface**, **aplicação**, **serviços externos** e **dados**, favorecendo escalabilidade, testabilidade e DevOps.&#x20;


## 8. Modelo de Implantação (Deployment — esboço)

```mermaid
graph LR
  C[Cliente (WhatsApp)] --> EDGE[(Evolution API)]
  EDGE --> API[(Container API - Railway/DO)]
  API --> WKR[(Container Worker)]
  API --> DB[(Postgres/Supabase)]
  WKR --> OBJ[(Object Storage)]
  API --> OBS[(Stack Logs/Monitoramento)]
  API --> EXT1[OCR SaaS] & EXT2[LLM SaaS] & EXT3[TTS SaaS] & EXT4[Portais]
```

**Observações de DevOps:** integração/entrega contínua, logs/monitoramento, automação de infraestrutura e segurança na pipeline.&#x20;


## 9. Modelo de Dados (ER simplificado)

```mermaid
erDiagram
  USUARIO ||--o{ REQUISICAO : "faz"
  REQUISICAO ||--o| DOCUMENTO : "pode ter"
  REQUISICAO ||--o| ANDAMENTO : "pode ter"
  REQUISICAO ||--|| RESULTADO : "gera"
  USUARIO ||--|| PREFERENCIA_USUARIO : "configura"

  USUARIO {
    UUID id PK
    string telefone
    string nome?
    datetime criado_em
  }
  REQUISICAO {
    UUID id PK
    UUID usuario_id FK
    string tipo_entrada
    string status
    datetime criado_em
  }
  DOCUMENTO {
    UUID id PK
    UUID requisicao_id FK
    string uri_storage
    string mime
    bool extraido
  }
  ANDAMENTO {
    UUID id PK
    UUID requisicao_id FK
    string numero_processo
    text conteudo
  }
  RESULTADO {
    UUID id PK
    UUID requisicao_id FK
    text texto
    text bloco_ocorreu
    text bloco_significa
    text bloco_fazer_agora
    string uri_audio?
  }
  PREFERENCIA_USUARIO {
    UUID usuario_id PK,FK
    bool saida_texto
    bool saida_audio
    string idioma
  }
```

**Nota:** chaves/relacionamentos mínimos para MVP; versionamento de esquema via migrações.&#x20;


## 10. Modelo de Estados (Requisição)

```mermaid
stateDiagram-v2
  [*] --> RECEBIDA
  RECEBIDA --> PROCESSANDO
  PROCESSANDO --> CONCLUIDA
  PROCESSANDO --> ERRO
  CONCLUIDA --> [*]
  ERRO --> [*]
```

**Eventos típicos:** *arquivo recebido*, *OCR ok*, *LLM ok*, *TTS ok*, *falha externa*.&#x20;


## 11. API (Esboço)

* `POST /webhook/whatsapp` — recepção de mensagens/eventos do conector.
* `POST /v1/requests` — criação de requisição (documento/nº processo, metadados de consentimento).
* `GET /v1/requests/{id}` — status e resultado (texto/URI de áudio).
* `POST /v1/requests/{id}/tts` — geração/reattempt de áudio.
* `GET /v1/users/{id}/history` — histórico de consultas.
* `PUT /v1/users/{id}/preferences` — atualização de preferências (texto/áudio).
  **Observações:** autenticação mínima (token de canal/telefone), rate-limiting, logs/auditoria.&#x20;


## 12. Wireframes (Baixa Fidelidade — MVP)

> Recomenda-se prototipar **fluxo conversacional** (WhatsApp) e páginas mínimas do painel (futuro) para Defensoria/ONG:
>
> 1. **Chat flow**: envio de documento → confirmação → mensagem de progresso → resposta em blocos → opção “ouvir áudio”.
> 2. **Painel (lista)**: cidadãos assistidos, últimas requisições, status, filtros.
> 3. **Detalhe**: texto simplificado, link de áudio, metadados, botão “reenviar”.
>    Motivação: reduzir retrabalho, alinhar expectativa e validar navegação/elementos.&#x20;


## 13. Rastreabilidade (Requisitos ↔ Modelos)

* **RF01/RF02/RF05** → Casos de uso “Simplificar Documento” + Sequência + Classes `Requisicao`, `Documento`, `Resultado`.
* **RF03/RF06/RF13** → Atores “Portais/Jurisdições” + Sequência (ramo “nº processo”) + Conector `JUR`.
* **RF08/RNF11** → Logs/Observabilidade (componentes `LOGS`), estados, auditoria.
* **RNF02/RNF05/RNF10** → Sequência (SLA de tempo), Componentes/Deployment (escalabilidade, disponibilidade).
* **RNF03** → TTS/Preferências; Wireframes acessíveis.
* **RNF06/LGPD** → Modelo de dados (retenção), API (consentimento), Deployment (segurança). &#x20;


## 14. Heurísticas e Diretrizes Utilizadas

* **Casos de uso como narrativa textual essencial e caixa-preta**; diagramas auxiliam na visualização, não substituem o texto.&#x20;
* **Modelagem leve e iterativa**, evoluindo com requisitos de maior valor/risco primeiro.&#x20;
* **Protótipos/Wireframes** para reduzir retrabalho e alinhar rapidamente com stakeholders.&#x20;
* **DevOps/Deployment** desde o início: automação, observabilidade e pequenos incrementos entregáveis.&#x20;


## 15. Próximos Passos de Modelagem

1. **Detalhar texto completo dos Casos de Uso** prioritários (incluindo pré/pós-condições, regras de negócio e exceções).
2. **Refinar sequência** com tempos de resposta máximos e fallback claros.
3. **Versão 2 do ER** (normalização, índices de busca por nº de processo, partição de histórico).
4. **Protótipo navegável** (baixa/alta fidelidade) para testes moderados com usuários.
5. **Métricas de qualidade** acopladas ao modelo (SLA, taxa de falha, cobertura de logs).

