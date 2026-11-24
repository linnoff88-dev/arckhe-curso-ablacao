# Plano de curso â€” Auditoria de AblaÃ§Ã£o: enxugue seu Claude Code sem perder qualidade

> Toda linha da sua configuraÃ§Ã£o Ã© **culpada de complexidade atÃ© provar utilidade.**

## Ficha do curso

| Item | DefiniÃ§Ã£o |
|---|---|
| **TÃ­tulo** | Auditoria de AblaÃ§Ã£o â€” enxugue seu `CLAUDE.md`, skills e hooks sem perder qualidade |
| **PÃºblico** | Quem **jÃ¡ usa Claude Code** no dia a dia e acumulou `CLAUDE.md`, skills e hooks prÃ³prios â€” do usuÃ¡rio avanÃ§ado ao dev. NÃ£o Ã© curso de introduÃ§Ã£o ao Claude Code. |
| **PrÃ©-requisitos** | Ter o Claude Code instalado e em uso; ter pelo menos um `CLAUDE.md` (global ou de projeto) e/ou skills prÃ³prias; noÃ§Ã£o bÃ¡sica de git e terminal. |
| **Objetivo geral** | Ao final, o aluno sabe **diagnosticar** a prÃ³pria configuraÃ§Ã£o de agente (classificar cada instruÃ§Ã£o, achar peso morto, redundÃ¢ncia e microgerenciamento), **propor uma versÃ£o mÃ­nima** e **provar por teste de ablaÃ§Ã£o** que a versÃ£o mÃ­nima nÃ£o perdeu qualidade â€” repetindo isso a cada lanÃ§amento de modelo. |
| **Base** | Palestra de Boris Cherny (Y Combinator, "cortamos 80% do prompt do Claude Code") + skill `audit-ablacao` (somente diagnÃ³stico) deste repositÃ³rio. |
| **Formato** | Curso HTML ARCKHÉ em **trilhas â†’ mÃ³dulos**, cada mÃ³dulo com: objetivo, conteÃºdo, exercÃ­cio prÃ¡tico e **critÃ©rio de saÃ­da verificÃ¡vel**. CompatÃ­vel com `formato-curso-v2` e `formato-curso-v5` (no v5, os mÃ³dulos 3 e 5 precisam de simplificaÃ§Ã£o de vocabulÃ¡rio e mais analogias). |
| **Carga estimada** | ~6 h de conteÃºdo + ~4 h de prÃ¡tica na prÃ³pria config (total ~10 h, distribuÃ­vel em 1 semana). |
| **Fio condutor** | Uma **config real do aluno** (a global `~/.claude/` ou a de um projeto) atravessa o curso inteiro: Ã© auditada no mÃ³dulo 5, cortada no 6, testada no 7 e colocada em ciclo no 8. |
| **Regra do curso** | Assim como a skill, o curso **nÃ£o manda apagar nada por impulso**: primeiro diagnÃ³stico, depois proposta, depois teste â€” a aplicaÃ§Ã£o Ã© sempre decisÃ£o consciente do aluno. |

---

## Mapa das trilhas

| Trilha | MÃ³dulos | Pergunta que responde |
|---|---|---|
| **1. Por que apagar** | 1, 2 | Por que uma config que funcionava virou peso morto â€” e como a Anthropic lidou com isso? |
| **2. Como diagnosticar** | 3, 4 | Como olhar linha por linha e dizer o que fica, o que sai e o que precisa de teste? |
| **3. Como auditar de verdade** | 5, 6 | Como rodar a auditoria na minha config e transformar o relatÃ³rio em cortes seguros? |
| **4. Como provar e manter** | 7, 8 | Como provar que a versÃ£o mÃ­nima nÃ£o piorou â€” e nÃ£o deixar o sedimento voltar? |

---

## Trilha 1 â€” Por que apagar

### MÃ³dulo 1 â€” ConfiguraÃ§Ã£o envelhece

**Objetivo:** entender que cada instruÃ§Ã£o Ã© o conserto da fraqueza de um modelo especÃ­fico e por que ela vira peso morto quando o modelo muda.

