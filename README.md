# SAC Inteligente — Triagem Automatizada de Chamados com n8n e IA

Projeto prático desenvolvido para a disciplina **Automação de Processos e Workflows** (UniFECAF), demonstrando uma automação inteligente de ponta a ponta construída no **n8n Cloud** com integração de APIs externas, Inteligência Artificial Generativa, persistência estruturada, roteamento condicional e tratamento de erros.

---

## 1. Problema e Processo Escolhido

**Processo:** Triagem, classificação, registro e encaminhamento de chamados do Serviço de Atendimento ao Cliente (SAC).

**Problema identificado:** Em operações manuais, solicitações chegam sem padronização e exigem leitura humana individual para validar dados de contato, consultar informações complementares (como CEP), definir gravidade, registrar o histórico em planilha, encaminhar casos urgentes e enviar o protocolo ao cliente. Com o aumento do volume, surgem atrasos no primeiro atendimento, erros de priorização, retrabalho e falta de rastreabilidade.

---

## 2. Arquitetura do Workflow

O workflow **`SAC Inteligente - Triagem de Chamados`** possui **14 nós ativos** organizados em entrada/validação e três grupos lógicos:

1. **Entrada e Validação (`Formulario SAC` → `Entrada Valida?` → `Log Erro Validacao`)**
   - Recebe o chamado via formulário web nativo do n8n.
   - Valida campos obrigatórios (`nome`, `email`, `assunto`, `mensagem`) e presença de `@` no e-mail.
   - Entradas inválidas são registradas na aba `Log_Erros` (com payload completo e motivo exato) e encerradas sem consumir APIs externas.
2. **Analisar chamado (`CEP Informado?` → `Consulta ViaCEP` → `CEP Encontrado?` → `Log Erro ViaCEP` → `Classificar com Gemini`)**
   - Se o CEP opcional estiver vazio, pula o ViaCEP sem gerar falso erro.
   - Se preenchido, sanitiza o CEP via regex (`/\D/g`) e consulta a API ViaCEP (com *retry* de 3 tentativas).
   - Falhas HTTP ou retornos lógicos `{"erro": "true"}` são registrados em `Log_Erros` e reconectados à IA (**degradação graciosa**).
   - O modelo **Google Gemini 3.1 Flash Lite** classifica o chamado em JSON estrito.
3. **Registrar chamado (`Estruturar Dados` → `Salvar Chamado`)**
   - Um `Code` node em JavaScript faz o *parse* seguro do JSON, normaliza acentos, valida listas fechadas, aplica *fallback* caso a IA falhe, gera protocolo único (`SAC-yyyyLLdd-HHmmss-XXX`) no fuso `America/Sao_Paulo` e preserva o formato bruto (`RAW`) na aba `Chamados` do Google Sheets.
4. **Notificar por prioridade (`Prioridade Alta?` → `Alerta Urgente` / `Confirmar Cliente`)**
   - Chamados de prioridade **Alta** disparam em paralelo um alerta HTML `[URGENTE]` para a equipe de suporte e o e-mail de confirmação com protocolo para o cliente.
   - Chamados de prioridade **Média** ou **Baixa** enviam apenas a confirmação padrão ao cliente.

---

## 3. Sistemas Integrados

| Sistema / Serviço | Papel na Automação |
| :--- | :--- |
| **n8n Cloud** | Plataforma de orquestração, gatilho de formulário web (`Form Trigger`), lógica condicional, `Code` node e gestão segura de credenciais. |
| **ViaCEP REST API** | Enriquecimento geográfico automático (`Cidade/UF` e logradouro) a partir do CEP informado. |
| **Google Gemini API** | Classificação semântica, análise de sentimento, definição de prioridade, resumo e resposta sugerida (`models/gemini-3.1-flash-lite`). |
| **Google Sheets API** | Persistência tabular estruturada na planilha `SAC_Inteligente_n8n` (abas `Chamados` e `Log_Erros`). |
| **Gmail API** | Envio de e-mails transacionais em HTML (confirmação com protocolo ao cliente e alerta urgente à equipe). |

---

## 4. Função da Inteligência Artificial

A IA atua no nó **`Classificar com Gemini`** (`models/gemini-3.1-flash-lite`, temperatura `0.2`, `jsonOutput: true`, *retry* de 4 tentativas) executando cinco tarefas em uma única chamada:

- **Categoria:** classifica exclusivamente em `Tecnico`, `Cobranca`, `Duvida` ou `Cancelamento`.
- **Prioridade:** define `Alta`, `Media` ou `Baixa` conforme a urgência do relato.
- **Sentimento:** classifica em `Positivo`, `Neutro` ou `Negativo`.
- **Resumo:** sintetiza o problema em até 2 frases objetivas em português.
- **Resposta sugerida:** gera uma resposta cordial ao cliente, com **regras anti-alucinação** no prompt que proíbem inventar horários, prazos, preços ou políticas não informadas no chamado.

