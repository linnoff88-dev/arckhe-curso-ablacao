# CONTRATO DE PêÂGINA ê¢â¬â curso "Auditoria de AblaêÂ§êÂ£o" (formato-curso-v2)

Todas as pêÂ¡ginas do curso copiam os blocos abaixo **verbatim**, trocando sêÂ³ o que estêÂ¡ marcado como `<<...>>`.

## Identidade

- `courseId` = `ablacao` êÂ· emoji = `ê¢Åâê¯Â¸Â` êÂ· nome = `Auditoria de AblaêÂ§êÂ£o`
- Trilhas: T1 emerald `Por que apagar` êÂ· T2 blue `Como diagnosticar` êÂ· T3 purple `Auditar de verdade` êÂ· T4 amber `Provar e manter`
- MêÂ³dulos: 1-1, 1-2, 2-1, 2-2, 3-1, 3-2, 4-1, 4-2 ê¢â¬â **6 têÂ³picos cada**
- `REL` = `.` na landing (`index.html` da raiz) êÂ· `../..` nas pêÂ¡ginas dentro de `curso/trilhaN/`

## BLOCO A ê¢â¬â `<head>` (anti-FOUC + manifesto + CSS). Copiar inteiro.

```html
<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="ARCKHÉ-course" content="ablacao">
  <title><<TITULO DA PAGINA>> | Auditoria de AblaêÂ§êÂ£o</title>
  <script>
  (function () {
    try {
      var html = document.documentElement;
      var DEF = { theme: 'ARCKHÉ-dark', font: 'inter', fontScale: 100, lineWidth: 68, leading: 1.7, accent: 'emerald' };
      function clone(o) { var r = {}; for (var x in o) r[x] = o[x]; return r; }
      var p = clone(DEF);
      try {
        var raw = localStorage.getItem('ARCKHÉ.prefs');
        if (raw) { var parsed = JSON.parse(raw); if (parsed && typeof parsed === 'object') { for (var k in DEF) if (parsed[k] != null) p[k] = parsed[k]; } }
        else { var legacy = localStorage.getItem('theme'); if (legacy === 'light') p.theme = 'claro'; else if (legacy === 'dark') p.theme = 'ARCKHÉ-dark'; }
      } catch (e) { p = clone(DEF); }
      var THEMES = { 'ARCKHÉ-dark': { dark: true, attr: null, cs: 'dark' }, 'claro': { dark: false, attr: null, cs: 'light' }, 'sepia': { dark: false, attr: 'sepia', cs: 'light' }, 'foco': { dark: null, attr: 'foco', cs: null }, 'contraste': { dark: true, attr: 'contraste', cs: 'dark' } };
      var t = THEMES[p.theme] || THEMES['ARCKHÉ-dark'];
      if (t.dark === true) html.classList.add('dark'); else if (t.dark === false) html.classList.remove('dark');
      if (t.attr) html.setAttribute('data-theme', t.attr); else html.removeAttribute('data-theme');
      html.style.colorScheme = (t.cs ? t.cs : (html.classList.contains('dark') ? 'dark' : 'light'));
      html.setAttribute('data-font', p.font || 'inter'); html.setAttribute('data-accent', p.accent || 'emerald');
      var s = html.style, scale = (+p.fontScale || 100);
      s.setProperty('--ARCKHÉ-font-scale', (scale / 100).toString()); s.setProperty('font-size', scale + '%');
      s.setProperty('--measure', (+p.lineWidth || 68) + 'ch'); s.setProperty('--lh-body', (+p.leading || 1.7).toString());
      var fam = p.font === 'system' ? 'system-ui, -apple-system, "Segoe UI", Roboto, sans-serif' : (p.font === 'leitura' ? '"Atkinson Hyperlegible", "Inter", system-ui, sans-serif' : '"Inter", system-ui, sans-serif');
      s.setProperty('--font-body', fam);
      var ACC = { emerald: [152,76,45], blue: [217,91,60], purple: [258,90,66], amber: [38,92,50], teal: [174,72,41], rose: [350,89,60] };
      var a = ACC[p.accent] || ACC.emerald;
      s.setProperty('--accent-h', a[0]+''); s.setProperty('--accent-s', a[1]+'%'); s.setProperty('--accent-l', a[2]+'%');
      s.setProperty('--accent', 'hsl(' + a[0] + ' ' + a[1] + '% ' + a[2] + '%)');
    } catch (err) { try { document.documentElement.classList.add('dark'); document.documentElement.style.colorScheme = 'dark'; } catch (e) {} }
  })();
  </script>
  <script type="application/json" data-ARCKHÉ-manifest>
  {
    "course": "ablacao",
    "tracks": [
      { "n": "1", "title": "Por que apagar", "modules": [
        { "id": "1-1", "title": "Configuracao envelhece", "topics": 6, "href": "curso/trilha1/modulo-1-1.html" },
        { "id": "1-2", "title": "O metodo de ablacao", "topics": 6, "href": "curso/trilha1/modulo-1-2.html" }
      ]},
      { "n": "2", "title": "Como diagnosticar", "modules": [
        { "id": "2-1", "title": "A taxonomia: o que cada linha e", "topics": 6, "href": "curso/trilha2/modulo-2-1.html" },
        { "id": "2-2", "title": "De microgerenciamento a criterio", "topics": 6, "href": "curso/trilha2/modulo-2-2.html" }
      ]},
      { "n": "3", "title": "Auditar de verdade", "modules": [
        { "id": "3-1", "title": "Rodando a skill audit-ablacao", "topics": 6, "href": "curso/trilha3/modulo-3-1.html" },
        { "id": "3-2", "title": "Do relatorio aos cortes", "topics": 6, "href": "curso/trilha3/modulo-3-2.html" }
      ]},
      { "n": "4", "title": "Provar e manter", "modules": [
        { "id": "4-1", "title": "O plano de ablacao A/B/C", "topics": 6, "href": "curso/trilha4/modulo-4-1.html" },
        { "id": "4-2", "title": "O ciclo continuo", "topics": 6, "href": "curso/trilha4/modulo-4-2.html" }
      ]}
    ]
  }
  </script>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>tailwind.config = { darkMode: 'class', theme: { extend: { colors: { primary: '#FACC15', dark: { 900: '#111827', 800: '#1f2937', 700: '#374151', 600: '#4b5563' } } } } }</script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="<<REL>>/assets/learn.css">
  <link rel="stylesheet" href="<<REL>>/assets/curso.css">
</head>
<body class="bg-dark-900 text-neutral-100 min-h-screen">

<a href="#conteudo" class="sr-only focus:not-sr-only focus:absolute focus:z-[60] focus:m-2 focus:px-4 focus:py-2 focus:rounded-lg focus:bg-dark-700">Pular para o conteudo</a>
```

