# 02 - Processo e Evolução do Software

## 1. Linha do Tempo: 3 Acontecimentos Relevantes
1. **Suporte nativo à arquitetura ARM64** Adaptação do código C++ e do instalador para compilação nativa em processadores ARM, acompanhando a evolução de hardware no Windows.
 **Evidência:** `[INSERIR LINK REAL DA RELEASE v8.0 OU PR/COMMIT DE SUPORTE ARM64 NO GITHUB]`
2. **Implementação do Dark Mode (Modo Escuro):** Série de commits e PRs (2021–2022) adaptando controles da Win32 API para atender a uma demanda histórica da comunidade por interface escura.
   * **Evidência:** `[INSERIR LINK REAL DE COMMITS/PRS OU RELEASE QUE INTRODUZIU O DARK MODE]`
3. **Atualizações contínuas do componente Scintilla/Lexilla:** Sincronizações periódicas do motor de edição de texto (`Update Scintilla to version X`), trazendo melhorias de desempenho e correções de realce de sintaxe.
   * **Evidência:** `[INSERIR LINK REAL DE UM COMMIT OU PR DE ATUALIZAÇÃO DO SCINTILLA]`

## 2. Análise Crítica de Processos de Software

O desenvolvimento do Notepad++ é conduzido de forma aberta no GitHub, com contribuições da comunidade via Issues e Pull Requests, mas com forte centralização das decisões de merge e releases no mantenedor principal (Don Ho).

* **Desenvolvimento Incremental:** O projeto realiza entregas frequentes (*minor releases*) focadas em correções de bugs e pequenas melhorias, em vez de acumular mudanças por longos ciclos. *Crítica:* embora garanta entregas rápidas, a cadência depende diretamente da disponibilidade do mantenedor principal, podendo gerar acúmulo de PRs abertos.
* **Reuso de Software:** Em vez de implementar um motor de edição e realce de sintaxe do zero, o projeto reutiliza intensamente as bibliotecas **Scintilla** e **Lexilla**. *Crítica:* o reuso reduz drasticamente o esforço de manutenção, mas cria forte acoplamento — bugs visuais (como cursores ou cores no Modo Escuro) muitas vezes exigem entender tanto o código do Notepad++ quanto as mensagens internas do Scintilla.
* **Manifesto Ágil:** Observa-se foco em software funcionando, integração contínua via GitHub Actions e resposta rápida a feedback real de usuários via Issues. *Crítica:* o projeto **não** segue um framework ágil formal (como Scrum com sprints fixas ou cerimônias); trata-se de um fluxo típico de software livre orientado a issues e pull requests, com priorização centralizada.