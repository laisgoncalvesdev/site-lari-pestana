# DS-comp — Alternância Modo Claro / Modo Escuro (Dark Mode Toggle)

Este é um constructo coringa aplicado em TODOS os projetos por padrão.
Não precisa ser mencionado no briefing — o Claude Code lê este arquivo
e implementa automaticamente.

---

## Identificação

- Nome do componente: Dark Mode Toggle
- Apelido curto: dark-mode
- Em qual seção do site deve ser inserido:
  Botão de toggle fixo no canto superior direito do `<header>`,
  sempre visível independente do scroll. Em mobile, integrado ao
  menu ou posicionado no canto superior direito da navbar.
- Contexto de uso: presente em todos os projetos. Permite ao visitante
  alternar entre modo claro e escuro com persistência da preferência
  via localStorage. Respeita automaticamente a preferência do sistema
  operacional do usuário (prefers-color-scheme) como estado inicial.

---

## Comportamento e interação

- Interação principal: clique/toque no botão toggle no header.
- Estado inicial: detectar `prefers-color-scheme` do sistema. Se o
  sistema preferir escuro, iniciar em modo escuro. Caso contrário,
  iniciar em modo claro. Se o usuário já tiver alternado antes,
  respeitar a preferência salva em localStorage.
- Persistência: salvar escolha em localStorage com chave `theme`.
  Ao carregar a página, aplicar o tema salvo antes do primeiro
  render para evitar flash de tema errado (FOUC).
- Transição: todas as propriedades de cor com `transition: color 0.3s
  ease, background-color 0.3s ease` — transição suave ao alternar.
- Ícone do botão: SVG minimalista de contorno fino, sem preenchimento,
  cor herdada via currentColor (adapta automaticamente ao tema).
  Nunca usar emojis — são inadequados para contextos profissionais.
  - Modo claro ativo: lua crescente (contorno fino, sem preenchimento),
    indicando que clicar ativa o modo escuro.
  - Modo escuro ativo: sol (círculo central pequeno + 8 raios finos,
    apenas contorno), indicando que clicar ativa o modo claro.
  - Traço: stroke-width 1.5, stroke-linecap round, fill none.
  - Tamanho do SVG: 18×18px dentro do botão.
  - Área de toque mínima: 44×44px.
  - aria-label dinâmico: "Ativar modo escuro" / "Ativar modo claro".
- Acessibilidade: botão focável por teclado, aria-label atualizado
  conforme estado, role="button", sem depender apenas de cor para
  comunicar estado.

---

## Sistema de cores — regras de inferência

O tema é implementado via variáveis CSS (custom properties) na raiz
(`--cor-fundo`, `--cor-texto`, `--cor-primaria`, etc.), aplicadas
em `[data-theme="light"]` e `[data-theme="dark"]` no elemento `<html>`.

### Quando o design system tiver paleta completa para ambos os modos
Usar exatamente os valores informados. Não inventar variantes.

### Quando o design system tiver paleta só para um modo (ou nenhum)
O Claude Code deve inferir e documentar as variantes faltantes seguindo
estas regras de inferência, aplicadas por papel semântico:

