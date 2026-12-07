# 5. UML e Compreensão do Sistema

## 5.1 Diagrama de Contexto

Representa o Notepad++ como sistema central e suas interações diretas com o usuário, o sistema operacional e o sistema de arquivos.

```mermaid
flowchart LR
    User((Usuário / Dev)) -->|Edita textos, usa Regex e alterna Dark Mode| NPP[Notepad++]
    NPP -->|Renderiza UI, janelas e temas| Win32[Windows OS / Win32 API]
    NPP -->|Lê e grava arquivos e configurações XML| FS[(Sistema de Arquivos)]
```

---

## 5.2 Diagrama de Classes (Core Simplificado)

Representa as principais classes em C++ responsáveis pelo núcleo de edição, busca com expressões regulares e gerenciamento de temas/cores.

```mermaid
classDiagram
    class Notepad_plus {
        -ScintillaEditView _mainEditView
        -FindReplaceDlg _findReplaceDlg
        +init()
        +fileOpen()
        +fileSave()
        +switchTheme()
    }

    class ScintillaEditView {
        -HWND _hSelf
        +execute()
        +setLexer()
        +setStyle()
    }

    class FindReplaceDlg {
        -bool _isRegex
        +findAllInCurrentDoc()
        +replaceAllInCurrentDoc()
    }

    class NppParameters {
        -bool _isDarkModeEnabled
        +getInstance()
        +load()
        +reloadStylers()
    }

    Notepad_plus *-- ScintillaEditView : gerencia
    Notepad_plus *-- FindReplaceDlg : controla
    Notepad_plus --> NppParameters : lê configurações
    ScintillaEditView --> NppParameters : aplica cores e estilos
```

---

## 5.3 Diagrama de Pacotes

Apresenta a organização modular do código-fonte entre a camada de interface/controle, o motor de edição e os arquivos de configuração de temas.

```mermaid
flowchart TB
    subgraph PowerEditor["Pacote: PowerEditor (Core / UI Win32)"]
        Core[Notepad_plus / NppParameters]
        Dialogs[FindReplaceDlg / Style Configurator]
    end

    subgraph Scintilla["Pacote: Scintilla (Motor de Edição)"]
        Editor[ScintillaEditView]
        Lexers[Lexers / Syntax Highlight & Realce]
    end

    subgraph ThemesConfig["Pacote: Themes & Config"]
        DarkXML[DarkModeDefault.xml]
        StylersXML[stylers.model.xml]
    end

    PowerEditor --> Scintilla
    PowerEditor --> ThemesConfig
    Scintilla --> ThemesConfig
```

---

## 5.4 Diagrama de Atividades (Busca com Regex)

Detalha o fluxo operacional da funcionalidade de busca de texto, contemplando a validação de expressões regulares e o destaque visual do resultado.

```mermaid
flowchart TD
    Start((Início)) --> A[Usuário abre janela Find/Replace]
    A --> B[Insere termo de busca]
    B --> C{Modo Regex ativado?}
    C -- Sim --> D{Expressão Regex é válida?}
    D -- Não --> E[Exibir mensagem de erro de sintaxe]
    E --> B
    D -- Sim --> F[Consultar buffer do Scintilla via Regex]
    C -- Não --> G[Consultar buffer do Scintilla por texto exato]
    F --> H{Encontrou correspondência?}
    G --> H
    H -- Sim --> I[Destacar texto com realce no editor]
    H -- Não --> J[Exibir aviso: Nenhum resultado encontrado]
    I --> End((Fim))
    J --> End
```

---

## 5.5 Diagrama de Sequência (Abrir Arquivo e Aplicar Estilos)

Ilustra a ordem cronológica das chamadas entre o usuário e os módulos internos ao abrir um arquivo e renderizar seu conteúdo com o tema ativo.

```mermaid
sequenceDiagram
    actor Usuario
    participant NPP as Notepad_plus
    participant Win32 as Win32 API (OS)
    participant Params as NppParameters
    participant Scintilla as ScintillaEditView

    Usuario->>NPP: Clica em "Arquivo > Abrir" (Ctrl+O)
    NPP->>Win32: Solicita caixa de diálogo de seleção
    Win32-->>Usuario: Exibe explorador de arquivos
    Usuario->>Win32: Seleciona arquivo e confirma
    Win32-->>NPP: Retorna caminho do arquivo (Path)
    NPP->>Win32: Lê conteúdo do arquivo no disco
    Win32-->>NPP: Retorna bytes do arquivo
    NPP->>Params: Consulta tema ativo e paleta de cores (XML)
    Params-->>NPP: Retorna definições de estilo (fgColor / bgColor)
    NPP->>Scintilla: Carrega texto no buffer e aplica estilos/realce
    Scintilla-->>Usuario: Renderiza texto colorido na tela
```

---

## 5.6 Correspondências entre UML e Código Concreto
1. **Classe `Notepad_plus` (Diagramas de Classes e Sequência)** → `PowerEditor/src/Notepad_plus.cpp` e `PowerEditor/src/Notepad_plus.h` (classe controladora principal que coordena a janela, abertura/salvamento de arquivos e alternância de temas).
2. **Classe `ScintillaEditView` (Diagramas de Classes e Sequência)** → `PowerEditor/src/ScintillaComponent/ScintillaEditView.cpp` (encapsula o componente Scintilla, aplicando *syntax highlighting*, cores de fonte e realce de linha/seleção).
3. **Classe `FindReplaceDlg` (Diagramas de Classes e Atividades)** → `PowerEditor/src/ScintillaComponent/FindReplaceDlg.cpp` (implementa a interface e a lógica de busca e substituição, incluindo o tratamento de expressões regulares).
4. **Classe `NppParameters` (Diagramas de Classes e Sequência)** → `PowerEditor/src/NppParameters.cpp` (gerencia o carregamento de preferências do usuário, estado do *Dark Mode* e leitura dos arquivos XML de estilos).
5. **Pacote `Themes & Config` (Diagrama de Pacotes)** → `PowerEditor/installer/themes/DarkModeDefault.xml` e `PowerEditor/src/stylers.model.xml` (arquivos XML concretos que definem as cores de texto e de fundo do realce utilizadas pelo editor).