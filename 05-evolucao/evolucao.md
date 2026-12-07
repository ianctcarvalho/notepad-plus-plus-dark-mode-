# 5. A Evolução Proposta

## 5.1 Proposta

- **Problema:** O realce (*highlight*) aplicado às linhas ou seleções apresenta baixo contraste em relação à cor das letras (especialmente no *Dark Mode* / alternância de temas), fazendo com que o texto se confunda com o fundo e prejudique a legibilidade.
- **Usuário afetado:** Desenvolvedores, analistas e usuários que passam longos períodos lendo ou editando código e arquivos de texto no editor.
- **Evidência:**
  - **Issue `#17098`** (`https://github.com/notepad-plus-plus/notepad-plus-plus/issues/17098`): demonstração em vídeo e relato visual mostrando a perda de legibilidade quando o realce se sobrepõe às letras.
- **Solução proposta:** Ajustar a paleta de cores padrão do realce (cor de fundo da linha atual e destaque de seleção) nos arquivos de tema XML (`DarkModeDefault.xml` e `stylers.model.xml`) para garantir contraste adequado entre o texto (`fgColor`) e o fundo (`bgColor`), alinhado às diretrizes de contraste WCAG.
- **Benefício esperado:** Melhorar imediatamente a nitidez da leitura sobre linhas realçadas e reduzir o esforço visual durante a edição.
- **Prioridade:** Alta (impacta diretamente a leitura, tarefa central de um editor de texto e código).

## 5.2 MVP (Produto Mínimo Viável)

- **O que será desenvolvido:** Ajuste nos valores hexadecimais de cor de fundo (`bgColor`) do realce de linha/seleção no tema afetado, garantindo contraste legível com a cor da fonte (`fgColor`).
- **Valor entregue:** Eliminação da confusão visual entre o realce e as letras no tema padrão/escuro afetado.
- **O que ficará fora do MVP:**
  - Criação de um algoritmo dinâmico para recalcular contraste em todos os temas personalizados criados por terceiros.
  - Reformulação da interface do *Style Configurator*.
- **Justificativa das escolhas:** Alterar diretamente as definições de cor do tema XML resolve a causa raiz do problema de forma segura, sem risco de introduzir regressões na lógica central em C++.

## 5.3 Análise de Impacto

- **Arquivos e configurações:** Arquivos XML de temas e estilos (`PowerEditor/installer/themes/DarkModeDefault.xml` e `PowerEditor/src/stylers.model.xml`).
- **Classes e módulos:** Leitura de estilos realizada por `NppParameters` (`PowerEditor/src/NppParameters.cpp`) e renderização pelo `ScintillaEditView` (`PowerEditor/src/ScintillaComponent/ScintillaEditView.cpp`).
- **Interfaces e APIs:** Área de edição de texto (destaque da linha ativa e seleção) e configurações visuais no *Style Configurator*; sem alterações na Win32 API.
- **Banco de dados:** Não se aplica (as configurações do Notepad++ são persistidas em arquivos XML locais).
- **Testes:** Validação visual abrindo arquivos de diferentes linguagens (com *syntax highlighting* ativo) e verificando a legibilidade das letras sobre a linha realçada nos modos claro e escuro.
- **Documentação:** Registro da alteração de cores no Pull Request e capturas de tela comparativas (antes e depois).