# Plano de curso ê¢â¬â Auditoria de AblaêÂ§êÂ£o: enxugue seu Claude Code sem perder qualidade

> Toda linha da sua configuraêÂ§êÂ£o êÂ© **culpada de complexidade atêÂ© provar utilidade.**

## Ficha do curso

| Item | DefiniêÂ§êÂ£o |
|---|---|
| **TêÂ­tulo** | Auditoria de AblaêÂ§êÂ£o ê¢â¬â enxugue seu `CLAUDE.md`, skills e hooks sem perder qualidade |
| **PêÂºblico** | Quem **jêÂ¡ usa Claude Code** no dia a dia e acumulou `CLAUDE.md`, skills e hooks prêÂ³prios ê¢â¬â do usuêÂ¡rio avanêÂ§ado ao dev. NêÂ£o êÂ© curso de introduêÂ§êÂ£o ao Claude Code. |
| **PrêÂ©-requisitos** | Ter o Claude Code instalado e em uso; ter pelo menos um `CLAUDE.md` (global ou de projeto) e/ou skills prêÂ³prias; noêÂ§êÂ£o bêÂ¡sica de git e terminal. |
| **Objetivo geral** | Ao final, o aluno sabe **diagnosticar** a prêÂ³pria configuraêÂ§êÂ£o de agente (classificar cada instruêÂ§êÂ£o, achar peso morto, redundêÂ¢ncia e microgerenciamento), **propor uma versêÂ£o mêÂ­nima** e **provar por teste de ablaêÂ§êÂ£o** que a versêÂ£o mêÂ­nima nêÂ£o perdeu qualidade ê¢â¬â repetindo isso a cada lanêÂ§amento de modelo. |
| **Base** | Palestra de Boris Cherny (Y Combinator, "cortamos 80% do prompt do Claude Code") + skill `audit-ablacao` (somente diagnêÂ³stico) deste repositêÂ³rio. |
| **Formato** | Curso HTML ARCKHê em **trilhas ê¢â â mêÂ³dulos**, cada mêÂ³dulo com: objetivo, conteêÂºdo, exercêÂ­cio prêÂ¡tico e **critêÂ©rio de saêÂ­da verificêÂ¡vel**. CompatêÂ­vel com `formato-curso-v2` e `formato-curso-v5` (no v5, os mêÂ³dulos 3 e 5 precisam de simplificaêÂ§êÂ£o de vocabulêÂ¡rio e mais analogias). |
| **Carga estimada** | ~6 h de conteêÂºdo + ~4 h de prêÂ¡tica na prêÂ³pria config (total ~10 h, distribuêÂ­vel em 1 semana). |
| **Fio condutor** | Uma **config real do aluno** (a global `~/.claude/` ou a de um projeto) atravessa o curso inteiro: êÂ© auditada no mêÂ³dulo 5, cortada no 6, testada no 7 e colocada em ciclo no 8. |
| **Regra do curso** | Assim como a skill, o curso **nêÂ£o manda apagar nada por impulso**: primeiro diagnêÂ³stico, depois proposta, depois teste ê¢â¬â a aplicaêÂ§êÂ£o êÂ© sempre decisêÂ£o consciente do aluno. |

---

## Mapa das trilhas

| Trilha | MêÂ³dulos | Pergunta que responde |
|---|---|---|
| **1. Por que apagar** | 1, 2 | Por que uma config que funcionava virou peso morto ê¢â¬â e como a Anthropic lidou com isso? |
| **2. Como diagnosticar** | 3, 4 | Como olhar linha por linha e dizer o que fica, o que sai e o que precisa de teste? |
| **3. Como auditar de verdade** | 5, 6 | Como rodar a auditoria na minha config e transformar o relatêÂ³rio em cortes seguros? |
| **4. Como provar e manter** | 7, 8 | Como provar que a versêÂ£o mêÂ­nima nêÂ£o piorou ê¢â¬â e nêÂ£o deixar o sedimento voltar? |

---

## Trilha 1 ê¢â¬â Por que apagar