Em caso de indisponibilidade da IA, o nó **`Estruturar Dados`** ativa um *fallback* defensivo (`ia_ok: false`), marca o resumo como `[Classificacao automatica indisponivel]` e eleva a prioridade para `Alta` para garantir revisão humana.

---

## 5. Principais Nós Utilizados

- **`Formulario SAC` (`Form Trigger`)**: ponto de entrada público do atendimento.
- **`Entrada Valida?`, `CEP Informado?`, `CEP Encontrado?` (`IF`)**: barreiras de validação e tratamento de exceções.
- **`Consulta ViaCEP` (`HTTP Request`)**: consumo da API REST externa com *retry* e `continueErrorOutput`.
- **`Classificar com Gemini` (`Google Gemini`)**: inferência estruturada em JSON com *retry* e `continueRegularOutput`.
- **`Estruturar Dados` (`Code` / JavaScript)**: parsing tolerante, validação contra listas fechadas, *fallback* e geração de protocolo.
- **`Salvar Chamado`, `Log Erro Validacao`, `Log Erro ViaCEP` (`Google Sheets`)**: persistência em modo `RAW` e auditoria de falhas.
- **`Prioridade Alta?` (`Switch`)**: roteamento por criticidade.
- **`Alerta Urgente`, `Confirmar Cliente (Urgente)`, `Confirmar Cliente` (`Gmail`)**: notificações em HTML.

---

## 6. Como Executar ou Testar

### Pré-requisitos
- Conta ativa no **n8n** (Cloud ou Self-Hosted).
- Planilha no **Google Sheets** chamada `SAC_Inteligente_n8n` com duas abas:
  - **`Chamados`**: `protocolo`, `data_hora`, `nome`, `email`, `cep`, `cidade_uf`, `categoria`, `prioridade`, `sentimento`, `resumo`, `resposta_sugerida`
  - **`Log_Erros`**: `data_hora`, `etapa`, `motivo_erro`, `payload_recebido`, `status`
- Chave de API do **Google AI Studio (Gemini)** e conta Google para autenticação OAuth 2.0 (Sheets e Gmail).

### Passo a passo
1. Faça o download do arquivo `SAC Inteligente - Triagem de Chamados.json` deste repositório.
2. No n8n, clique em **Create Workflow** → menu `...` → **Import from File** e selecione o `.json`.
3. Configure suas credenciais no cofre do n8n (nenhuma chave ou token está hardcoded no `.json`):
   - **Google Gemini(PaLM) Api account** (API Key do Google AI Studio)
   - **Google Sheets account** (OAuth 2.0)
   - **Gmail account** (OAuth 2.0)
4. Nos nós do Google Sheets, selecione sua planilha `SAC_Inteligente_n8n`; no nó `Alerta Urgente`, informe o e-mail da equipe de suporte.
5. Publique o workflow (**Publish**) e abra a **Production URL** do nó `Formulario SAC`.
6. **Cenários de teste recomendados:**
   - **Caminho feliz (Alta prioridade):** preencha um problema crítico (ex.: *"Sistema fora do ar"*) com CEP válido (`01001000`). Resultado esperado: linha em `Chamados` com `São Paulo/SP`, `Tecnico`, `Alta`, `Negativo` + 2 e-mails (alerta `[URGENTE]` e confirmação).
   - **Tratamento de erro (CEP inexistente):** envie CEP `99999999` com uma dúvida simples. Resultado esperado: registro em `Log_Erros` (`Falha API Externa`) + chamado salvo normalmente em `Chamados` com prioridade `Baixa` + apenas o e-mail de confirmação.

---

## 7. Evidências do Workflow Funcionando

### Fluxo Completo no n8n (14 nós)
![Workflow Completo no n8n](evidencias/01-workflow-n8n.png)

### Execução Concluída com Sucesso
![Execução no n8n](evidencias/02-execucao-n8n.png)

### Persistência em Google Sheets (`Chamados` e `Log_Erros`)
### Formulário de Preenchimento (n8n Form Trigger)
<img width="529" height="823" alt="formulario" src="https://github.com/user-attachments/assets/7e86af9c-d477-4881-84a8-60b02502a877" />

![Aba Chamados](evidencias/03-sheets-chamados.png)
![Aba Log_Erros](evidencias/04-sheets-log-erros.png)

### Notificações Enviadas via Gmail
### E-mail Recebido pelo Gerente (Caso seja Urgênte)
<img width="1441" height="480" alt="emailparagerente" src="https://github.com/user-attachments/assets/4025591a-21e6-4ad9-bedf-7abd3dbdcf96" />



---

## Autor
**Aysllan Lima Rodrigues** — Graduação Tecnológica em Inteligência Artificial e Automação Digital (UniFECAF, 2026).
