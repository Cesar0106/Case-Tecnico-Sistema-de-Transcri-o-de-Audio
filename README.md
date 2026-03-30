# Case Técnico — Sistema de Transcrição de Áudio

## Contexto

Este case tem como objetivo avaliar seus conhecimentos práticos em:

- **Integração com IAs** — uso de modelos de Speech-to-Text (ASR) e LLMs para processamento de linguagem natural.
- **Construção de APIs** — design de endpoints REST, tratamento de erros, respostas consistentes.
- **Modelagem de dados** — persistência em banco de dados, definição de schemas e estados.
- **Entrega de software funcional** — capacidade de entregar um sistema end-to-end que roda localmente.
- **Tomada de decisão técnica** — pesquisa, avaliação e justificativa das ferramentas escolhidas.

Seu desafio é construir um **protótipo funcional** de um sistema que recebe arquivos de áudio, retorna a transcrição do conteúdo falado e gera um **resumo automático** usando IA.

---

## O que você deve entregar

Um sistema end-to-end composto por:

### 1. API (Backend — Python + FastAPI)

- **`POST /transcriptions`** — Recebe um arquivo de áudio e inicia o processo de transcrição.
  - Retorna um identificador (`id`) da transcrição criada.
  - Os formatos de áudio aceitos ficam a seu critério — documente quais são.
- **`GET /transcriptions/{id}`** — Retorna o status, a transcrição e o resumo gerado por IA.
- **`GET /transcriptions`** — Lista todas as transcrições realizadas (com paginação simples).

### 2. Resumo por IA

- Após a transcrição, o sistema deve gerar automaticamente um **resumo da conversa** usando um LLM (OpenAI, Claude, Gemini, modelo local — escolha livre).
- O resumo deve destacar os pontos principais do conteúdo falado no áudio.

### 3. Banco de Dados

- Persista as transcrições em um banco de dados (SQLite, PostgreSQL, MongoDB — escolha livre).
- Mínimo esperado: armazenar o áudio original (ou referência ao arquivo), a transcrição resultante, o resumo gerado, status (`pending`, `processing`, `completed`, `failed`), e timestamps.

### 4. Frontend (Interface simples)

- Uma interface web onde o usuário:
  1. Faz upload de um arquivo de áudio.
  2. Acompanha o status da transcrição.
  3. Visualiza o texto transcrito e o resumo gerado quando prontos.
  4. Acessa o **histórico de transcrições anteriores** — deve ser possível navegar, selecionar e revisar qualquer áudio já processado.
- Use **Streamlit**, **React**, ou qualquer framework que preferir — a interface não será avaliada por design/estética, apenas por funcionalidade.

---

## Requisitos técnicos

| Item | Detalhe |
|---|---|
| **Linguagem** | Python 3.10+ |
| **Framework da API** | FastAPI |
| **Transcrição (ASR)** | Escolha livre: Whisper (local), Faster Whisper, Deepgram, AssemblyAI, Google Speech API, ou outro. Justifique. |
| **LLM para resumo** | Escolha livre: OpenAI, Claude, Gemini, modelo local, ou outro. Justifique. |
| **Banco de dados** | Escolha livre. Justifique. |
| **Frontend** | Escolha livre. Funcionalidade > estética. |

---

## Critérios de avaliação

Será avaliado, em ordem de importância:

1. **Funciona?** — O sistema roda localmente seguindo seu README? O fluxo completo (upload → transcrição → exibição) funciona?
2. **Qualidade da API** — Endpoints bem definidos, tratamento de erros, status HTTP corretos, respostas consistentes.
3. **Estrutura de código** — Organização, separação de responsabilidades, legibilidade.
4. **Decisões técnicas** — Escolha e justificativa das ferramentas (ASR, banco, libs). Queremos ver como você pesquisa, avalia e decide.
5. **Documentação** — README claro com: como rodar, formatos de áudio aceitos, exemplos de request/response, decisões tomadas.

### Não será avaliado

- Design/estética do frontend.
- Acurácia perfeita da transcrição (é um protótipo).
- Infraestrutura de produção (deploy, CI/CD, monitoramento).

### Pontos extras (não obrigatórios)

- **Diarização (speaker diarization)** — Identificar e separar os falantes no áudio (ex: "Falante 1" vs "Falante 2"). Ferramentas como `pyannote-audio`, Deepgram, AssemblyAI ou WhisperX oferecem essa funcionalidade.
- **Detecção de idioma** — Identificar automaticamente o idioma falado no áudio.
- **Timestamps por trecho** — Exibir marcações de tempo na transcrição (ex: `[00:32]` "Bom dia, posso ajudar?"), permitindo navegar para o momento exato no áudio.
- **Confiança da transcrição** — Exibir um score de confiança (confidence) por trecho ou palavra, sinalizando partes que podem precisar de revisão manual.
- **Streaming da transcrição via SSE** — O frontend acompanha o progresso em tempo real conforme o áudio é processado.
- `docker-compose` para subir tudo com um comando.
- Testes automatizados (pelo menos nos endpoints da API).
- Logs estruturados.

---

## Regras de entrega

- **Prazo:** 3 dias corridos a partir do recebimento.
- **Esforço esperado:** 6–8 horas (não é esperado que você gaste o fim de semana inteiro).
- **Entrega:** Repositório **próprio** no GitHub (não faça fork deste repo).
- O repositório deve conter:
  - Código-fonte completo.
  - README com instruções de setup e execução.
  - Uma seção **"Decisões Técnicas"** no README explicando:
    - Qual serviço/modelo de transcrição escolheu e por quê.
    - Qual LLM usou para o resumo e por quê.
    - Qual banco de dados escolheu e por quê.
    - Quais ferramentas de IA usou durante o desenvolvimento (Copilot, ChatGPT, Claude etc.) e como elas ajudaram.
    - Trade-offs que considerou e o que faria diferente com mais tempo.

---

## Exemplo de fluxo esperado

```
1. Usuário abre o webapp no navegador
2. Clica em "Upload" e seleciona um arquivo .wav/.mp3
3. Sistema mostra status "Processando..."
4. Após alguns segundos, a transcrição e o resumo aparecem na tela
5. Usuário pode navegar pelo histórico e revisar transcrições anteriores
```

---

## Dúvidas?

Se algo não estiver claro, tome uma decisão, documente-a e siga em frente. Valorizamos autonomia e capacidade de se virar com informações incompletas — assim como seria no dia a dia do projeto.

Boa sorte!