### MêÂ³dulo 1 ê¢â¬â ConfiguraêÂ§êÂ£o envelhece

**Objetivo:** entender que cada instruêÂ§êÂ£o êÂ© o conserto da fraqueza de um modelo especêÂ­fico e por que ela vira peso morto quando o modelo muda.

**ConteêÂºdo:**
- Quem êÂ© Boris Cherny e o contexto da palestra (YC, um dia apêÂ³s o Opus 5).
- O harness do Claude Code nunca estêÂ¡ pronto: prompt de sistema, ferramentas e prompts de ferramenta mudam a cada modelo.
- O corte de **80% do prompt de sistema** ê¢â¬â o que saiu (correêÂ§êÂµes de comportamento) e o que ficou (seguranêÂ§a, permissêÂµes, anêÂ¡lise estêÂ¡tica, interface).
- O custo composto de uma linha zumbi: contexto queimado em toda execuêÂ§êÂ£o, autonomia reduzida, comportamento inconsistente, regra que ninguêÂ©m ousa apagar.
- Tabela "sintoma ê¢â â o que costuma ser" (CLAUDE.md de 300 linhas, regra em 3 lugares, skill que ensina a pensar, passo a passo de 12 etapas, regras que se contradizem, nada dizendo como conferir).

**ExercêÂ­cio:** abrir o prêÂ³prio `~/.claude/CLAUDE.md` (e/ou o de um projeto) e marcar, êÂ  mêÂ£o, **trêÂªs instruêÂ§êÂµes que existem para corrigir um comportamento antigo** ê¢â¬â anotar para qual modelo/êÂ©poca cada uma foi escrita.

**CritêÂ©rio de saêÂ­da:** o aluno consegue apontar as trêÂªs linhas e dizer, para cada uma, "o que ela tenta evitar" e "quando ela nasceu".

---

### MêÂ³dulo 2 ê¢â¬â O mêÂ©todo de ablaêÂ§êÂ£o

**Objetivo:** dominar o ciclo de apagar e reconstruir com base em evidêÂªncia, nêÂ£o em previsêÂ£o.

**ConteêÂºdo:**
- AblaêÂ§êÂ£o como termo de pesquisa: remover para medir impacto.
- O conselho para o usuêÂ¡rio comum: **a cada ~6 meses e a cada lanêÂ§amento grande de modelo, apague `CLAUDE.md`, skills e hooks e veja o que o modelo faz sem eles.**
- A reconstruêÂ§êÂ£o em 4 etapas: apagar ê¢â â usar em **trabalho real** ê¢â â observar onde tropeêÂ§a ê¢â â devolver uma instruêÂ§êÂ£o **sêÂ³ depois de ver a mesma falha repetir**.
- Por que a disciplina: vocêÂª êÂ© pêÂ©ssimo previsor de qual linha o modelo precisa; cada linha mantida custa contexto sempre.
- Ferramentas de linha de base: flag de prompt de sistema na inicializaêÂ§êÂ£o e `CLAUDE_CODE_SIMPLE=1` (remove todos os prompts, inclusive das ferramentas). O achado contraintuitivo: sem prompts o modelo fica *ligeiramente mais inteligente*; os prompts existem para o produto se comportar como a pessoa espera.
- Evals tambêÂ©m envelhecem (1 a 3 geraêÂ§êÂµes de modelo) ê¢â¬â crie evals onde viu o modelo tropeêÂ§ar, aposente as saturadas.
- A regra de reintroduêÂ§êÂ£o (4 condiêÂ§êÂµes): falha real ê¢â â mesma classe se repete ê¢â â uma instruêÂ§êÂ£o especêÂ­fica resolve ê¢â â na forma mais curta possêÂ­vel.

**ExercêÂ­cio:** rodar uma tarefa real do prêÂ³prio trabalho com `CLAUDE_CODE_SIMPLE=1` (ou com o `CLAUDE.md` renomeado temporariamente) e registrar num arquivo `ablacao-diario.md`: o que foi bem, onde tropeêÂ§ou, e se o tropeêÂ§o se repetiu numa segunda tentativa.

