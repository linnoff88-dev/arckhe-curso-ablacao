# ê¢Åâê¯Â¸Â Auditoria de AblaêÂ§êÂ£o ê¢â¬â curso ARCKHê

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


Curso HTML self-contained (formato ARCKHê AI dark êÂ¢mbar, camada de aprendizagem v2) que ensina a auditar e enxugar a prêÂ³pria configuraêÂ§êÂ£o do Claude Code ê¢â¬â `CLAUDE.md`, skills e hooks ê¢â¬â pelo mêÂ©todo de **ablaêÂ§êÂ£o**.

**Curso online:** https://linnoff88-dev.github.io/

> Toda linha da sua configuraêÂ§êÂ£o êÂ© **culpada de complexidade atêÂ© provar utilidade**.
> Mas o objetivo nêÂ£o êÂ© cortar o mêÂ¡ximo: êÂ© maximizar **qualidade + autonomia + verificabilidade êÂ· complexidade**.

## Para quem

Quem **jêÂ¡ usa Claude Code** e acumulou config prêÂ³pria. NêÂ£o êÂ© curso de introduêÂ§êÂ£o ao Claude Code.

**PrêÂ©-requisitos:** Claude Code em uso; pelo menos um `CLAUDE.md` (global ou de projeto) e/ou skills prêÂ³prias; noêÂ§êÂ£o bêÂ¡sica de git e terminal.

## Estrutura

4 trilhas êÂ· 8 mêÂ³dulos êÂ· 48 têÂ³picos êÂ· ~6h30

| Trilha | MêÂ³dulos | Pergunta que responde |
|---|---|---|
| **1. Por que apagar** (emerald) | 1.1 ConfiguraêÂ§êÂ£o envelhece êÂ· 1.2 O mêÂ©todo de ablaêÂ§êÂ£o | Por que uma config que funcionava virou peso morto? |
| **2. Como diagnosticar** (blue) | 2.1 A taxonomia êÂ· 2.2 De microgerenciamento a critêÂ©rio e verificaêÂ§êÂ£o | Como dizer o que fica, o que sai e o que precisa de teste? |
| **3. Auditar de verdade** (purple) | 3.1 Rodando a skill `audit-ablacao` êÂ· 3.2 Do relatêÂ³rio aos cortes | Como rodar a auditoria e transformar o relatêÂ³rio em cortes seguros? |
| **4. Provar e manter** (amber) | 4.1 O plano de ablaêÂ§êÂ£o A/B/C êÂ· 4.2 O ciclo contêÂ­nuo | Como provar que a versêÂ£o mêÂ­nima nêÂ£o piorou ê¢â¬â e manter assim? |

Cada mêÂ³dulo tem 6 têÂ³picos, exercêÂ­cio prêÂ¡tico na **sua prêÂ³pria config** e critêÂ©rio de saêÂ­da verificêÂ¡vel.

## Projeto final

Quatro entregêÂ¡veis sobre a sua configuraêÂ§êÂ£o: (1) relatêÂ³rio da skill com as 10 seêÂ§êÂµes; (2) `CLAUDE.md` antes/depois com diff; (3) tabela A/B/C com ê¢â°Â¥2 tarefas reais; (4) polêÂ­tica de ablaêÂ§êÂ£o pessoal.

**AprovaêÂ§êÂ£o:** os 4 itens existem; toda remoêÂ§êÂ£o aplicada tem trecho citado + risco + como testar; toda instruêÂ§êÂ£o devolvida tem falha repetida registrada; a versêÂ£o final tem pelo menos uma verificaêÂ§êÂ£o objetiva onde antes nêÂ£o havia nenhuma.

## Skill que o curso ensina a usar

[`linnoff88-dev/audit-ablacaocc`](https://github.com/linnoff88-dev/audit-ablacaocc) ê¢â¬â skill de diagnêÂ³stico (somente leitura) que audita `CLAUDE.md`, skills e hooks, classifica cada instruêÂ§êÂ£o e propêÂµe uma versêÂ£o mêÂ­nima, sem tocar em nenhum arquivo.

## Estrutura de arquivos

```
arckhe-curso-ablacao/
ê¢âÅê¢ââ¬ê¢ââ¬ index.html                  # landing do curso
ê¢âÅê¢ââ¬ê¢ââ¬ assets/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ learn.css               # camada de aprendizagem (temas, prose, controles)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ learn.js                # window.ARCKHê (progresso, dêÂºvida, notas, jornada)
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ curso.css               # base v1 + light mode completo
ê¢âÅê¢ââ¬ê¢ââ¬ curso/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ trilha1/  index.html + modulo-1-1.html + modulo-1-2.html
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ trilha2/  index.html + modulo-2-1.html + modulo-2-2.html
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ trilha3/  index.html + modulo-3-1.html + modulo-3-2.html
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ trilha4/  index.html + modulo-4-1.html + modulo-4-2.html
ê¢âÅê¢ââ¬ê¢ââ¬ capa/capa.png               # capa 1280x720
ê¢âÅê¢ââ¬ê¢ââ¬ doc/                        # plano do curso, contrato de pêÂ¡gina e material de base
ê¢ââê¢ââ¬ê¢ââ¬ .github/workflows/pages.yml # deploy do GitHub Pages via Actions
```

Sem build, sem backend, sem framework: HTML + Tailwind via CDN + JS inline. Abre atêÂ© em `file://`.

## CrêÂ©ditos

MêÂ©todo e visêÂ£o: **Boris Cherny** (Anthropic), palestra na Y Combinator sobre o corte de 80% do prompt de sistema do Claude Code. Resumos e material de base em [`doc/`](doc/). Curso montado pelo ARCKHê no formato `formato-curso-v2`.

<!-- ARCKHê-backlink:v1 -->
## Mais no ARCKHê AI

- [Ficha completa deste curso](https://www.ARCKHê AI/cursos/234-auditoria-de-ablacao-enxugue-seu-claude-code-sem-perder-qualidade/)
- [Guia: como aprender inteligêÂªncia artificial](https://www.ARCKHê AI/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.ARCKHê AI/cursos/)
<!-- /ARCKHê-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>