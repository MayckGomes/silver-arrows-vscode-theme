<div align="center">

# 🏎️ Silver Arrows Carbon Dark

**Tema escuro para Visual Studio Code inspirado na engenharia e na paleta oficial da Mercedes-AMG PETRONAS F1.**

[![Version](https://img.shields.io/badge/version-1.3.0-00D2BE?style=for-the-badge&logo=visualstudiocode&logoColor=101417)](https://github.com/MayckGomes/silver-arrows-vscode-theme/releases)
[![License](https://img.shields.io/badge/license-MIT-0B1F2A?style=for-the-badge)](LICENSE)
[![Semantic Highlighting](https://img.shields.io/badge/Semantic_Highlighting-Enabled-27F4D2?style=for-the-badge)](#)

*Superfícies em fibra de carbono para conforto visual prolongado, combinadas com o Verde Petronas e acentos de telemetria de alto contraste.*

<br>

![Preview do Tema Silver Arrows Carbon Dark](https://raw.githubusercontent.com/MayckGomes/silver-arrows-vscode-theme/main/exemple.png)

</div>

---

## 🎯 Sobre o Tema

O **Silver Arrows Carbon Dark** foi projetado para longas sessões de desenvolvimento sem fadiga ocular, evitando o preto puro (`#000000`) em favor de tons profundos de carbono e azul-chumbo corporativo. 

Diferente de temas monocromáticos, a coloração de sintaxe utiliza **telemetria visual de alto contraste** e suporte nativo a **`semanticHighlighting`**, garantindo leitura rápida e distinção clara entre palavras-chave, módulos importados, classes, funções e dados em linguagens como **Python**, **Kotlin**, **Java**, **TypeScript** e **SQL**.

---

## 🎨 Paleta de Cores & Telemetria

### Superfícies & Interface (UI)

| Elemento | Referência | Hex |
| :--- | :--- | :--- |
| **Fundo do Editor** | F1 Carbon Black | `#101417` |
| **Activity Bar, Title Bar & Status Bar** | Mercedes Dark Navy | `#0B1F2A` |
| **Sidebar, Abas Inativas & Terminal** | Deep Carbon Slate | `#0D1318` |
| **Linha Ativa & Seleção** | Petronas Teal / Slate | `#1A2732` / `#00A19B` |
| **Cursor & Borda da Aba Ativa** | Petronas Green | `#00D2BE` |

### Destaques de Sintaxe (Code)

| Token / Elemento | Papel Visual | Cor | Hex |
| :--- | :--- | :--- | :--- |
| **Keywords, `import`, `def`, `class`** | Assinatura principal (Negrito) | Verde Petronas | `#00D2BE` |
| **Bibliotecas, Módulos & Pacotes** | Separação clara de imports | Índigo Claro | `#A5B4FC` |
| **Classes, Interfaces & Tipos** | Estrutura de dados | Amarelo Ouro | `#FACC15` |
| **Funções & Métodos** | Chamadas e ações | Azul Telemetria | `#38BDF8` |
| **Strings & Textos** | Leitura suave sem alerta visual | Verde Esmeralda | `#6EE7B7` |
| **Números, Booleanos & Constantes** | Valores literais e imutáveis | Laranja Âmbar | `#FB923C` |
| **Decorators & Annotations** | Metaprogramação (`@dataclass`, `@Override`) | Violeta Íris | `#C084FC` |
| **Parâmetros de Função** | Contexto de entrada (Itálico) | Azul Gelo | `#93C5FD` |
| **Variáveis & Propriedades** | Fluxo padrão do código | Silver Arrow | `#E5E5E5` / `#C8CCCE` |
| **Comentários & Docstrings** | Notas secundárias (Itálico) | Garage Gray | `#6D6E71` |

---

## 🚀 Instalação

### Opção 1: Via VS Code Marketplace
1. Abra o **Visual Studio Code**.
2. Acesse a aba de **Extensões** (`Ctrl + Shift + X`).
3. Pesquise por **`Silver Arrows Carbon Dark`**.
4. Clique em **Install** e selecione o tema.

### Opção 2: Via Arquivo `.vsix` (Offline / Releases)
1. Baixe o arquivo `.vsix` mais recente na aba [Releases](https://github.com/MayckGomes/silver-arrows-vscode-theme/releases).
2. Instale pelo terminal com o comando:
   ```bash
   code --install-extension silver-arrows-carbon-dark-1.3.0.vsix