**CritêÂ©rio de saêÂ­da:** diêÂ¡rio com pelo menos 1 tarefa real registrada, com "acertos / tropeêÂ§os / repetiu?" preenchidos. Nenhuma instruêÂ§êÂ£o devolvida ainda.

---

## Trilha 2 ê¢â¬â Como diagnosticar

### MêÂ³dulo 3 ê¢â¬â A taxonomia: o que cada linha êÂ©

**Objetivo:** classificar qualquer instruêÂ§êÂ£o de config em uma categoria e uma decisêÂ£o, com base nas 7 perguntas da skill.

**ConteêÂºdo:**
- As 10 categorias: `CONTEXTO` êÂ· `GUARDRAIL` êÂ· `CRITêâ°RIO DE QUALIDADE` êÂ· `VERIFICAêâ¡êÆO` êÂ· `INTEGRAêâ¡êÆO/FERRAMENTA` êÂ· `PROCEDIMENTO REPETêÂVEL` êÂ· `MICROGERENCIAMENTO` êÂ· `REDUNDêâNCIA` êÂ· `LEGADO/OBSOLETA` êÂ· `AMBêÂGUA/NêÆO COMPROVADA` ê¢â¬â com um exemplo real de cada.
- As 6 decisêÂµes: `KEEP` êÂ· `SIMPLIFY` êÂ· `MOVE` êÂ· `MERGE` êÂ· `TEST` êÂ· `REMOVE`. **Na dêÂºvida, `TEST`, nêÂ£o `KEEP`.**
- As 7 perguntas por instruêÂ§êÂ£o (o que evita/garante? o modelo atual ainda precisa? diz *o que* ou dirige *como pensar*? duplicada? limita autonomia? tem forma mais curta? o que quebra se sumir?).
- O que **nunca** cortar por reflexo: identidade do projeto, caminhos e fontes de verdade, branding, seguranêÂ§a, compliance, contratos de interface, integraêÂ§êÂµes, convenêÂ§êÂµes internas ê¢â¬â o modelo nêÂ£o infere isso sozinho.
- A funêÂ§êÂ£o-objetivo: nêÂ£o êÂ© "reduzir ao mêÂ¡ximo", êÂ© maximizar **qualidade + autonomia + verificabilidade êÂ· complexidade**.
- Sinais a procurar: passo a passo desnecessêÂ¡rio, regra duplicada entre `CLAUDE.md` e skills, skill grande demais, excesso de exemplos, formataêÂ§êÂ£o rêÂ­gida sem motivo, exceêÂ§êÂµes acumuladas, contradiêÂ§êÂµes, contexto global que serve a poucas tarefas, **verificaêÂ§êÂµes ausentes**.

**ExercêÂ­cio:** pegar 15 instruêÂ§êÂµes do prêÂ³prio `CLAUDE.md` e montar uma tabela `Trecho | Categoria | DecisêÂ£o | Pergunta que decidiu | O que quebra se sumir`.

**CritêÂ©rio de saêÂ­da:** tabela com 15 linhas, todas com categoria e decisêÂ£o; pelo menos uma linha em `TEST` (se nêÂ£o houver nenhuma, o aluno provavelmente estêÂ¡ fazendo `KEEP` por conforto).

---

### MêÂ³dulo 4 ê¢â¬â De microgerenciamento a critêÂ©rio + verificaêÂ§êÂ£o

**Objetivo:** reescrever instruêÂ§êÂµes do tipo "faêÂ§a A, depois B, depois C" como **objetivo + guardrails + critêÂ©rios de saêÂ­da + verificaêÂ§êÂ£o**, e entender por que verificaêÂ§êÂ£o êÂ© a alavanca que quase todo mundo erra.