**ConteÃºdo:**
- Quem Ã© Boris Cherny e o contexto da palestra (YC, um dia apÃ³s o Opus 5).
- O harness do Claude Code nunca estÃ¡ pronto: prompt de sistema, ferramentas e prompts de ferramenta mudam a cada modelo.
- O corte de **80% do prompt de sistema** â€” o que saiu (correÃ§Ãµes de comportamento) e o que ficou (seguranÃ§a, permissÃµes, anÃ¡lise estÃ¡tica, interface).
- O custo composto de uma linha zumbi: contexto queimado em toda execuÃ§Ã£o, autonomia reduzida, comportamento inconsistente, regra que ninguÃ©m ousa apagar.
- Tabela "sintoma â†’ o que costuma ser" (CLAUDE.md de 300 linhas, regra em 3 lugares, skill que ensina a pensar, passo a passo de 12 etapas, regras que se contradizem, nada dizendo como conferir).

**ExercÃ­cio:** abrir o prÃ³prio `~/.claude/CLAUDE.md` (e/ou o de um projeto) e marcar, Ã  mÃ£o, **trÃªs instruÃ§Ãµes que existem para corrigir um comportamento antigo** â€” anotar para qual modelo/Ã©poca cada uma foi escrita.

**CritÃ©rio de saÃ­da:** o aluno consegue apontar as trÃªs linhas e dizer, para cada uma, "o que ela tenta evitar" e "quando ela nasceu".

---

### MÃ³dulo 2 â€” O mÃ©todo de ablaÃ§Ã£o

**Objetivo:** dominar o ciclo de apagar e reconstruir com base em evidÃªncia, nÃ£o em previsÃ£o.

**ConteÃºdo:**
- AblaÃ§Ã£o como termo de pesquisa: remover para medir impacto.
- O conselho para o usuÃ¡rio comum: **a cada ~6 meses e a cada lanÃ§amento grande de modelo, apague `CLAUDE.md`, skills e hooks e veja o que o modelo faz sem eles.**
- A reconstruÃ§Ã£o em 4 etapas: apagar â†’ usar em **trabalho real** â†’ observar onde tropeÃ§a â†’ devolver uma instruÃ§Ã£o **sÃ³ depois de ver a mesma falha repetir**.
- Por que a disciplina: vocÃª Ã© pÃ©ssimo previsor de qual linha o modelo precisa; cada linha mantida custa contexto sempre.
- Ferramentas de linha de base: flag de prompt de sistema na inicializaÃ§Ã£o e `CLAUDE_CODE_SIMPLE=1` (remove todos os prompts, inclusive das ferramentas). O achado contraintuitivo: sem prompts o modelo fica *ligeiramente mais inteligente*; os prompts existem para o produto se comportar como a pessoa espera.
- Evals tambÃ©m envelhecem (1 a 3 geraÃ§Ãµes de modelo) â€” crie evals onde viu o modelo tropeÃ§ar, aposente as saturadas.
- A regra de reintroduÃ§Ã£o (4 condiÃ§Ãµes): falha real â†’ mesma classe se repete â†’ uma instruÃ§Ã£o especÃ­fica resolve â†’ na forma mais curta possÃ­vel.

**ExercÃ­cio:** rodar uma tarefa real do prÃ³prio trabalho com `CLAUDE_CODE_SIMPLE=1` (ou com o `CLAUDE.md` renomeado temporariamente) e registrar num arquivo `ablacao-diario.md`: o que foi bem, onde tropeÃ§ou, e se o tropeÃ§o se repetiu numa segunda tentativa.

**CritÃ©rio de saÃ­da:** diÃ¡rio com pelo menos 1 tarefa real registrada, com "acertos / tropeÃ§os / repetiu?" preenchidos. Nenhuma instruÃ§Ã£o devolvida ainda.

---

## Trilha 2 â€” Como diagnosticar

### MÃ³dulo 3 â€” A taxonomia: o que cada linha Ã©

**Objetivo:** classificar qualquer instruÃ§Ã£o de config em uma categoria e uma decisÃ£o, com base nas 7 perguntas da skill.

