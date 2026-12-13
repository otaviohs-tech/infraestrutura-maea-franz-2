# Infraestrutura Digital de Pesquisa — Acervo Documental MAEA (Cartões-Postais do Prof. Franz)

> Infraestrutura digital desenvolvida no âmbito da disciplina *História, Memória e Tecnologias Digitais* (Avaliação 4 – Percurso da Pesquisa).

---

## 1. Sobre o Projeto

* **Pesquisador:** Otávio Henrique de Souza
* **Instituição / Acervo:** Museu de Arqueologia e Etnologia Americana (MAEA/UFJF) — Fundo/Coleção Prof. Franz (`MAEA.DOC.06`).
* **Objeto de Investigação:** Conjunto de cartões-postais e materiais afins doados ao museu, pertencentes ao acervo pessoal do Prof. Franz.
* **Problema de Pesquisa e Objetivo:** Analisar a tipologia documental (distinguindo cartões-postais, fotografias e materiais afins), identificar destinatários (Prof. Franz ou terceiros) e estruturar uma infraestrutura digital de catalogação, preservação e acesso que garanta a proveniência dos itens e prepare sua futura disponibilização à comunidade de pesquisadores.

---

## 2. Arquitetura e Organização do Ambiente

A infraestrutura articula a gestão de metadados tabulares (**CSV/Planilhas**), a documentação metodológica e fichas analíticas (**Obsidian**) e o controle de histórico (**Git/GitHub**).

### Estrutura de Diretórios

```text
infraestrutura-maea-franz/
├── .gitignore                          # Bloqueia imagens em alta resolução e configs locais
├── README.md                           # Documentação principal e política de acesso
├── CHANGELOG.md                        # Registro das transformações entre a Aula 10 e a Aula 15
├── Avaliação 4 – Percurso da Pesquisa.md # Nota-índice central da avaliação no Obsidian
├── 00_Documentacao/
│   ├── workflow-pesquisa.md            # Fluxo de digitalização, renomeação, tradução e catalogação
│   ├── manual-catalogacao-maea.md      # Protocolo operacional de preenchimento e renomeação
│   └── diagnostico-fair.md             # Avaliação FAIR, públicos-alvo e restrições do acervo
├── 01_Acervo_Catalogacao/
│   ├── tabela-catalogacao-maea.csv     # Base principal de metadados (Código, Assunto, Descrição, etc.)
│   ├── fichas-itens/                   # Notas individuais (.md) para itens que exigem análise aprofundada
│   └── imagens-brutas/                 # [IGNORADA NO GIT] Arquivos digitais frente/verso (MAEA.DOC.06.000x)
├── 02_Bibliografia/
│   ├── referencias.bib                 # Bibliografia de apoio exportada do Zotero
│   └── fichamentos/                    # Notas de leitura sobre história institucional, imigração e museologia
└── 03_Analise_Percurso/
    ├── problemas-tipologicos.md        # Registro de itens que não são cartões-postais (remanejamento)
    ├── notas-traducao-alemao.md        # Critérios e revisão das traduções assistidas por IA
    └── plano-de-revisao.md             # Registro da revisão por pares (Aula 14)
```

### Convenções de Nomenclatura e Código Arquivístico

* **Código Institucional:** Segue o padrão `MAEA.DOC.06.000x` (`MAEA` = Museu; `DOC` = Acervo Documental; `06` = Série Cartão-Postal; `000x` = Identificador sequencial).
* **Arquivos Digitais (Imagens locais):** Organizados em pares (Frente e Verso), nomeados como `MAEA.DOC.06.0002` (Frente) e `MAEA.DOC.06.0002 (2)` (Verso).
* **Notas no Obsidian:** Seguem o código exato do item (`MAEA.DOC.06.0002.md`), garantindo vínculo direto entre a ficha descritiva, a linha na tabela CSV e os arquivos de imagem locais.

---

## 3. Fluxo de Trabalho (Workflow) e Versionamento

* **Workflow completo:** Documentado em [`00_Documentacao/workflow-pesquisa.md`](00_Documentacao/workflow-pesquisa.md), detalhando as etapas de conferência de pares digitalizados, identificação visual (Google Lens), tradução do alemão e inserção na tabela.
* **Histórico de Decisões:** O arquivo [`CHANGELOG.md`](CHANGELOG.md) registra as modificações estruturais realizadas desde o projeto inicial (Aula 10).

> **Nota metodológica:** O GitHub é empregado para **versionamento** — preservando o histórico auditável das regras de catalogação, correções de metadados e decisões metodológicas —, diferenciando-se do armazenamento institucional das imagens em alta resolução e dos backups de segurança.

### Diagrama do Procedimento de Catalogação

```mermaid
flowchart TD
    A[Acervo Físico Doado: Prof. Franz] --> B[Digitalização em Pares: Frente e Verso]
    B --> C{Conferência de Sequência}
    C -->|Salto numérico ex: 0033 -> 0035| D["Corrigir inversão: 0033(0X)=Verso / 0035=Frente"]
    C -->|Sequência normal| E["Renomear par: MAEA.DOC.06.000x e 000x (2)"]
    D --> E
    E --> F[Análise Visual e Textual]
    F --> G[Frente: Identificação de locais/objetos via Google Lens]
    F --> H[Verso: Leitura e tradução do Alemão com apoio de IA]
    G --> I[Preenchimento da Tabela: tabela-catalogacao-maea.csv]
    H --> I
    I --> J{Verificação de Tipologia}
    J -->|Cartão-Postal| K[Mantém na série MAEA.DOC.06]
    J -->|Fotografia / Outro material| L[Cataloga provisoriamente e sinaliza para remanejamento]
    K --> M[Notas de Análise e Contexto no Obsidian]
    L --> M
    N[Zotero: Bibliografia de apoio] --> M
    M --> O[Versionamento da Documentação e CSV no GitHub]
```

---

## 4. Política de Acesso, Abertura e Limitações (Princípios FAIR)

A avaliação completa da abertura do projeto encontra-se em [`00_Documentacao/diagnostico-fair.md`](00_Documentacao/diagnostico-fair.md).

* **Disponível neste repositório:** Manual de procedimentos, tabela de catalogação em formato aberto (`.csv`), notas analíticas sobre tipologia documental e referências bibliográficas (`.bib`).
* **Restrito / Fora do GitHub (`01_Acervo_Catalogacao/imagens-brutas/`):** As matrizes digitais das imagens (`MAEA.DOC.06.000x`) permanecem sob guarda local/institucional do MAEA e são bloqueadas via `.gitignore` devido ao peso dos arquivos binários e à necessidade de autorização institucional do museu para difusão pública de imagens do acervo.

---

## 5. Públicos Potenciais e Licença

* **Públicos-alvo:** Pesquisadores(as) da história da ciência, colecionismo, imigração alemã e museologia; equipe técnica do MAEA (para futuro remanejamento de tipologias); e estudantes de História.
* **Licença:** Os textos metodológicos, modelos de documentação e metadados descritivos produzidos pelo autor estão licenciados sob **Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)**, resguardados os direitos patrimoniais e de imagem do MAEA/UFJF sobre os documentos originais.