**ConteêÂºdo:**
- O modo de falha mais comum (e mais frequente em quem tem anos de engenharia): especificaêÂ§êÂ£o excessiva. Funcionava com modelos antigos; hoje impede o caminho melhor.
- A conversêÂ£o canêÂ´nica: de "faêÂ§a A, depois B, depois C" para **"Produza X. Respeite Y. O resultado deve atingir Z. Verifique usando W. Escolha a estratêÂ©gia."**
- O template de prompt recomendado: Objetivo êÂ· Contexto êÂ· Guardrails êÂ· CritêÂ©rios de qualidade êÂ· VerificaêÂ§êÂ£o êÂ· Autonomia.
- **VerificaêÂ§êÂ£o:** prompt curto com um jeito real de o modelo conferir o prêÂ³prio trabalho vence prompt gigante sem verificaêÂ§êÂ£o. O exemplo da reescrita Electron ê¢â â Swift: rodar o original numa VM, screenshot, comparar pixel a pixel, nêÂ£o parar atêÂ© bater. Produzir ê¢â â observar ê¢â â comparar ê¢â â condiêÂ§êÂ£o de parada.
- "Mire acima do teto": dêÂª tarefa um pouco mais difêÂ­cil do que parece e reteste fracassos antigos a cada versêÂ£o.
- NêÂ­vel certo de instruêÂ§êÂ£o = o que vocêÂª daria a um colega de trabalho. Trabalhar com modelo êÂ© ciêÂªncia empêÂ­rica, nêÂ£o teêÂ³rica.
- NêÂ£o existe truque secreto: tarefa difêÂ­cil ê¢â â meios de verificar ê¢â â observar onde trava ê¢â â corrigir *aquilo* ê¢â â repetir.

**ExercêÂ­cio:** escolher a instruêÂ§êÂ£o mais "receita de bolo" da prêÂ³pria config (ou de uma skill prêÂ³pria) e reescrevêÂª-la em duas versêÂµes: (a) 50% menor, (b) mêÂ­nima com o template ê¢â¬â obrigatoriamente com um **passo de verificaêÂ§êÂ£o objetivo** (comando, teste, comparaêÂ§êÂ£o, checagem de arquivo).

**CritêÂ©rio de saêÂ­da:** as duas versêÂµes escritas lado a lado da original; a versêÂ£o mêÂ­nima tem uma verificaêÂ§êÂ£o que **um terceiro conseguiria executar** sem perguntar nada ao aluno.

---

## Trilha 3 ê¢â¬â Como auditar de verdade

### MêÂ³dulo 5 ê¢â¬â Rodando a skill `audit-ablacao`

**Objetivo:** instalar e rodar a skill na prêÂ³pria config e **ler** o relatêÂ³rio de 10 seêÂ§êÂµes sabendo o que cada seêÂ§êÂ£o pede de vocêÂª.

**ConteêÂºdo:**
- O que a skill faz (lêÂª, classifica, propêÂµe) e o que **nunca** faz (editar, mover, apagar, commitar) ê¢â¬â e por que auditoria que jêÂ¡ sai mexendo êÂ© auditoria em que vocêÂª nêÂ£o confia.
- Fronteira com `memory-audit`: memêÂ³ria da sessêÂ£o ê¢â°Â  configuraêÂ§êÂ£o do agente.
- InstalaêÂ§êÂ£o (global em `~/.claude/skills/audit-ablacao/` ou por projeto em `.claude/skills/`) e chamada: `/audit-ablacao` ou por gatilho em linguagem natural.
- Escopos que valem a pena: global (a cada ~6 meses / modelo novo), um projeto (`CLAUDE.md` > ~150 linhas), um conjunto de skills (3+ brigando pelo mesmo gatilho).
- Anatomia do relatêÂ³rio, seêÂ§êÂ£o a seêÂ§êÂ£o: 1 resumo executivo êÂ· 2 mêÂ©tricas (contagens e % de reduêÂ§êÂ£o) êÂ· 3 problemas por arquivo êÂ· 4 candidatas êÂ  remoêÂ§êÂ£o (com *como testar*) êÂ· 5 redundêÂ¢ncias e conflitos êÂ· 6 skills êÂ· 7 `CLAUDE.md` proposto êÂ· 8 skills propostas êÂ· 9 plano de ablaêÂ§êÂ£o A/B/C êÂ· 10 top 10 por impacto êÂ· risco.
- Como cobrar a skill: toda recomendaêÂ§êÂ£o cita arquivo e trecho; nada de opiniêÂ£o sobre arquivo nêÂ£o lido; "curto nêÂ£o êÂ© sempre melhor" ê¢â¬â cada remoêÂ§êÂ£o relevante vem com risco.
- Auditoria de skill: as 7 decisêÂµes (`KEEP` êÂ· `SIMPLIFY` êÂ· `MERGE` êÂ· `SPLIT` êÂ· `LOAD-ON-DEMAND` êÂ· `CONVERT-TO-CONTEXT` êÂ· `DELETE-CANDIDATE`) e as perguntas ("precisa existir?", "que problema recorrente resolve?", "caberia numa instruêÂ§êÂ£o curta?", "contêÂ©m coisas que o modelo jêÂ¡ faz sozinho?").