## BLOCO B ê¢â¬â `<nav>` global. Copiar inteiro; trocar sêÂ³ a classe da trilha ATIVA.

Trilha ativa = `text-<cor>-400 bg-<cor>-500/10` (sem hover). Trilhas inativas = `text-neutral-400 hover:text-<cor>-400 hover:bg-<cor>-500/10 transition-colors`.

`<<HREF_T1>>` etc.: dentro de `curso/trilhaN/` use `index.html` para a prêÂ³pria trilha e `../trilhaM/index.html` para as outras. Na landing use `curso/trilhaN/index.html`. `<<HREF_HOME>>` = `../../index.html` (pêÂ¡ginas internas) ou `index.html` (landing).

```html
<nav class="sticky top-0 z-50 bg-dark-900/95 backdrop-blur-sm border-b border-dark-600">
  <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex justify-between items-center h-14 gap-2">
      <div class="flex items-center space-x-3 flex-shrink-0">
        <a href="<<HREF_HOME>>" class="flex items-center space-x-2 text-yellow-400 hover:text-yellow-300">
          <span class="text-2xl">ê¢Åâê¯Â¸Â</span><span class="font-bold text-lg hidden lg:inline">Auditoria de AblaêÂ§êÂ£o</span>
        </a>
        <span class="text-neutral-600 hidden sm:inline">|</span>
        <a href="https://linnoff88-dev.github.io/arckhe-ai/" target="_blank" class="text-sky-400 hover:text-sky-300 text-sm font-medium hidden sm:inline">ARCKHÉ AI</a>
        <span class="text-neutral-600 hidden sm:inline">-</span>
        <a href="https://linnoff88-dev.github.io/arckhe-ai/" target="_blank" class="text-amber-700 hover:text-amber-600 dark:text-slate-300 dark:hover:text-slate-200 text-sm font-medium hidden sm:inline">PRO</a>
      </div>
      <div class="flex items-center space-x-1">
        <a href="<<HREF_T1>>" class="px-2 sm:px-3 py-1.5 rounded-lg text-sm font-semibold text-neutral-400 hover:text-emerald-400 hover:bg-emerald-500/10 transition-colors"><span class="lg:hidden">T1</span><span class="hidden lg:inline">Por que apagar</span></a>
        <a href="<<HREF_T2>>" class="px-2 sm:px-3 py-1.5 rounded-lg text-sm font-semibold text-neutral-400 hover:text-blue-400 hover:bg-blue-500/10 transition-colors"><span class="lg:hidden">T2</span><span class="hidden lg:inline">Diagnosticar</span></a>
        <a href="<<HREF_T3>>" class="px-2 sm:px-3 py-1.5 rounded-lg text-sm font-semibold text-neutral-400 hover:text-purple-400 hover:bg-purple-500/10 transition-colors"><span class="lg:hidden">T3</span><span class="hidden lg:inline">Auditar</span></a>
        <a href="<<HREF_T4>>" class="px-2 sm:px-3 py-1.5 rounded-lg text-sm font-semibold text-neutral-400 hover:text-amber-400 hover:bg-amber-500/10 transition-colors"><span class="lg:hidden">T4</span><span class="hidden lg:inline">Provar e manter</span></a>
        <button type="button" data-ARCKHÉ-journey-open class="hidden sm:inline-flex items-center gap-1 px-2 py-1.5 rounded-lg text-sm text-neutral-400 hover:text-neutral-100 transition-colors" title="Minha jornada">
          <span aria-hidden="true">ê¢âÂ·</span><span class="hidden xl:inline">Jornada</span><span class="ARCKHÉ-journey-badge hidden" aria-hidden="true"></span>
        </button>
        <button id="theme-toggle" class="p-2 rounded-lg bg-dark-700 hover:bg-dark-600 transition-colors ml-1" aria-label="Alternar tema claro/escuro">
          <svg id="theme-toggle-dark-icon" class="hidden w-5 h-5 text-neutral-300" fill="currentColor" viewBox="0 0 20 20"><path d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z"></path></svg>
          <svg id="theme-toggle-light-icon" class="hidden w-5 h-5 text-neutral-300" fill="currentColor" viewBox="0 0 20 20"><path d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z" fill-rule="evenodd" clip-rule="evenodd"></path></svg>
        </button>
      </div>
    </div>
  </div>
</nav>
```