**ConteÃºdo:**
- As 10 categorias: `CONTEXTO` Â· `GUARDRAIL` Â· `CRITÃ‰RIO DE QUALIDADE` Â· `VERIFICAÃ‡ÃƒO` Â· `INTEGRAÃ‡ÃƒO/FERRAMENTA` Â· `PROCEDIMENTO REPETÃVEL` Â· `MICROGERENCIAMENTO` Â· `REDUNDÃ‚NCIA` Â· `LEGADO/OBSOLETA` Â· `AMBÃGUA/NÃƒO COMPROVADA` â€” com um exemplo real de cada.
- As 6 decisÃµes: `KEEP` Â· `SIMPLIFY` Â· `MOVE` Â· `MERGE` Â· `TEST` Â· `REMOVE`. **Na dÃºvida, `TEST`, nÃ£o `KEEP`.**
- As 7 perguntas por instruÃ§Ã£o (o que evita/garante? o modelo atual ainda precisa? diz *o que* ou dirige *como pensar*? duplicada? limita autonomia? tem forma mais curta? o que quebra se sumir?).
- O que **nunca** cortar por reflexo: identidade do projeto, caminhos e fontes de verdade, branding, seguranÃ§a, compliance, contratos de interface, integraÃ§Ãµes, convenÃ§Ãµes internas â€” o modelo nÃ£o infere isso sozinho.
- A funÃ§Ã£o-objetivo: nÃ£o Ã© "reduzir ao mÃ¡ximo", Ã© maximizar **qualidade + autonomia + verificabilidade Ã· complexidade**.
- Sinais a procurar: passo a passo desnecessÃ¡rio, regra duplicada entre `CLAUDE.md` e skills, skill grande demais, excesso de exemplos, formataÃ§Ã£o rÃ­gida sem motivo, exceÃ§Ãµes acumuladas, contradiÃ§Ãµes, contexto global que serve a poucas tarefas, **verificaÃ§Ãµes ausentes**.

**ExercÃ­cio:** pegar 15 instruÃ§Ãµes do prÃ³prio `CLAUDE.md` e montar uma tabela `Trecho | Categoria | DecisÃ£o | Pergunta que decidiu | O que quebra se sumir`.

**CritÃ©rio de saÃ­da:** tabela com 15 linhas, todas com categoria e decisÃ£o; pelo menos uma linha em `TEST` (se nÃ£o houver nenhuma, o aluno provavelmente estÃ¡ fazendo `KEEP` por conforto).

---

### MÃ³dulo 4 â€” De microgerenciamento a critÃ©rio + verificaÃ§Ã£o

**Objetivo:** reescrever instruÃ§Ãµes do tipo "faÃ§a A, depois B, depois C" como **objetivo + guardrails + critÃ©rios de saÃ­da + verificaÃ§Ã£o**, e entender por que verificaÃ§Ã£o Ã© a alavanca que quase todo mundo erra.

**ConteÃºdo:**
- O modo de falha mais comum (e mais frequente em quem tem anos de engenharia): especificaÃ§Ã£o excessiva. Funcionava com modelos antigos; hoje impede o caminho melhor.
- A conversÃ£o canÃ´nica: de "faÃ§a A, depois B, depois C" para **"Produza X. Respeite Y. O resultado deve atingir Z. Verifique usando W. Escolha a estratÃ©gia."**
- O template de prompt recomendado: Objetivo Â· Contexto Â· Guardrails Â· CritÃ©rios de qualidade Â· VerificaÃ§Ã£o Â· Autonomia.
- **VerificaÃ§Ã£o:** prompt curto com um jeito real de o modelo conferir o prÃ³prio trabalho vence prompt gigante sem verificaÃ§Ã£o. O exemplo da reescrita Electron â†’ Swift: rodar o original numa VM, screenshot, comparar pixel a pixel, nÃ£o parar atÃ© bater. Produzir â†’ observar â†’ comparar â†’ condiÃ§Ã£o de parada.
- "Mire acima do teto": dÃª tarefa um pouco mais difÃ­cil do que parece e reteste fracassos antigos a cada versÃ£o.
- NÃ­vel certo de instruÃ§Ã£o = o que vocÃª daria a um colega de trabalho. Trabalhar com modelo Ã© ciÃªncia empÃ­rica, nÃ£o teÃ³rica.
- NÃ£o existe truque secreto: tarefa difÃ­cil â†’ meios de verificar â†’ observar onde trava â†’ corrigir *aquilo* â†’ repetir.

**ExercÃ­cio:** escolher a instruÃ§Ã£o mais "receita de bolo" da prÃ³pria config (ou de uma skill prÃ³pria) e reescrevÃª-la em duas versÃµes: (a) 50% menor, (b) mÃ­nima com o template â€” obrigatoriamente com um **passo de verificaÃ§Ã£o objetivo** (comando, teste, comparaÃ§Ã£o, checagem de arquivo).