**ExercêÂ­cio:** rodar `/audit-ablacao` na config global (ou no projeto escolhido no mêÂ³dulo 1) pedindo saêÂ­da em `.md`; conferir 3 recomendaêÂ§êÂµes de `REMOVE` **abrindo o arquivo e o trecho citado** e anotar se concorda, discorda ou muda para `TEST`.

**CritêÂ©rio de saêÂ­da:** relatêÂ³rio salvo com as 10 seêÂ§êÂµes; para as 3 remoêÂ§êÂµes conferidas, uma frase de veredito cada, apontando arquivo:linha.

---

### MêÂ³dulo 6 ê¢â¬â Do relatêÂ³rio aos cortes: skills como unidade certa

**Objetivo:** transformar o Top 10 do relatêÂ³rio em mudanêÂ§as aplicadas com seguranêÂ§a, usando `MOVE`/`LOAD-ON-DEMAND` para skills como principal ferramenta de emagrecimento.

**ConteêÂºdo:**
- Por que aplicar **em outra sessêÂ£o/pedido**, separado da auditoria.
- Ordem de ataque: Top 10 por impacto êÂ· risco; primeiro redundêÂ¢ncias e conflitos (risco quase zero), depois legado, depois microgerenciamento ê¢â â critêÂ©rio, e por êÂºltimo o que ficou em `TEST`.
- **Skill êÂ© procedimento, nêÂ£o instruêÂ§êÂ£o global**: regra no `CLAUDE.md` êÂ© lida em 100% das execuêÂ§êÂµes; a mesma regra numa skill custa contexto sêÂ³ quando a tarefa êÂ© aquela.
- InvocaêÂ§êÂ£o direta (`/nome-da-skill`) elimina a loteria do gatilho e mata a necessidade de regra de roteamento no `CLAUDE.md`.
- Skill no projeto (`.claude/skills/`) versiona junto com o cêÂ³digo e nêÂ£o vaza para outros projetos.
- Os trêÂªs remêÂ©dios quando o modelo tropeêÂ§a: prompt melhor (instruêÂ§êÂ£o obscura) êÂ· **skill** (falta procedimento repetêÂ­vel) êÂ· MCP (falta contexto que ele nêÂ£o alcanêÂ§a). Escolher o remêÂ©dio certo evita o reflexo "mais uma regra no `CLAUDE.md`".
- Skill tem fronteira, nome e escopo: dêÂ¡ pra desativar e medir; "aquele parêÂ¡grafo do meio" nêÂ£o.
- Resultado esperado: `CLAUDE.md` sêÂ³ com o que êÂ© verdade **sempre** (identidade, guardrails, fontes de verdade, seguranêÂ§a); todo o resto vira skill.

**ExercêÂ­cio:** aplicar as 3 primeiras mudanêÂ§as do Top 10 (numa sessêÂ£o nova, com a config sob git para poder voltar), sendo pelo menos uma um `MOVE` de bloco procedimental do `CLAUDE.md` para uma skill; registrar antes/depois em linhas e em nêÂºmero de regras.

