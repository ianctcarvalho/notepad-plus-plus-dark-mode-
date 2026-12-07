# 03 - Requisitos do Software

## 1. Requisitos Funcionais (RF)

* **RF01:** O sistema deve permitir buscar e substituir textos utilizando Expressões Regulares (Regex).
  * **Evidência:** `[https://github.com/ianctcarvalho/notepad-plus-plus-dark-mode-/blob/master/PowerEditor/src/ScintillaComponent/FindReplaceDlg.cpp]`
* **RF02:** O sistema deve fornecer destaque de sintaxe configurável para múltiplas linguagens de programação.
  * **Evidência:** `[https://github.com/ianctcarvalho/notepad-plus-plus-dark-mode-/blob/master/PowerEditor/src/langs.model.xml]`
* **RF03:** O sistema deve permitir a expansão de funcionalidades por meio de plugins.
  * **Evidência:** `[https://github.com/ianctcarvalho/notepad-plus-plus-dark-mode-/tree/master/PowerEditor/src/MISC/PluginsManager]`
* **RF04:** O sistema deve permitir ao usuário gravar e reproduzir macros de edição.
  * **Evidência:** `[https://github.com/ianctcarvalho/notepad-plus-plus-dark-mode-/blob/master/PowerEditor/src/Parameters.h]`

---

## 2. Requisitos Não Funcionais (RNF)

* **RNF01 (Desempenho):** O software deve apresentar inicialização rápida e baixo consumo de memória ao abrir arquivos extensos.
  * **Evidência:** Implementação nativa em C++ sobre a Win32 API (`PowerEditor/src/`).
* **RNF02 (Portabilidade):** O software deve suportar arquiteturas modernas do Windows (x86, x64 e ARM64).
  * **Evidência:** `[INSERIR LINK DA ABA RELEASES MOSTRANDO OS BINÁRIOS POR ARQUITETURA]`
* **RNF03 (Licenciamento):** O código-fonte deve respeitar os termos de software livre sob licença GPL.
  * **Evidência:** Arquivo [`LICENSE`](https://github.com/ianctcarvalho/notepad-plus-plus-dark-mode-/blob/master/LICENSE) na raiz do repositório.
* **RNF04 (Internacionalização):** A interface do usuário deve oferecer suporte a múltiplos idiomas.
  * **Evidência:** `[https://github.com/ianctcarvalho/notepad-plus-plus-dark-mode-/tree/master/PowerEditor/installer/nativeLang]`

---

## 3. Histórias de Usuário e Cenários de Teste

### HU01 — Ativação e persistência do Dark Mode
> **Como** desenvolvedor, **quero** ativar o Dark Mode, **para** reduzir o cansaço visual durante longas sessões de leitura e edição.

* **Cenário 1 (Ativação imediata):**
  * **Dado que** o Notepad++ está aberto no tema claro,
  * **Quando** eu acesso *Configurações > Preferências > Modo Escuro* e marco "Habilitar modo escuro",
  * **Então** a interface deve alternar para o esquema de cores escuro imediatamente, sem exigir reinicialização.
* **Cenário 2 (Persistência da preferência):**
  * **Dado que** o Modo Escuro está habilitado no editor,
  * **Quando** eu fecho e abro o Notepad++ novamente,
  * **Então** o aplicativo deve iniciar mantendo o Modo Escuro ativo.

### HU02 — Busca e substituição com Regex
> **Como** analista de dados, **quero** buscar e substituir padrões usando Regex, **para** padronizar formatos em arquivos de texto e CSV rapidamente.

* **Cenário 1 (Busca com padrão válido):**
  * **Dado que** existe um arquivo aberto contendo datas com anos de 4 dígitos,
  * **Quando** eu abro a janela de busca, seleciono o modo "Expressão regular" e busco por `[0-9]{4}`,
  * **Então** o editor deve localizar e destacar as ocorrências correspondentes no texto.
* **Cenário 2 (Expressão regular inválida):**
  * **Dado que** o modo "Expressão regular" está selecionado na janela de busca,
  * **Quando** eu informo um padrão sintaticamente inválido (ex: `[0-9`),
  * **Então** o editor não deve travar e deve indicar que a expressão regular é inválida.

### HU03 — Recuperação de sessão (Session Snapshot)
> **Como** administrador de sistemas, **quero** que abas não salvas sejam mantidas temporariamente entre sessões, **para** não perder anotações rápidas ou trechos de scripts.

* **Cenário 1 (Restauração após fechamento):**
  * **Dado que** a opção de backup/snapshot de sessão está ativa e há uma aba com texto não salvo,
  * **Quando** eu fecho e abro o Notepad++ novamente,
  * **Então** a aba temporária deve ser restaurada com o conteúdo intacto.
* **Cenário 2 (Fechamento com opção desativada):**
  * **Dado que** o snapshot de sessão está desativado nas preferências e há uma aba modificada não salva,
  * **Quando** eu tento fechar o Notepad++,
  * **Então** o editor deve solicitar confirmação para salvar ou descartar as alterações antes de encerrar.

### HU04 — Legibilidade e usabilidade no Modo Escuro (Evolução Proposta)
> **Como** usuário do Modo Escuro, **quero** que impressão, realces de sintaxe e cursores de múltipla seleção mantenham contraste adequado, **para** trabalhar sem perda de legibilidade.

* **Cenário 1 (Impressão legível no Dark Mode — Issue #15702):**
  * **Dado que** o Modo Escuro está ativo e há um documento com código aberto,
  * **Quando** eu solicito a impressão do documento,
  * **Então** o texto impresso deve utilizar alto contraste (texto escuro sobre fundo claro) em vez de cores claras ilegíveis.
* **Cenário 2 (Visibilidade de múltiplos cursores — Issue #14619):**
  * **Dado que** o tema `DarkModeDefault` está ativo e a edição múltipla está habilitada,
  * **Quando** eu posiciono múltiplos cursores segurando `Ctrl` e clicando em diferentes linhas,
  * **Então** todos os cursores adicionais devem ser claramente visíveis sobre o fundo escuro.