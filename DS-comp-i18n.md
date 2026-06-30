# DS-comp — Internacionalização (i18n) PT | EN

Este é um constructo coringa aplicado em TODOS os projetos por padrão.
Não precisa ser mencionado no briefing — o Claude Code lê este arquivo
e implementa automaticamente.

Este constructo é INDEPENDENTE. Funciona com ou sem o DS-comp-dark-mode.
Se o dark mode também estiver presente, a integração visual acontece
naturalmente via variáveis CSS — sem que um constructo conheça o outro.

---

## Identificação

- Nome do componente: Language Toggle / i18n
- Apelido curto: i18n
- Em qual seção do site deve ser inserido:
  Seletor de idioma fixo no header, sempre visível independente do scroll.
  Posicionado no agrupamento de controles do header (canto superior
  direito). Se outros toggles estiverem presentes (ex.: dark mode),
  ficam no mesmo grupo — mas cada um é um componente autônomo.
- Contexto de uso: presente em todos os projetos. Permite ao visitante
  alternar entre Português e English. O idioma inicial é Português (PT).
  A escolha é persistida via localStorage.

---

## Comportamento e interação

- Idioma padrão: Português (pt).
- Troca: clique em PT ou EN no header.
- Persistência: salvar escolha em localStorage com chave `lang`.
  Ao carregar a página, aplicar o idioma salvo antes do primeiro
  render para evitar flash de texto errado.
- Escopo da tradução: TODOS os textos visíveis do site — títulos,
  subtítulos, parágrafos, labels de botões, placeholders, mensagens
  de erro, textos de seções (hero, sobre, serviços, diferenciais,
  depoimentos, FAQ, localização, footer), aria-labels e o atributo
  lang do elemento <html>.
- O que NÃO traduzir: nome próprio do profissional, nome da clínica,
  registro profissional (CRM, CRO etc.), endereço, telefone, WhatsApp,
  @instagram, e-mail, e nomes de cidades/bairros.
- Atributo lang: atualizar `document.documentElement.lang` a cada
  troca ('pt-BR' ou 'en').
- Acessibilidade: cada botão do seletor com aria-label descritivo
  (ex.: "Mudar para inglês / Switch to English"),
  aria-current="true" no idioma ativo, área de toque mínima 44px.

---

## Geração das traduções pelo Claude Code

### Momento da tradução
Após a etapa 3 (Copy) do fluxo, antes de gerar o código, o Claude Code
deve produzir as duas versões completas de todos os textos do site:

1. PT (português) — a copy gerada na etapa 3, sem alterações.
2. EN (inglês) — tradução profissional, adaptada culturalmente.
   Não tradução literal. Tom equivalente ao do original.

### Restrições de tradução
- Manter o tom definido no briefing em ambos os idiomas.
- Respeitar restrições de conselho de classe (ex.: CFM proíbe certas
  afirmações — as restrições valem para os dois idiomas).
- CTAs devem ser igualmente persuasivos nos dois idiomas — não traduzir
  mecanicamente (ex.: "Agende sua consulta" → "Book your appointment",
  não "Schedule your query").
- FAQ: perguntas e respostas traduzidas integralmente.
- Depoimentos: se forem de pacientes reais (fornecidos no briefing),
  manter em português em ambos os modos com nota sutil
  "(depoimento original em português)". Se forem gerados pelo Claude,
  traduzir normalmente.

### Formato interno das traduções (objeto i18n)
Todas as strings ficam num único objeto JavaScript dentro do
`<script type="text/babel">`, antes dos componentes React:

```javascript
const i18n = {
  pt: {
    nav: { sobre: "Sobre", servicos: "Serviços", contato: "Contato" },
    hero: { titulo: "...", subtitulo: "...", cta: "Agende sua consulta" },
    sobre: { titulo: "Sobre", texto: "..." },
    servicos: { titulo: "Serviços", itens: [{ nome: "...", descricao: "..." }] },
    footer: { direitos: "Todos os direitos reservados" },
    // ... todas as seções
  },
  en: { /* estrutura idêntica ao pt, textos em inglês */ },
};
```

---

## Pausa obrigatória para revisão das traduções

