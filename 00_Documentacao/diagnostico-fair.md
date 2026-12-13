# Diagnóstico FAIR e Estratégia de Abertura — Projeto MAEA

## 1. Avaliação das Quatro Dimensões FAIR

* **Encontrabilidade (Findable):**
  * *Potencialidades:* Uso de código hierárquico único e inequívoco (`MAEA.DOC.06.000x`) que vincula o item físico, os dois arquivos de imagem (frente e verso), a linha da tabela de catalogação e a nota analítica no Obsidian.
  * *Limitações:* O acervo ainda está em fase de catalogação interna e não possui identificadores persistentes externos (como DOI ou Handle) publicados em portal institucional.

* **Acessibilidade (Accessible):**
  * *Potencialidades:* Os metadados descritivos (`tabela-catalogacao-maea.csv`) e o manual de procedimentos estão abertos publicamente no GitHub em texto simples.
  * *Limitações:* As imagens digitalizadas (`MAEA.DOC.06.000x`) não podem ser hospedadas livremente no GitHub por limites técnicos de armazenamento e por dependerem da política de difusão e autorização de uso de imagem do MAEA/UFJF.

* **Interoperabilidade (Interoperable):**
  * *Potencialidades:* Adoção de formatos abertos e não proprietários (`.csv` em UTF-8, `.md` e `.bib`), garantindo que a tabela de catalogação possa ser importada futuramente para sistemas de gestão museológica ou repositórios digitais (como Tainacan, AtoM ou Omeka) sem perda de dados.
  * *Limitações:* Os campos `Assunto` e `Descrição` ainda utilizam linguagem natural livre, carecendo de integração com vocabulários controlados formais da museologia/arquivologia.

* **Reutilização (Reusable):**
  * *Potencialidades:* Documentação explícita das regras de preenchimento (ex.: critério de que verso em branco indica aquisição de coleção pelo próprio Franz) e preservação da relação entre frente e verso, permitindo que futuros pesquisadores compreendam como os dados foram produzidos.
  * *Limitações:* Necessidade de distinguir claramente na coluna `Descrição` o que é transcrição literal, o que é tradução via IA e o que é descrição visual do catalogador.

---

## 2. Públicos Potenciais e Restrições

* **Públicos-alvo:** Equipe técnica e curatorial do MAEA (para gestão do acervo e remanejamento tipológico); historiadores interessados na trajetória do Prof. Franz, redes de sociabilidade e imigração/cultura germânica; e pesquisadores de humanidades digitais.
* **Limites Jurídicos e Institucionais:**
  * **Direitos de Propriedade e Custódia:** Os documentos pertencem ao acervo do MAEA/UFJF (doados à instituição). A reprodução integral das imagens exige autorização institucional.
  * **Privacidade e Correspondência Pessoal:** Como os cartões contêm mensagens pessoais (felicitações, notícias de parentes endereçadas ao Prof. Franz ou a terceiros), a disponibilização pública de transcrições integrais deve respeitar critérios éticos de privacidade de terceiros eventualmente mencionados.
