---
title: "Exercício 6 - Iteração sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lição anterior: Monitoramento e gerenciamento de agentes][previous-lesson] |
| :-- |

## Revise o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas de melhoria da experiência. Usou o modo de agente para adicionar filtragem no cliente e no servidor, testou o resultado manualmente no navegador com o servidor MCP do Playwright e, em seguida, usou um agente personalizado para implementar recursos de acessibilidade — modos de alto contraste e claro —, orientando a sessão em andamento para ampliar o trabalho. Agora, você publicará as mudanças locais e as revisará como faria com sua equipe.

### Cenário

Os fundamentos de design de software e DevOps não mudam com a adição da IA generativa. Você ainda precisa de um ciclo de revisão real para qualquer conteúdo produzido pelo Copilot. Vamos enviar as mudanças de acessibilidade do codespace, abrir um pull request e examinar o diff antes de envolver o restante da equipe.

## Publique os recursos de acessibilidade

Os modos de alto contraste e claro implementados com o agente personalizado de acessibilidade nos [Exercícios 4][exercise-4] e [5][exercise-5] estão no codespace como mudanças confirmadas. Vamos enviá-las em uma branch e abrir um pull request para que o restante da equipe possa revisá-las.

1. Retorne ao codespace.
2. No VS Code, abra a visualização **Source Control**.
3. Confirme se as mudanças de acessibilidade estão confirmadas. Se houver mudanças sem commit do Exercício 5, prepare-as e confirme-as agora com uma mensagem descritiva, como `Add high-contrast and light-mode toggles`.
4. Publique a branch selecionando **Publish Branch** (ou use o menu **...** → **Push**).
5. O VS Code oferecerá abrir a nova branch no github.com. Aceite ou acesse o repositório manualmente e selecione **Compare & pull request** no banner da branch.
6. Defina um título claro (por exemplo, `Add high-contrast and light-mode toggles`) e uma descrição curta que explique o que foi feito e por quê.
7. Selecione **Create pull request**.
8. Quando o PR estiver aberto, selecione a guia **Files changed** para revisar todo o trabalho. Preste atenção especial a:
   - componentes de interface para alternar entre os modos.
   - uso do armazenamento local para persistir as preferências do usuário.
   - mudanças de CSS ou estilo para os modos de alto contraste e claro.
   - atributos de acessibilidade (rótulos ARIA, navegação pelo teclado etc.).
   - código JavaScript/TypeScript que gerencia a troca de modos.

9. Retorne à guia **Conversation**.
10. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

    ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

11. Aguarde a conclusão dos fluxos de trabalho. Se tudo correr bem, eles serão aprovados.

> [!TIP]
> Quer uma segunda opinião sobre o trabalho de acessibilidade? Mencione `@copilot` em um comentário do PR com um pedido como "review this PR for additional WCAG issues" ou "suggest improvements to the keyboard navigation". O Copilot iniciará uma nova sessão para tratar o comentário.

## Exercício opcional — continue explorando localmente

Trabalhar de forma iterativa com um agente no IDE é uma habilidade que se desenvolve com a prática. Experimente estas ideias em outras sessões no VS Code:

- adicionar um formulário de interesse de apoiadores à página de detalhes de um jogo.
- implementar paginação na página de listagem de jogos.
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados em `src/lib/`.
- ampliar o escopo do agente de acessibilidade; por exemplo, auditar a ordem de foco do teclado em todo o site.

## Resumo

Parabéns — você concluiu a trilha do VS Code. Neste laboratório, você:

- **Usou o Playwright MCP para testar manualmente sua funcionalidade.** Adicionou o servidor MCP do Playwright e deixou o Copilot controlar um navegador para verificar a filtragem antes de abrir um pull request.
- **Orientou o modo de agente a coordenar mudanças em várias camadas.** Em uma sessão, adicionou uma funcionalidade de filtragem que envolveu o cliente, o servidor e os testes.
- **Usou um agente personalizado.** Selecionou no seletor de agentes o agente especializado em acessibilidade e acompanhou a implementação do modo de alto contraste conforme as orientações do repositório.
- **Gerenciou e orientou uma sessão de agente.** Revisou mudanças propostas no editor, aceitou as desejadas e ampliou a sessão com um prompt complementar para o modo claro.
- **Concluiu o fluxo com um pull request.** Publicou o trabalho local e o revisou de ponta a ponta, como faria sua equipe.

## Revisão e próximos passos

Esta é a última etapa obrigatória da trilha do VS Code. Você pode encerrar o workshop aqui.

Se quiser ampliar sua compreensão dos recursos de agente do Copilot, as outras trilhas exploram cenários relacionados em ambientes diferentes:

- 🖥️ **[Trilha do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP diretamente no IDE.
- 💻 **[Trilha da CLI](../../cli/)** — entregue duas mudanças revisadas do terminal usando os modos Plan e Autopilot, skills, um agente de QA personalizado, Playwright MCP, Agent Merge e transferências com reconhecimento de contexto.
- ☁️ **[Trilha do agente na nuvem](../../cloud/)** — atribua issues ao agente na nuvem, monitore sessões pela página de agentes e itere de forma assíncrona sobre pull requests.

Você também pode continuar o trabalho iniciado aqui. O [awesome-copilot][awesome-copilot] é uma ótima fonte de arquivos de instruções, agentes personalizados e skills que você pode adaptar aos seus projetos.

Como extensão opcional, [Opcional: incorpore o Foundry][exercise-7] usa o VS Code e o Microsoft Foundry Toolkit para preparar um modelo, implantar o Backer Concierge e conectá-lo ao site.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Use o modo de agente][agent-mode]

---

| [← Lição anterior: Monitoramento e gerenciamento de agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