**CritêÂ©rio de saêÂ­da:** commit (ou snapshot) "antes" e "depois"; `CLAUDE.md` menor; a skill nova responde êÂ  invocaêÂ§êÂ£o direta e o comportamento da tarefa correspondente nêÂ£o mudou.

---

## Trilha 4 ê¢â¬â Como provar e manter

### MêÂ³dulo 7 ê¢â¬â O plano de ablaêÂ§êÂ£o A/B/C

**Objetivo:** provar por teste que a versêÂ£o mêÂ­nima nêÂ£o perdeu qualidade ê¢â¬â em tarefas reais, com critêÂ©rios comparêÂ¡veis.

**ConteêÂºdo:**
- As trêÂªs versêÂµes: **A** config atual êÂ· **B** simplificada (~50% menos instruêÂ§êÂµes) êÂ· **C** mêÂ­nima (contexto essencial + objetivo + guardrails + critêÂ©rios + verificaêÂ§êÂ£o).
- Escolher 5 a 10 tarefas **reais e representativas** do projeto ê¢â¬â nêÂ£o teste hipotêÂ©tico.
- O que medir em cada rodada: qualidade, aderêÂªncia, autonomia, nêÂºmero de correêÂ§êÂµes humanas, consistêÂªncia, tempo, uso desnecessêÂ¡rio de ferramentas, complexidade e **capacidade de o modelo verificar o prêÂ³prio trabalho**.
- Como registrar sem se enganar: mesma tarefa, mesmo modelo, mesmo prompt de entrada; anotar antes de olhar a resposta o que seria "bom".
- Ler o resultado: onde C empatou com A, a instruêÂ§êÂ£o era peso morto; onde C piorou de forma **repetida**, aplique a regra de reintroduêÂ§êÂ£o (e devolva na forma mais curta).
- Evals pessoais: cada falha observada vira um caso do seu conjunto; aposente evals que o modelo saturou.

**ExercêÂ­cio:** montar a grade A/B/C com 5 tarefas reais e rodar pelo menos 2 delas nas trêÂªs versêÂµes; preencher a tabela de comparaêÂ§êÂ£o.

**CritêÂ©rio de saêÂ­da:** tabela com ê¢â°Â¥2 tarefas êâ 3 versêÂµes preenchida; para cada instruêÂ§êÂ£o que voltou (se alguma voltou), a falha que a justificou estêÂ¡ registrada e se repetiu ao menos duas vezes.

---

### MêÂ³dulo 8 ê¢â¬â O ciclo contêÂ­nuo (e o que vem depois)

**Objetivo:** transformar a auditoria em rotina ê¢â¬â nêÂ£o em faxina heroica de uma vez sêÂ³.

**ConteêÂºdo:**
- O ciclo recomendado: rodar `/audit-ablacao` ê¢â â cortar Top 10 (sessêÂ£o separada) ê¢â â usar em trabalho real por dias ê¢â â anotar falhas e devolver sêÂ³ quando repetir ê¢â â repetir a cada ~6 meses ou lanêÂ§amento grande de modelo.
- Gatilhos de re-auditoria: modelo novo, `CLAUDE.md` passou de ~150 linhas, 3+ skills brigando pelo mesmo gatilho, "ninguêÂ©m sabe mais o que essa regra segura".
- Mentalidade: esqueêÂ§a pressupostos de modelos anteriores e da teoria de "o que deveria ser difêÂ­cil"; overengineering êÂ© o modo de falha recorrente do builder experiente.
- Onde ainda nêÂ£o estêÂ¡ resolvido (sistemas profundos, distribuêÂ­dos, verificaêÂ§êÂ£o visual fina) ê¢â¬â para calibrar expectativa, nêÂ£o para desistir.
- **BêÂ´nus (opcional):** loops e routines ê¢â¬â a Anthropic mantêÂ©m os prêÂ³prios produtos com 20ê¢â¬â30 routines diêÂ¡rias de **uma frase** (limpar cêÂ³digo morto, apagar testes inêÂºteis, unificar abstraêÂ§êÂµes duplicadas). A prêÂ³pria re-auditoria pode virar um lembrete/routine periêÂ³dica.