**CritÃ©rio de saÃ­da:** as duas versÃµes escritas lado a lado da original; a versÃ£o mÃ­nima tem uma verificaÃ§Ã£o que **um terceiro conseguiria executar** sem perguntar nada ao aluno.

---

## Trilha 3 â€” Como auditar de verdade

### MÃ³dulo 5 â€” Rodando a skill `audit-ablacao`

**Objetivo:** instalar e rodar a skill na prÃ³pria config e **ler** o relatÃ³rio de 10 seÃ§Ãµes sabendo o que cada seÃ§Ã£o pede de vocÃª.

**ConteÃºdo:**
- O que a skill faz (lÃª, classifica, propÃµe) e o que **nunca** faz (editar, mover, apagar, commitar) â€” e por que auditoria que jÃ¡ sai mexendo Ã© auditoria em que vocÃª nÃ£o confia.
- Fronteira com `memory-audit`: memÃ³ria da sessÃ£o â‰  configuraÃ§Ã£o do agente.
- InstalaÃ§Ã£o (global em `~/.claude/skills/audit-ablacao/` ou por projeto em `.claude/skills/`) e chamada: `/audit-ablacao` ou por gatilho em linguagem natural.
- Escopos que valem a pena: global (a cada ~6 meses / modelo novo), um projeto (`CLAUDE.md` > ~150 linhas), um conjunto de skills (3+ brigando pelo mesmo gatilho).
- Anatomia do relatÃ³rio, seÃ§Ã£o a seÃ§Ã£o: 1 resumo executivo Â· 2 mÃ©tricas (contagens e % de reduÃ§Ã£o) Â· 3 problemas por arquivo Â· 4 candidatas Ã  remoÃ§Ã£o (com *como testar*) Â· 5 redundÃ¢ncias e conflitos Â· 6 skills Â· 7 `CLAUDE.md` proposto Â· 8 skills propostas Â· 9 plano de ablaÃ§Ã£o A/B/C Â· 10 top 10 por impacto Ã· risco.
- Como cobrar a skill: toda recomendaÃ§Ã£o cita arquivo e trecho; nada de opiniÃ£o sobre arquivo nÃ£o lido; "curto nÃ£o Ã© sempre melhor" â€” cada remoÃ§Ã£o relevante vem com risco.
- Auditoria de skill: as 7 decisÃµes (`KEEP` Â· `SIMPLIFY` Â· `MERGE` Â· `SPLIT` Â· `LOAD-ON-DEMAND` Â· `CONVERT-TO-CONTEXT` Â· `DELETE-CANDIDATE`) e as perguntas ("precisa existir?", "que problema recorrente resolve?", "caberia numa instruÃ§Ã£o curta?", "contÃ©m coisas que o modelo jÃ¡ faz sozinho?").

**ExercÃ­cio:** rodar `/audit-ablacao` na config global (ou no projeto escolhido no mÃ³dulo 1) pedindo saÃ­da em `.md`; conferir 3 recomendaÃ§Ãµes de `REMOVE` **abrindo o arquivo e o trecho citado** e anotar se concorda, discorda ou muda para `TEST`.

**CritÃ©rio de saÃ­da:** relatÃ³rio salvo com as 10 seÃ§Ãµes; para as 3 remoÃ§Ãµes conferidas, uma frase de veredito cada, apontando arquivo:linha.

---

### MÃ³dulo 6 â€” Do relatÃ³rio aos cortes: skills como unidade certa

**Objetivo:** transformar o Top 10 do relatÃ³rio em mudanÃ§as aplicadas com seguranÃ§a, usando `MOVE`/`LOAD-ON-DEMAND` para skills como principal ferramenta de emagrecimento.