## BLOCO C ê¢â¬â footer + scripts de fim de pêÂ¡gina. Copiar inteiro.

```html
<footer class="border-t border-dark-600 py-8 mt-16">
  <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-neutral-500 text-sm space-y-2">
    <p>Auditoria de AblaêÂ§êÂ£o ê¢â¬â ARCKHÉ êÂ· 2026</p>
    <p>
      <a href="https://linnoff88-dev.github.io/arckhe-ai/" target="_blank" class="text-sky-400 hover:text-sky-300">ARCKHÉ AI</a>
      <span class="text-neutral-600">-</span>
      <a href="https://linnoff88-dev.github.io/arckhe-ai/" target="_blank" class="text-amber-700 hover:text-amber-600 dark:text-slate-300 dark:hover:text-slate-200">PRO</a>
    </p>
    <p class="text-xs">MêÂ©todo e visêÂ£o: Boris Cherny (Anthropic) ê¢â¬â palestra na Y Combinator sobre o corte de 80% do prompt de sistema do Claude Code.</p>
  </div>
</footer>

<script>
  function toggleTopic(button) {
    const topicItem = button.closest('.topic-item');
    const explanation = topicItem.querySelector('.topic-explanation');
    const moduleCard = button.closest('.bg-dark-800') || document;
    moduleCard.querySelectorAll('.topic-explanation.active').forEach(exp => { if (exp !== explanation) { exp.classList.remove('active'); const b = exp.closest('.topic-item').querySelector('button'); if (b) b.setAttribute('aria-expanded','false'); } });
    explanation.classList.toggle('active');
    button.setAttribute('aria-expanded', explanation.classList.contains('active') ? 'true' : 'false');
  }
  function openModal(modalId) { const m = document.getElementById(modalId); if (m) { m.classList.remove('hidden'); document.body.style.overflow = 'hidden'; } }
  function closeModal() { document.querySelectorAll('.modal').forEach(m => m.classList.add('hidden')); document.body.style.overflow = 'auto'; }
  document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModal(); });
  const themeToggle = document.getElementById('theme-toggle');
  const themeToggleDarkIcon = document.getElementById('theme-toggle-dark-icon');
  const themeToggleLightIcon = document.getElementById('theme-toggle-light-icon');
  const htmlEl = document.documentElement;
  if (htmlEl.classList.contains('dark')) themeToggleLightIcon.classList.remove('hidden'); else themeToggleDarkIcon.classList.remove('hidden');
  themeToggle.addEventListener('click', () => {
    themeToggleDarkIcon.classList.toggle('hidden'); themeToggleLightIcon.classList.toggle('hidden');
    htmlEl.classList.toggle('dark');
    const dark = htmlEl.classList.contains('dark');
    localStorage.setItem('theme', dark ? 'dark' : 'light');
    try { const p = JSON.parse(localStorage.getItem('ARCKHÉ.prefs') || '{}'); p.theme = dark ? 'ARCKHÉ-dark' : 'claro'; localStorage.setItem('ARCKHÉ.prefs', JSON.stringify(p)); } catch (e) {}
  });
</script>
<script src="<<REL>>/assets/learn.js"></script>
<script>
  if (window.ARCKHÉ && typeof window.ARCKHÉ.init === 'function') { window.ARCKHÉ.init(); }
</script>
</body>
</html>
```