**ExercêÂ­cio:** escrever a "polêÂ­tica de ablaêÂ§êÂ£o" pessoal em ê¢â°Â¤10 linhas (quando re-auditar, o que nunca cortar, regra de reintroduêÂ§êÂ£o, onde ficam os diêÂ¡rios e evals) e colocêÂ¡-la **onde ela serêÂ¡ relida** ê¢â¬â como skill ou nota, nêÂ£o como mais um parêÂ¡grafo no `CLAUDE.md`.

**CritêÂ©rio de saêÂ­da:** polêÂ­tica escrita, com data da prêÂ³xima re-auditoria marcada; o `CLAUDE.md` final do curso êÂ© menor que o inicial e o aluno sabe dizer **por que cada linha restante sobreviveu**.

---

## Projeto final (avaliaêÂ§êÂ£o)

O aluno entrega, sobre a prêÂ³pria config:

1. RelatêÂ³rio da skill (10 seêÂ§êÂµes) ê¢â¬â mêÂ³dulo 5.
2. `CLAUDE.md` antes/depois com diff ê¢â¬â mêÂ³dulo 6.
3. Tabela A/B/C com ê¢â°Â¥2 tarefas reais ê¢â¬â mêÂ³dulo 7.
4. PolêÂ­tica de ablaêÂ§êÂ£o pessoal ê¢â¬â mêÂ³dulo 8.

**AprovaêÂ§êÂ£o:** os 4 itens existem; toda remoêÂ§êÂ£o aplicada tem trecho citado + risco + como testar; toda instruêÂ§êÂ£o devolvida tem falha repetida registrada; a versêÂ£o final tem pelo menos uma verificaêÂ§êÂ£o objetiva onde antes nêÂ£o havia nenhuma.

---

## Materiais de apoio (jêÂ¡ no repo)

| Material | Uso no curso |
|---|---|
| `SKILL.md` | MêÂ³dulos 3, 5, 6 ê¢â¬â texto-fonte da taxonomia e do relatêÂ³rio |
| `README.md` êÂ§1ê¢â¬âêÂ§7 | MêÂ³dulos 1, 2, 5, 6, 8 |
| `doc/boris_cherny_cutting_80_percent_claude_code_prompt_pt.md` | MêÂ³dulos 1, 2, 4, 8 (e bêÂ´nus routines) |
| `doc/recomendacao_pratica_prompts_skills.md` | MêÂ³dulo 4 (template de prompt) e 7 (A/B/C) |
| `doc/Prompt para auditar CLAUDE.md e Skills.md` | MêÂ³dulo 5 ê¢â¬â versêÂ£o longa da skill, para quem quer ver a origem |
| `doc/Texto colado(...).txt` | TranscriêÂ§êÂ£o da palestra ê¢â¬â leitura opcional |
| `guia/index.html` | Landing do projeto ê¢â¬â link de referêÂªncia |
| `capa/capa.png` | Capa do curso/card no portal |

Fora do escopo do curso: `README.md` êÂ§8 (receita de git/GitHub Pages/portal) ê¢â¬â êÂ© sobre publicar o repo, nêÂ£o sobre ablaêÂ§êÂ£o. Pode virar apêÂªndice de uma linha.

---

## SugestêÂ£o de vêÂ­deos por mêÂ³dulo (se for gerar com `videos-cursos-ARCKHê`)

Um vêÂ­deo curto (3ê¢â¬â6 min) por mêÂ³dulo + um de landing. Gancho de cada um:

1. "Sua config estêÂ¡ te deixando mais burro."
2. "Apague tudo. SêÂ©rio. Depois a gente conversa."
3. "10 tipos de linha ê¢â¬â e a maioria nêÂ£o merece ficar."
4. "Pare de dar receita: dêÂª o critêÂ©rio."
5. "Uma skill que audita e nêÂ£o toca em nada."
6. "Skill êÂ© onde a regra vai morar."
7. "A/B/C: prove que nêÂ£o piorou."
8. "AblaêÂ§êÂ£o nêÂ£o êÂ© faxina, êÂ© rotina."