**ConteÃºdo:**
- Por que aplicar **em outra sessÃ£o/pedido**, separado da auditoria.
- Ordem de ataque: Top 10 por impacto Ã· risco; primeiro redundÃ¢ncias e conflitos (risco quase zero), depois legado, depois microgerenciamento â†’ critÃ©rio, e por Ãºltimo o que ficou em `TEST`.
- **Skill Ã© procedimento, nÃ£o instruÃ§Ã£o global**: regra no `CLAUDE.md` Ã© lida em 100% das execuÃ§Ãµes; a mesma regra numa skill custa contexto sÃ³ quando a tarefa Ã© aquela.
- InvocaÃ§Ã£o direta (`/nome-da-skill`) elimina a loteria do gatilho e mata a necessidade de regra de roteamento no `CLAUDE.md`.
- Skill no projeto (`.claude/skills/`) versiona junto com o cÃ³digo e nÃ£o vaza para outros projetos.
- Os trÃªs remÃ©dios quando o modelo tropeÃ§a: prompt melhor (instruÃ§Ã£o obscura) Â· **skill** (falta procedimento repetÃ­vel) Â· MCP (falta contexto que ele nÃ£o alcanÃ§a). Escolher o remÃ©dio certo evita o reflexo "mais uma regra no `CLAUDE.md`".
- Skill tem fronteira, nome e escopo: dÃ¡ pra desativar e medir; "aquele parÃ¡grafo do meio" nÃ£o.
- Resultado esperado: `CLAUDE.md` sÃ³ com o que Ã© verdade **sempre** (identidade, guardrails, fontes de verdade, seguranÃ§a); todo o resto vira skill.

**ExercÃ­cio:** aplicar as 3 primeiras mudanÃ§as do Top 10 (numa sessÃ£o nova, com a config sob git para poder voltar), sendo pelo menos uma um `MOVE` de bloco procedimental do `CLAUDE.md` para uma skill; registrar antes/depois em linhas e em nÃºmero de regras.

**CritÃ©rio de saÃ­da:** commit (ou snapshot) "antes" e "depois"; `CLAUDE.md` menor; a skill nova responde Ã  invocaÃ§Ã£o direta e o comportamento da tarefa correspondente nÃ£o mudou.

---

## Trilha 4 â€” Como provar e manter

### MÃ³dulo 7 â€” O plano de ablaÃ§Ã£o A/B/C

**Objetivo:** provar por teste que a versÃ£o mÃ­nima nÃ£o perdeu qualidade â€” em tarefas reais, com critÃ©rios comparÃ¡veis.

**ConteÃºdo:**
- As trÃªs versÃµes: **A** config atual Â· **B** simplificada (~50% menos instruÃ§Ãµes) Â· **C** mÃ­nima (contexto essencial + objetivo + guardrails + critÃ©rios + verificaÃ§Ã£o).
- Escolher 5 a 10 tarefas **reais e representativas** do projeto â€” nÃ£o teste hipotÃ©tico.
- O que medir em cada rodada: qualidade, aderÃªncia, autonomia, nÃºmero de correÃ§Ãµes humanas, consistÃªncia, tempo, uso desnecessÃ¡rio de ferramentas, complexidade e **capacidade de o modelo verificar o prÃ³prio trabalho**.
- Como registrar sem se enganar: mesma tarefa, mesmo modelo, mesmo prompt de entrada; anotar antes de olhar a resposta o que seria "bom".
- Ler o resultado: onde C empatou com A, a instruÃ§Ã£o era peso morto; onde C piorou de forma **repetida**, aplique a regra de reintroduÃ§Ã£o (e devolva na forma mais curta).
- Evals pessoais: cada falha observada vira um caso do seu conjunto; aposente evals que o modelo saturou.

**ExercÃ­cio:** montar a grade A/B/C com 5 tarefas reais e rodar pelo menos 2 delas nas trÃªs versÃµes; preencher a tabela de comparaÃ§Ã£o.

**CritÃ©rio de saÃ­da:** tabela com â‰¥2 tarefas Ã— 3 versÃµes preenchida; para cada instruÃ§Ã£o que voltou (se alguma voltou), a falha que a justificou estÃ¡ registrada e se repetiu ao menos duas vezes.

---

### MÃ³dulo 8 â€” O ciclo contÃ­nuo (e o que vem depois)

**Objetivo:** transformar a auditoria em rotina â€” nÃ£o em faxina heroica de uma vez sÃ³.