## Regras nêÂ£o-negociêÂ¡veis (resumo dos Erros CrêÂ­ticos)

1. BotêÂµes `justify-start` (nunca `justify-center`).
2. TêÂ³pico = nêÂºmero em cêÂ­rculo, nunca seta `ê¢âÂ¶`.
3. Todo têÂ³pico expansêÂ­vel do index tem 3 seêÂ§êÂµes: **O que êÂ© / Por que aprender / Conceitos-chave**.
4. ARCKHÉ AI (`text-sky-400`) + PRO em toda pêÂ¡gina ê¢â¬â jêÂ¡ estêÂ¡ no BLOCO B e C.
5. Light mode vem do `assets/curso.css` ê¢â¬â nêÂ£o repetir inline.
6. TêÂ­tulo de mêÂ³dulo no card do index: `text-2xl font-bold`.
7. Index de trilha: seêÂ§êÂ£o `Mapa da trilha` (nome exato) + `ConteêÂºdo detalhado` como `<h2 class="text-2xl font-bold mb-6">` simples.
8. Cada card de mêÂ³dulo no index tem `id="modulo-X-Y"`, botêÂ£o "Ver em Modal" e link "Ver Completo".
9. MêÂ³dulo: 6 seêÂ§êÂµes `<section id="topico-N" data-ARCKHÉ-topic="modulo-X-Y#topico-N">`, 500-800 linhas, variedade de componentes (ê¢â°Â¥2 grids ê¢Åâ/ê¢Åâ, ê¢â°Â¥1 timeline, ê¢â°Â¥2 tip boxes, ê¢â°Â¥1 code box).
10. ê¢â°Â¥1 SVG inline `role="img"` + `aria-label` por mêÂ³dulo (hero SVG no index da trilha), cor da trilha + ciano `#697B93`, `class="w-full h-auto"`, glow `stdDeviation="1.8"` sêÂ³ na caixa-foco.
11. BotêÂ£o "marcar como lido" ao fim de cada `<section>` (`data-ARCKHÉ-read-toggle`, `aria-pressed="false"`, `justify-start`).
12. `data-ARCKHÉ-block` nos parêÂ¡grafos de prosa principais.
13. Sem emoji-decoraêÂ§êÂ£o vazia: toda ilustraêÂ§êÂ£o com legenda que ensina.
