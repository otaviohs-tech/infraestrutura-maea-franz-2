# Workflow de Pesquisa — Acervo Documental MAEA (Prof. Franz)

## 1. Fluxograma do Procedimento de Catalogação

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

## 2. Pontos Críticos e Riscos de Perda de Proveniência

1. **Inversão de Frente e Verso na Digitalização:** Quando há erro técnico e a numeração salta (ex.: `0033` para `0035`), há risco de dissociar a imagem do verso de sua respectiva frente.
   * *Solução:* Conferência visual obrigatória antes de renomear os pares.
2. **Viés ou Erro na Tradução Automática (Alemão):** A escrita cursiva antiga (*Kurrentschrift* ou *Sütterlin*) ou abreviações pessoais podem gerar traduções imprecisas via IA.
   * *Solução:* Registrar na descrição quando a tradução for aproximada e manter a transcrição original sempre que legível.
3. **Risco de Perda de Contexto no Remanejamento:** Itens que não são cartões-postais (ex.: fotografias avulsas) serão transferidos para outros fundos/séries no futuro.
   * *Solução:* Catalogá-los provisoriamente sob o código `MAEA.DOC.06` antes da transferência, preservando o registro de que integravam o conjunto original doado pelo Prof. Franz.
