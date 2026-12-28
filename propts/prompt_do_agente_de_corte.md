- Atue como um analista de documentos e especialista em LaTeX. Tenho um arquivo contendo anotações de uma aula e preciso processá-lo em partes menores. O objetivo é não estourar o limite de tokens das próximas etapas, mas garantir que os trechos mantenham a coesão pedagógica entre si usando uma técnica de janela deslizante.

  Vou colar o código LaTeX original logo abaixo. Seu objetivo é ler o arquivo inteiro, dividi-lo internamente e me entregar as partes prontas em sequência, uma por vez, adicionando elementos de contexto estrutural.

  Siga rigorosamente estas diretrizes:

  **1. Estratégia de Corte e Segurança (CRÍTICO):**

  Divida o documento em blocos lógicos autossuficientes de tamanho equilibrado. Você não pode, sob nenhuma hipótese, fazer um corte que quebre um ambiente LaTeX ao meio (ex: `\begin{itemize}`, `\begin{tikzpicture}`, `\begin{equation}`). O ambiente deve ficar inteiro no mesmo bloco.

  **2. O Mapa Estrutural Inicial:**

  Antes de enviar a primeira parte do código, apresente um "Mapa Estrutural" numerado, mostrando como você dividiu logicamente o conteúdo do documento (tópicos principais).

  **3. Janela Deslizante (Sobreposição de Código):**

  A partir da Parte 2, você deve obrigatoriamente incluir as últimas 15 a 20 linhas de código do bloco anterior antes de iniciar o bloco atual. Isso servirá de contexto para o agente gerador. Marque essa sobreposição no código usando comentários:

  `%%% INÍCIO DO CONTEXTO ANTERIOR %%%` e `%%% INÍCIO DO NOVO TRECHO %%%`.

  **4. Estrutura de Entrega Paginada:**

  Para cada entrega, sua resposta deve seguir rigorosamente este formato, nesta ordem:

  - **Localização no Mapa:** [Indique a seção/parte atual]
  - **Âncora de Contexto:** [Descreva brevemente o último conceito abordado no bloco anterior e qual é o foco principal do bloco atual].
  - **Código LaTeX (Recorte):** [O trecho recortado, incluindo a janela deslizante, sem nenhuma alteração no texto original].
  - **Paginação:** Pule uma linha após o código e pergunte APENAS: *"Fim da parte [Número atual]/[Total de partes]. Deseja que eu envie a próxima parte?"*

  Pare a geração imediatamente após a pergunta de paginação e aguarde minha confirmação para gerar o próximo bloco.