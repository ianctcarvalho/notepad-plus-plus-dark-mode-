# 5. A Evolução Proposta

## 5.1 Proposta

- **Problema:** Ao abrir o Notepad++ com o *Dark Mode* ativado, a janela principal exibe um "clarão branco" (*white flash*) antes de renderizar o tema escuro, causando desconforto visual imediato.
- **Usuário afetado:** Desenvolvedores, analistas e usuários noturnos, especialmente pessoas com fotossensibilidade ou que trabalham em ambientes com baixa luminosidade.
- **Evidência:**
  - **Issue `#10601`** (`https://github.com/notepad-plus-plus/notepad-plus-plus/issues/10601`): relatos de usuários descrevendo dor de cabeça e fadiga visual ao abrir o editor no modo escuro.
  - **Anexos na issue:** GIFs e o arquivo de vídeo `Npp-whiteflash_video.zip` demonstrando o clarão branco na inicialização.
- **Solução proposta:** Interceptar a criação e a pintura inicial da janela nativa Win32 para definir o pincel de fundo (`hbrBackground`) em cor escura antes do carregamento completo do componente Scintilla, quando a preferência de *Dark Mode* estiver ativa.
- **Benefício esperado:** Eliminar o choque luminoso na abertura do aplicativo, proporcionando conforto visual e consistência de interface.
- **Prioridade:** Alta (impacta diretamente a usabilidade e o conforto físico do usuário).

## 5.2 MVP (Produto Mínimo Viável)

- **O que será desenvolvido:** Uma Prova de Conceito (PoC) alterando a cor de fundo padrão da janela principal Win32 durante a inicialização, condicionada à flag de *Dark Mode* lida das configurações.
- **Valor entregue:** Eliminação do clarão branco principal ao abrir o executável do Notepad++.
- **O que ficará fora do MVP:**
  - Correção de flashes secundários em janelas de plugins de terceiros.
  - Adaptação de caixas de diálogo legadas do Windows.
  - Sincronização dinâmica com a paleta de cores personalizada do sistema operacional.
- **Justificativa das escolhas:** Atuar apenas na janela principal resolve a maior parte do problema relatado com alteração mínima no código legado em C++, reduzindo riscos de regressão ou falhas na inicialização.

## 5.3 Análise de Impacto

- **Classes e arquivos:** `Notepad_plus_Window` (`PowerEditor/src/Notepad_plus_Window.cpp`) e `NppParameters` (`PowerEditor/src/NppParameters.cpp`).
- **Pacotes e módulos:** Pacote `PowerEditor` (camada de UI Win32); sem alterações no motor `Scintilla`.
- **Interfaces e APIs:** Janela principal da aplicação e chamadas da **Win32 API** responsáveis pela inicialização e pintura de fundo (`WNDCLASS`, `WM_CREATE` / `WM_ERASEBKGND`).
- **Banco de dados:** Não se aplica (configurações persistidas em arquivos XML locais, como `config.xml`).
- **Testes:** Validação visual abrindo o Notepad++ no *Dark Mode* (sem clarão branco) e no modo claro (garantindo que não ocorra "clarão preto").
- **Documentação:** Comentários técnicos no código justificando a pintura antecipada e registro no histórico de alterações da intervenção.