**ConteÃºdo:**
- O ciclo recomendado: rodar `/audit-ablacao` â†’ cortar Top 10 (sessÃ£o separada) â†’ usar em trabalho real por dias â†’ anotar falhas e devolver sÃ³ quando repetir â†’ repetir a cada ~6 meses ou lanÃ§amento grande de modelo.
- Gatilhos de re-auditoria: modelo novo, `CLAUDE.md` passou de ~150 linhas, 3+ skills brigando pelo mesmo gatilho, "ninguÃ©m sabe mais o que essa regra segura".
- Mentalidade: esqueÃ§a pressupostos de modelos anteriores e da teoria de "o que deveria ser difÃ­cil"; overengineering Ã© o modo de falha recorrente do builder experiente.
- Onde ainda nÃ£o estÃ¡ resolvido (sistemas profundos, distribuÃ­dos, verificaÃ§Ã£o visual fina) â€” para calibrar expectativa, nÃ£o para desistir.
- **BÃ´nus (opcional):** loops e routines â€” a Anthropic mantÃ©m os prÃ³prios produtos com 20â€“30 routines diÃ¡rias de **uma frase** (limpar cÃ³digo morto, apagar testes inÃºteis, unificar abstraÃ§Ãµes duplicadas). A prÃ³pria re-auditoria pode virar um lembrete/routine periÃ³dica.

**ExercÃ­cio:** escrever a "polÃ­tica de ablaÃ§Ã£o" pessoal em â‰¤10 linhas (quando re-auditar, o que nunca cortar, regra de reintroduÃ§Ã£o, onde ficam os diÃ¡rios e evals) e colocÃ¡-la **onde ela serÃ¡ relida** â€” como skill ou nota, nÃ£o como mais um parÃ¡grafo no `CLAUDE.md`.

**CritÃ©rio de saÃ­da:** polÃ­tica escrita, com data da prÃ³xima re-auditoria marcada; o `CLAUDE.md` final do curso Ã© menor que o inicial e o aluno sabe dizer **por que cada linha restante sobreviveu**.

---

## Projeto final (avaliaÃ§Ã£o)

O aluno entrega, sobre a prÃ³pria config:

1. RelatÃ³rio da skill (10 seÃ§Ãµes) â€” mÃ³dulo 5.
2. `CLAUDE.md` antes/depois com diff â€” mÃ³dulo 6.
3. Tabela A/B/C com â‰¥2 tarefas reais â€” mÃ³dulo 7.
4. PolÃ­tica de ablaÃ§Ã£o pessoal â€” mÃ³dulo 8.

**AprovaÃ§Ã£o:** os 4 itens existem; toda remoÃ§Ã£o aplicada tem trecho citado + risco + como testar; toda instruÃ§Ã£o devolvida tem falha repetida registrada; a versÃ£o final tem pelo menos uma verificaÃ§Ã£o objetiva onde antes nÃ£o havia nenhuma.

---

## Materiais de apoio (jÃ¡ no repo)

| Material | Uso no curso |
|---|---|
| `SKILL.md` | MÃ³dulos 3, 5, 6 â€” texto-fonte da taxonomia e do relatÃ³rio |
| `README.md` Â§1â€“Â§7 | MÃ³dulos 1, 2, 5, 6, 8 |
| `doc/boris_cherny_cutting_80_percent_claude_code_prompt_pt.md` | MÃ³dulos 1, 2, 4, 8 (e bÃ´nus routines) |
| `doc/recomendacao_pratica_prompts_skills.md` | MÃ³dulo 4 (template de prompt) e 7 (A/B/C) |
| `doc/Prompt para auditar CLAUDE.md e Skills.md` | MÃ³dulo 5 â€” versÃ£o longa da skill, para quem quer ver a origem |
| `doc/Texto colado(...).txt` | TranscriÃ§Ã£o da palestra â€” leitura opcional |
| `guia/index.html` | Landing do projeto â€” link de referÃªncia |
| `capa/capa.png` | Capa do curso/card no portal |

Fora do escopo do curso: `README.md` Â§8 (receita de git/GitHub Pages/portal) â€” Ã© sobre publicar o repo, nÃ£o sobre ablaÃ§Ã£o. Pode virar apÃªndice de uma linha.

---

## SugestÃ£o de vÃ­deos por mÃ³dulo (se for gerar com `videos-cursos-ARCKHÉ`)

Um vÃ­deo curto (3â€“6 min) por mÃ³dulo + um de landing. Gancho de cada um:

1. "Sua config estÃ¡ te deixando mais burro."
2. "Apague tudo. SÃ©rio. Depois a gente conversa."
3. "10 tipos de linha â€” e a maioria nÃ£o merece ficar."
4. "Pare de dar receita: dÃª o critÃ©rio."
5. "Uma skill que audita e nÃ£o toca em nada."
6. "Skill Ã© onde a regra vai morar."
7. "A/B/C: prove que nÃ£o piorou."
8. "AblaÃ§Ã£o nÃ£o Ã© faxina, Ã© rotina."