**Fundo principal**
- Claro → branco ou off-white levemente quente (ex.: #FAFAF8, #F8F6F2)
- Escuro → tom muito escuro derivado da cor primária da paleta,
  desaturado (ex.: se primária for azul-petróleo #1B4F72, o fundo
  escuro será #0D1F2D). Nunca preto puro (#000) — use no mínimo #0F0F0F.

**Fundo secundário** (cards, seções alternadas)
- Claro → 5–8% mais escuro que o fundo principal
- Escuro → 5–8% mais claro que o fundo principal escuro

**Texto principal**
- Claro → quase-preto quente (ex.: #1A1A1A, #1C1C1E)
- Escuro → quase-branco quente (ex.: #F0EDE8, #EDEBE6). Nunca
  branco puro (#FFF) sobre fundo escuro.

**Texto secundário** (legendas, subtítulos)
- Claro → cinza médio com leve tom da paleta (ex.: #6B6B6B)
- Escuro → cinza claro com leve tom da paleta (ex.: #A0A0A0)

**Cor primária** (botões CTA, destaques, links)
- Modo claro → valor original do design system
- Modo escuro → versão 10–15% mais clara da primária para manter
  contraste WCAG AA sobre fundo escuro. Se já for clara, manter.

**Cor primária — hover**
- Claro → 10% mais escura que a primária
- Escuro → 10% mais clara que a primária do modo escuro

**Bordas e divisores**
- Claro → rgba(0,0,0,0.10) — sutil sobre fundo claro
- Escuro → rgba(255,255,255,0.10) — sutil sobre fundo escuro

**Sombras**
- Claro → box-shadow com rgba(0,0,0,0.08–0.15)
- Escuro → box-shadow com rgba(0,0,0,0.30–0.50) — mais pronunciada,
  pois o contraste de sombra é menor em fundos escuros

**Botão WhatsApp fixo**
- Manter verde WhatsApp (#25D366) em ambos os modos — é uma cor de
  marca que não deve variar.

### Verificação de contraste obrigatória
Após inferir as cores, verificar mentalmente que texto principal sobre
fundo principal atinge contraste mínimo WCAG AA (4.5:1 para texto
normal, 3:1 para texto grande). Se não atingir, ajustar luminosidade
até atingir — documentar o ajuste.

---

## Implementação técnica (React + CSS variables)

### Estrutura de variáveis CSS

Aplicar no bloco `<style>` do `index.html`, inferindo os valores conforme
as regras de inferência acima:

```css
[data-theme="light"] {
  --cor-fundo:          /* inferir conforme regras acima */;
  --cor-fundo-sec:      /* inferir */;
  --cor-texto:          /* inferir */;
  --cor-texto-sec:      /* inferir */;
  --cor-primaria:       /* do design system ou inferir */;
  --cor-primaria-hover: /* inferir */;
  --cor-borda:          rgba(0,0,0,0.10);
  --cor-sombra:         rgba(0,0,0,0.08);
}

[data-theme="dark"] {
  --cor-fundo:          /* inferir */;
  --cor-fundo-sec:      /* inferir */;
  --cor-texto:          /* inferir */;
  --cor-texto-sec:      /* inferir */;
  --cor-primaria:       /* inferir variante clara */;
  --cor-primaria-hover: /* inferir */;
  --cor-borda:          rgba(255,255,255,0.10);
  --cor-sombra:         rgba(0,0,0,0.35);
}

*, *::before, *::after {
  transition: color 0.3s ease, background-color 0.3s ease,
              border-color 0.3s ease, box-shadow 0.3s ease;
}
```

### Uso no restante do site

Todos os componentes devem usar variáveis CSS em vez de valores fixos:

```css
body          { background: var(--cor-fundo); color: var(--cor-texto); }
.card         { background: var(--cor-fundo-sec); border: 1px solid var(--cor-borda); }
.btn-cta      { background: var(--cor-primaria); color: #fff; }
.btn-cta:hover{ background: var(--cor-primaria-hover); }
h1, h2, h3   { color: var(--cor-texto); }
p.secundario  { color: var(--cor-texto-sec); }
```

### Componente React do toggle

Ler o bloco abaixo apenas na etapa 5 (geração de código) — não antes,
para economizar contexto nas etapas anteriores.

```jsx
// Script anti-FOUC — colocar em <script> síncrono no <head>, antes do Babel:
// const saved = localStorage.getItem('theme');
// const sys = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
// document.documentElement.setAttribute('data-theme', saved || sys);

const MoonIcon = () => (
  <svg width="18" height="18" viewBox="0 0 18 18" fill="none"
    stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"
    aria-hidden="true">
    <path d="M15.5 10.5A7 7 0 0 1 7.5 2.5a7 7 0 1 0 8 8z" />
  </svg>
);

const SunIcon = () => (
  <svg width="18" height="18" viewBox="0 0 18 18" fill="none"
    stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"
    aria-hidden="true">
    <circle cx="9" cy="9" r="3" />
    <line x1="9" y1="1" x2="9" y2="3" />
    <line x1="9" y1="15" x2="9" y2="17" />
    <line x1="1" y1="9" x2="3" y2="9" />
    <line x1="15" y1="9" x2="17" y2="9" />
    <line x1="3.22" y1="3.22" x2="4.64" y2="4.64" />
    <line x1="13.36" y1="13.36" x2="14.78" y2="14.78" />
    <line x1="14.78" y1="3.22" x2="13.36" y2="4.64" />
    <line x1="4.64" y1="13.36" x2="3.22" y2="14.78" />
  </svg>
);

function DarkModeToggle() {
  const [theme, setTheme] = React.useState(() => {
    return document.documentElement.getAttribute('data-theme') || 'light';
  });

  const toggle = () => {
    const next = theme === 'light' ? 'dark' : 'light';
    setTheme(next);
    document.documentElement.setAttribute('data-theme', next);
    localStorage.setItem('theme', next);
  };

  return (
    <button
      onClick={toggle}
      aria-label={theme === 'light' ? 'Ativar modo escuro' : 'Ativar modo claro'}
      style={{
        background: 'none',
        border: 'none',
        cursor: 'pointer',
        padding: '8px',
        minWidth: '44px',
        minHeight: '44px',
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'center',
        borderRadius: '50%',
        color: 'var(--cor-texto)',
        lineHeight: 0,
      }}
    >
      {theme === 'light' ? <MoonIcon /> : <SunIcon />}
    </button>
  );
}
```

---

## Documentação obrigatória ao implementar

Ao implementar este constructo, o Claude Code deve gerar um comentário
no topo do bloco `<style>` do `index.html` documentando todas as cores
inferidas, no formato:

```css
/*
  PALETA DO PROJETO — [Nome do projeto]
  Gerada em: [data]

  MODO CLARO
  --cor-fundo:          #VALOR  (origem: briefing / inferida)
  --cor-fundo-sec:      #VALOR  (origem: inferida — 6% mais escura que fundo)
  --cor-texto:          #VALOR  (origem: inferida — quase-preto quente)
  ...

  MODO ESCURO
  --cor-fundo:          #VALOR  (origem: inferida — derivada da primária #XXXX)
  ...

  CONTRASTE VERIFICADO: texto/fundo claro X.X:1 ✓ / texto/fundo escuro X.X:1 ✓
*/
```

---

## Referências visuais

Nenhuma referência obrigatória — o comportamento é universal.
Se houver arquivos `MR-darkmode-*.jpg` em assets/, usar como
inspiração para o estilo visual do toggle (posição, animação).

---

## Notas adicionais

- Este constructo é aplicado em TODOS os projetos, mesmo que o briefing
  não mencione dark mode.
- O toggle deve ser o primeiro elemento focável após o logo no header
  para facilitar acesso por teclado.
- Em sites com vídeo de fundo no hero: no modo escuro, adicionar
  overlay rgba(0,0,0,0.45) sobre o vídeo para manter legibilidade.
- Imagens com fundo branco embutidas (logos de terceiros): considerar
  adicionar border-radius e leve borda `var(--cor-borda)` no modo escuro
  para não "flutuar" sobre o fundo.