Antes de gerar o código, o Claude Code deve apresentar as duas versões
da copy (PT e EN) em formato legível — não como código — e aguardar
aprovação ou correções. Só após confirmação ("pode gerar o código" ou
equivalente) deve montar o objeto `i18n` e prosseguir para a etapa 5.

Formato de apresentação para revisão:

```
HERO
PT: [título] / [subtítulo] / [CTA]
EN: [título] / [subtítulo] / [CTA]

SOBRE
PT: [texto resumido]
EN: [texto resumido]

[... demais seções ...]
```

---

## Implementação técnica (React independente)

Ler o bloco abaixo apenas na etapa 5 (geração de código) — não antes,
para economizar contexto nas etapas anteriores.

```jsx
// Script anti-FOUC — colocar em <script> síncrono no <head>, antes do Babel:
// const savedLang = localStorage.getItem('lang') || 'pt';
// document.documentElement.lang = savedLang === 'pt' ? 'pt-BR' : 'en';

function useLang() {
  const [lang, setLang] = React.useState(() => {
    return localStorage.getItem('lang') || 'pt';
  });

  const changeLang = (code) => {
    setLang(code);
    localStorage.setItem('lang', code);
    document.documentElement.lang = code === 'pt' ? 'pt-BR' : 'en';
  };

  return [lang, changeLang];
}

function LangToggle({ lang, onChange }) {
  const langs = [
    { code: 'pt', label: 'PT', ariaLabel: 'Mudar para português' },
    { code: 'en', label: 'EN', ariaLabel: 'Switch to English' },
  ];

  return (
    <div role="group" aria-label="Seletor de idioma"
      style={{ display: 'flex', gap: '2px', alignItems: 'center' }}>
      {langs.map(({ code, label, ariaLabel }) => (
        <button
          key={code}
          onClick={() => onChange(code)}
          aria-label={ariaLabel}
          aria-current={lang === code ? 'true' : undefined}
          style={{
            background: lang === code ? 'var(--cor-primaria, #333)' : 'transparent',
            color: lang === code ? '#fff' : 'var(--cor-texto-sec, #666)',
            border: '1px solid',
            borderColor: lang === code
              ? 'var(--cor-primaria, #333)'
              : 'var(--cor-borda, rgba(0,0,0,0.15))',
            borderRadius: '4px',
            cursor: 'pointer',
            fontSize: '0.75rem',
            fontWeight: lang === code ? '600' : '400',
            padding: '4px 8px',
            minWidth: '44px',
            minHeight: '44px',
            display: 'flex',
            alignItems: 'center',
            justifyContent: 'center',
            letterSpacing: '0.05em',
            transition: 'background 0.2s ease, color 0.2s ease',
          }}
        >
          {label}
        </button>
      ))}
    </div>
  );
}

// Uso no App:
// function App() {
//   const [lang, changeLang] = useLang();
//   const t = i18n[lang];
//   return (
//     <>
//       <Header t={t} lang={lang} onLangChange={changeLang} />
//       <main>...</main>
//       <Footer t={t.footer} />
//     </>
//   );
// }
```

---

## Compatibilidade com variáveis CSS de outros constructos

O `LangToggle` usa variáveis CSS com fallback embutido:
- `var(--cor-primaria, #333)` — usa a variável se existir, cai para
  o fallback se não existir.
- `var(--cor-texto-sec, #666)` — idem.
- `var(--cor-borda, rgba(0,0,0,0.15))` — idem.

Funciona com dark mode, sem dark mode, com ou sem design system completo.

---

## Notas adicionais

- Este constructo é aplicado em TODOS os projetos, mesmo que o briefing
  não mencione internacionalização.
- SEO multilíngue básico: adicionar tags `<link rel="alternate"
  hreflang="...">` no `<head>` para PT e EN apontando para a mesma URL.
- WhatsApp: a mensagem pré-preenchida deve ser traduzida:
  PT: "Olá, vim pelo site e gostaria de agendar uma consulta"
  EN: "Hello, I found you through your website and would like to
      schedule an appointment"
- Se o profissional atender exclusivamente público local sem perfil
  internacional, o seletor ainda é implementado — agrega valor percebido
  ao site sem nenhum custo para o usuário.
