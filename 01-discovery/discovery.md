## 1. Escolha do Software
* **Software analisado:** Notepad++
* **Repositório oficial:** https://github.com/notepad-plus-plus/notepad-plus-plus
* **Justificativa da escolha:** Projeto maduro e amplamente utilizado, hospedado no GitHub com código-fonte aberto em C++, licença claramente definida (GPL), extenso histórico de commits, issues, pull requests e documentação ativa, apresentando tamanho e complexidade adequados para investigação em Engenharia de Software.
## 2. O que é o software?

### Problema que resolve
Atende à necessidade de um editor de textos e códigos-fonte leve, rápido e extensível para Windows, consumindo poucos recursos de hardware e oferecendo recursos avançados em comparação ao Bloco de Notas padrão do sistema operacional.
### Público-alvo e Principais Usuários
* **Público-alvo:** Profissionais de tecnologia e usuários avançados do sistema operacional Windows que manipulam arquivos de texto, código-fonte, logs ou configurações com frequência.
* **Principais usuários:** Programadores, desenvolvedores web/backend, analistas de dados, administradores de sistemas (sysadmins) e usuários comuns que buscam uma alternativa robusta ao Bloco de Notas.

### Principais Funcionalidades
* Destaque de sintaxe (*syntax highlighting*) configurável para dezenas de linguagens de programação.
* Busca e substituição avançada com suporte a Expressões Regulares (Regex).
* Edição de múltiplos arquivos em abas e recuperação de sessão (*Session Snapshot*).
* Gravação e reprodução de macros de edição.
* Suporte à expansão de recursos por meio de plugins.
* Personalização visual por temas e suporte nativo ao Modo Escuro (*Dark Mode*).

### Tecnologias Utilizadas
* **Linguagem principal:** C++ (com uso da STL).
* **Interface e sistema:** Win32 API.
* **Motor de edição:** Componente Scintilla (e biblioteca Lexilla para realce de sintaxe).

### Licença
* **GNU General Public License (GPL) Versão 3, 29 June 2007** —  arquivo [`LICENSE`](https://github.com/notepad-plus-plus/notepad-plus-plus/blob/master/LICENSE)
### Versão / Release Analisada
* **Versão:** `[v8.9.9.1]` (arquitetura x64).
* **Evidência:** `[https://github.com/notepad-plus-plus/notepad-plus-plus/blob/master/PowerEditor/src/resource.h]`

---

## 3. Personas e Jobs to Be Done (JTBD)

### Persona 1: Carlos — Desenvolvedor Backend Sênior
* **Contexto:** Trabalha com sistemas distribuídos e frequentemente precisa inspecionar arquivos de log extensos e scripts de configuração em servidores Windows, inclusive durante plantões noturnos.
* **Job to Be Done (JTBD):** Quando ocorre um erro em produção durante a madrugada, eu quero abrir rapidamente um arquivo de log extenso usando uma interface em Modo Escuro com boa legibilidade, para buscar códigos de erro específicos sem que o editor trave meu computador nem cause fadiga visual.

### Persona 2: Ana — Analista de Dados
* **Contexto:** Lida diariamente com grandes volumes de arquivos CSV e planilhas exportadas de sistemas legados que chegam com formatação inconsistente.
* **Job to Be Done (JTBD):** Quando extraio relatórios mal formatados de um sistema legado, eu quero usar busca e substituição com expressões regulares (Regex), para limpar e padronizar o CSV rapidamente antes de importá-lo para o banco de dados.