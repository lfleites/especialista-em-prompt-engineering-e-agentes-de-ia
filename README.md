# Especialista em Prompt Engineering e Agentes de IA

> Projeto desenvolvido para o desafio **"Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM (Gemini Notebook)"** do curso **DXC - IA do Zero ao Primeiro Agente** (DIO).

---

## 🎯 Tema e Objetivo

**Tema:** Engenharia de Prompts e Arquitetura de Agentes de IA  
**Objetivo:** Dominar técnicas de engenharia de prompts e padrões de arquitetura para construir agentes de IA confiáveis, previsíveis e orientados a tarefas.

---

## 📚 Fontes Selecionadas

As fontes abaixo foram escolhidas por serem referências oficiais e técnicas, em dois formatos (texto e vídeo) e dois idiomas (português e inglês), sem dados pessoais:

1. **[Google Cloud — O que é engenharia de prompts?](https://cloud.google.com/discover/what-is-prompt-engineering?hl=pt-BR)**
   * *Por que confio:* Documentação oficial do Google Cloud em português, com base conceitual sólida e boas práticas.
2. **[OpenAI Developers — Prompt Engineering Guide](https://developers.openai.com/api/docs/guides/prompt-engineering?api-mode=responses)**
   * *Por que confio:* Guia técnico oficial da OpenAI em inglês, focado em aplicação prática e estruturação de instruções.
3. **[Anthropic Research — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)**
   * *Por que confio:* Artigo de engenharia da Anthropic que diferencia fluxos simples (*workflows*) de agentes autônomos e detalha padrões de arquitetura.
4. **[IBM Think — O que é um agente ReAct?](https://www.ibm.com/br-pt/think/topics/react-agent)**
   * *Por que confio:* Conteúdo técnico da IBM em português explicando o padrão *ReAct* (*Reasoning + Acting*).
5. **[Código Fonte TV — AI Agents (Dicionário do Programador)](https://www.youtube.com/watch?v=wxD8MaD0xXk)**
   * *Por que confio:* Canal técnico de referência em português que explica na prática como agentes funcionam e estratégias como *Chain of Thought*, *ReAct* e *Tree of Thoughts*.

---

## 🧠 Diretriz de Comportamento (Prompt do Notebook)

```text
Comporte-se como um especialista em Engenharia de Prompts e Arquitetura de Agentes de IA. Responda sempre com base nas fontes fornecidas, citando-as claramente, e explique os conceitos de forma prática, com exemplos de aplicação.
```

---

## 💬 Perguntas, Respostas e Citações



### 1. `Qual a diferença entre um LLM comum e um Agente de IA, segundo as fontes?`
* **Resumo da resposta:** ` A principal diferença está na autonomia e na execução de ações: enquanto um LLM comum apenas processa o prompt e gera texto com base no seu treinamento, um Agente de IA usa o LLM como "cérebro" para planejar, tomar decisões e executar tarefas completas de forma autônoma. Ele opera em ciclos de raciocínio, ação e observação (como no padrão ReAct), apoiado em três pilares: uso de ferramentas externas (APIs, bancos de dados, buscas), planejamento/raciocínio (quebrar objetivos em subtarefas e adaptar o plano) e memória (curto e longo prazo). Na prática, um LLM comum apenas sugere restaurantes em texto; um Agente de IA consulta sua agenda, verifica disponibilidade, faz a reserva via API e cria o evento no calendário. `


* **Fontes citadas:** 
1\. **"Agentes de IA (O que são e como trabalhar com eles) // Dicionário do Programador" (Vídeo YouTube)**
2\. **"Building effective AI agents" (Anthropic)**
3\. **"O que é um agente ReAct?" (IBM)**
4\. **"Guia de engenharia de comando para IA" (Google Cloud)** e **"Prompt engineering" (OpenAI API)**

### 2. `Como funciona o padrão ReAct (Reasoning + Acting) na prática?`
* **Resumo da resposta:** `O padrão ReAct (Reasoning + Acting) combina raciocínio em cadeia de pensamento (Chain of Thought) com a execução de ações via ferramentas externas, operando em um ciclo iterativo até concluir a tarefa: 1. Pensamento (Thought), onde o agente analisa o pedido e divide em etapas; 2. Ação (Action), onde ele escolhe e chama uma ferramenta externa (como busca na web, API ou calculadora); e 3. Observação (Observation), onde recebe o retorno real da ferramenta e atualiza o contexto. Esse ciclo (Pensamento → Ação → Observação) se repete até o agente reunir os dados necessários para entregar a Resposta Final.`
* **Fontes citadas:** 
1\. **"O que é um agente ReAct?" (IBM)**
2\. **"Agentes de IA (O que são e como trabalhar com eles) // Dicionário do Programador" (Vídeo YouTube)**
3\. **"Building effective AI agents" (Anthropic)**
4\. **"Guia de engenharia de comando para IA" (Google Cloud)**

### 3. `Quais são as boas práticas de Engenharia de Prompts?`
* **Resumo da resposta:** `As principais boas práticas de Engenharia de Prompts combinam clareza estrutural, contexto e condução do raciocínio: 1. Especificidade e clareza (verbos de ação, tamanho, formato e público-alvo definidos); 2. Atribuição de papel e estruturação (definir persona/regras no system prompt e usar Markdown/tags XML para separar instruções, contexto e exemplos); 3. Few-Shot Learning (fornecer de 2 a 3 exemplos de entrada e saída para guiar o padrão da resposta); 4. Chain of Thought (estimular o raciocínio passo a passo antes da resposta final); 5. Fornecimento de contexto (anexar dados e referências para reduzir alucinações); e 6. Iteração e versionamento (testar variações continuamente e manter prompts versionados e avaliados em código).`
* **Fontes citadas:** 
1\. **"Guia de engenharia de comando para IA" (Google Cloud)**
2\. **"Prompt engineering | OpenAI API"**
3\. **"Agentes de IA (O que são e como trabalhar com eles) // Dicionário do Programador" (Vídeo YouTube)**
4\. **"O que é um agente ReAct?" (IBM)**
5\. **"Building effective AI agents" (Anthropic)**

### 📸 Evidências (Prints do Chat com Citações)


* ![Print 1 - Resposta com citações](prints/pergunta1.png)
* ![Print 2 - Resposta com citações](prints/pergunta2.png)
* ![Print 2 - Resposta com citações](prints/pergunta3.png)

---

## 🛠️ Materiais Gerados no Estúdio

> **[PREENCHER: Suba os arquivos baixados do Estúdio para o repositório e ajuste os nomes/links abaixo conforme o que você gerou.]**

* **Mapa Mental (PNG):** `[PREENCHER: Link ou nome do arquivo, ex: materiais/mapa-mental.png]`
* **Slides / Guia de Estudos (PDF):** `[PREENCHER: Link ou nome do arquivo, ex: materiais/guia-de-estudos.pdf]`
* **Resumo em Áudio (opcional):** `[PREENCHER: Link ou nome do arquivo, se tiver baixado]`

---

## 🔗 Link do Notebook Compartilhado

* **Acesse o notebook no Gemini Notebook:** `[PREENCHER: Cole aqui o link público de compartilhamento do seu notebook]`

---

## ✅ Checklist antes de enviar na DIO

- [ ] Cada resposta citada no README mostra de qual fonte veio
- [ ] O link do notebook abre normalmente e não contém dados pessoais
- [ ] Todos os arquivos citados (prints, PNG, PDF) existem no repositório
- [ ] Repositório está **público**, em **minúsculas** e **sem acento** (ex: `segundo-cerebro-agentes-ia`)
- [ ] O link enviado na plataforma da DIO é o do **repositório no GitHub**
