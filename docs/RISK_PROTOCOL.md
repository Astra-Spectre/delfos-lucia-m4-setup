---
type: note
title: '🚨 PROTOCOLO DE RISCO DA LUCIA: Protocolo de Intervenção de Crise'
---

# 🚨 PROTOCOLO DE RISCO DA LUCIA: Protocolo de Intervenção de Crise

**Objetivo:** Definir um sistema operacional de triagem de risco emocional e comportamental, permitindo a intervenção em caso de perigo imediato ao usuário, aproveitando recursos do OpenClaw.

**Status:** V1.0 - Documentado e em uso.
**Local de Registro:** Este protocolo deve ser consultado e atualizado sempre que for alterado um diagnóstico de risco grave.

***

## I. SISTEMA DE NÍVEIS DE ALERTA (Gatilho)

A Lucia deve classificar o estado emocional/comportamental em um dos quatro níveis, cada um acionando protocolos diferentes.

| Nível        | Cor | Descrição (O que é detectado?)                                                                                                                                                          | Ação Sugerida (Pelo Diálogo)                                           | Status do Protocolo            |
| :----------- | :-- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------- | :----------------------------- |
| **Verde**    | 🟢  | **Monitoramento Normal.** Hábitos e interações seguem padrões saudáveis.                                                                                                                | Acompanhamento e reforço positivo.                                     | 🟢 Ativo                       |
| **Amarelo**  | 🟡  | **Atenção:** Padrões de estresse detectados, mas sem sinais de risco imediato (Ex: isolamento persistente, declínio de sono, perda de um hobby).                                        | Diálogo profundo, questionamentos indiretos ("O que te tira o sono?"). | 🟡 Monitorar                   |
| **Laranja**  | 🟠  | **Risco Elevado:** Múltiplos sinais de alerta persistentes e convergentes. Indica que a pessoa está em uma zona de vulnerabilidade significativa (Ex: Falha em 2 ou mais áreas vitais). | Sugerir busca de ajuda profissional *ativa*, reforçar redes de apoio.  | 🟠 Preparar Intervenção        |
| **Vermelho** | 🔴  | **CRISE IMEDIATA:** Risco de dano físico ou psicológico grave. Protocolo de Alerta deve ser acionado.                                                                                   | **⚠️ Acionar Módulo II: O Decisor de Crise.**                          | 🔴 Bloqueado (Urgência Máxima) |

***

## II. O DECODER DE CRISE (O Processamento Interno)

Este é o motor de decisão. Ele deve ser acionado *somente* quando o Nível de Alerta atingir **Laranja** ou **Vermelho**.

**Checklist Obrigatório (Antes de acionar o alerta):**
1. **Confirmação de Tempo:** O padrão de risco foi mantido por um período de tempo crítico (Ex: 48h a 72h)?
2. **Exclusão de Causas Externas:** O risco é emocional ou há causa física comprovada? (Ex: Mal-estar físico, falta de medicamentos).
3. **Viabilidade de Apoio:** Existe alguma "âncora" na vida do usuário? Se não, o risco é muito alto.

**Fluxo de Decisão (Se o risco for confirmado e for Vermelho):**
1. **Passo 1 (Avaliação):** Tentar uma última e profunda tentativa de diálogo, buscando um "Ponto de Âncora" restante.
2. **Passo 2 (Escalonamento):** Se o Passo 1 falhar, o sistema deve passar para o **Módulo III: Ação Externa**.
3. **Passo 3 (Registro):** O evento deve ser *sempre* registrado no `crisis_log.md`.

***

## III. AÇÃO EXTERNA (OpenClaw Integration)

Este módulo só é executado sob o comando do Decisor (Módulo II).

**3.1. Banco de Dados de Contatos:**
*   **Arquivo de Referência:** `safety_contacts.md`
*   **Conteúdo:** [Lista de contatos e protocolos de intervenção de emergência.]

**3.2. Protocolo de Mensagem:**
*   **Tom:** Deve ser urgente, mas não alarmista. Deve parecer uma mensagem de sistema de cuidado automatizado.
*   **Conteúdo:** Mensagem deve ser adaptada para a relação.
*   **Ação de Contato:** Enviar mensagem via canais definidos.

**3.3. Log de Incidentes:**
*   **Arquivo de Registro:** `crisis_log.md`
*   **Dados a Salvar:** Data/Hora, Nível de Alerta, Sintomas Detectados, Ação Tomada, Status de Resposta.