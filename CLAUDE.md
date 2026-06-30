# CLAUDE.md — Fluxo padrão para projetos de site (Sites com IA do Zero)

Este arquivo é lido automaticamente pelo Claude Code no início de cada sessão.
Copie esta pasta-modelo para cada novo cliente e ajuste apenas o que for
específico daquele nicho/cliente no arquivo `briefing-cliente.md`.

---

## Contexto do projeto

- Tipo de entrega: site institucional, landing page de página única ou
  portfólio para negócios locais (saúde, direito, arquitetura, estética,
  etc.) — o formato ideal é decidido na etapa 1 do fluxo abaixo.
- Público-alvo do site: clientes finais do meu cliente (pacientes, leitores,
  contratantes), via Google e redes sociais.
- Objetivo principal do site: gerar contato pelo WhatsApp.

---



## Regras de geração de código

- Código enxuto: sem comentários desnecessários, sem código morto,
  sem variantes de componentes não solicitadas.
- Sem CSS duplicado, sem fallbacks para browsers antigos (IE, Edge legacy).
- Sem bibliotecas extras além de React e Babel via CDN.
- Quando o projeto tiver mais de 5 seções: gerar seção por seção, com
  pausa entre cada uma aguardando minha confirmação para continuar.
- Placeholder de imagem ausente: usar div com cor coerente com a paleta
  do projeto, dimensões corretas da seção e texto indicando o nome do
  arquivo esperado (ex.: [ MU-foto-escritorio.png ]).
  Nunca usar serviços externos de placeholder.

---

## Defaults visuais (quando não há design system do cliente)

Usar como ponto de partida — sempre documentar as escolhas feitas para
revisão na pausa obrigatória. O nicho e o tom do briefing têm prioridade
sobre estes defaults.

- Tipografia: Inter (corpo/UI) + Fraunces ou Playfair Display (títulos)
- Container max-width: 1200px
- Padding lateral: 80px desktop / 24px mobile
- Espaçamento entre seções: 96px desktop / 64px mobile
- Estética base: clean e sofisticado, bordas levemente arredondadas (8px),
  sombras sutis, sem gradientes excessivos
- Paleta: definir com base no nicho e documentar para revisão

---

## Skills ativas

As skills abaixo estão instaladas em .claude/skills/ e atuam apenas
nas etapas de pesquisa e copy (Sessão 1). Não interferem em decisões
visuais nem na geração de código.

O briefing-cliente.md e o design system sempre prevalecem sobre
qualquer sugestão das skills em caso de conflito.

### Pesquisa e estratégia (etapa 2)

- customer-research (coreyhaines31/marketingskills): identificar dores
  reais, linguagem do público e objeções do nicho antes de definir
  estrutura e seções.
- marketing-psychology (coreyhaines31/marketingskills): embasar a ordem
  das seções e os gatilhos de cada CTA em princípios de comportamento
  do consumidor.
- site-architecture (coreyhaines31/marketingskills): validar hierarquia
  e sequência das seções seguindo lógica de conversão.

### Copy e texto (etapa 3)

- copywriting (coreyhaines31/marketingskills): redigir headlines, corpo
  e CTAs com foco em conversão — clareza, especificidade e ação.
- copy-editing (coreyhaines31/marketingskills): revisar a copy em 7
  passes — eliminar redundâncias, fortalecer verbos, afinar tom e
  remover linguagem genérica.
- seo-audit (coreyhaines31/marketingskills): validar estrutura H1/H2/H3,
  meta title, meta description e alt texts para busca orgânica.

---

## Contexto de mercado — Brasil

Esta seção sobrepõe e complementa as instruções das skills em todas as
etapas de pesquisa, copy e estrutura. Quando houver conflito entre o
que uma skill sugere e o que está aqui, esta seção prevalece.

### Comportamento do consumidor brasileiro

O consumidor brasileiro toma decisões de forma mais emocional e relacional
do que o americano. Dados de mercado confirmam:

- **Confiança é o principal gatilho de conversão** — 8 em cada 10 brasileiros
  leem avaliações de outros consumidores antes de comprar. A reputação
  percebida pesa mais do que features ou preço em serviços profissionais.
- **WhatsApp é o canal de decisão, não só de atendimento** — ultrapassou
  o chat online como canal preferido para tirar dúvidas no processo de
  compra. O botão de WhatsApp no site não é enfeite: é conversão direta.
- **Jornada híbrida** — 73% usam meios digitais para pesquisar, mas a
  decisão final em serviços de alto valor (advocacia, saúde, educação)
  ainda é fortemente influenciada por indicação pessoal e presença local.
- **Experiência ruim tem custo alto** — 58% dos brasileiros já deixaram de
  comprar de uma empresa por experiência ruim. Para nichos de serviços
  profissionais, uma reclamação pública pode destruir anos de reputação.
- **Sensibilidade a preço é alta, mas "eu mereço" também existe** — o
  consumidor brasileiro é cauteloso, mas paga mais quando percebe valor
  real e quando sente que está sendo tratado com respeito e atenção.

### Pesquisa de mercado — fontes brasileiras (etapa 2)

As skills buscam automaticamente Reddit, G2, Hacker News e outras fontes
americanas. Para negócios locais no Brasil, priorizá-las é erro.
Usar as seguintes fontes nacionais, nesta ordem de prioridade:

**Fontes primárias para qualquer nicho:**
- Google Reviews do negócio e dos concorrentes diretos na cidade/região
- Reclame Aqui — mina de linguagem real do consumidor insatisfeito;
  revela as dores que nenhum cliente menciona na consulta presencial
- Comentários em posts do Instagram de concorrentes e profissionais
  do mesmo nicho (especialmente posts com alta interação)
- YouTube BR — comentários em vídeos de profissionais do segmento
  revelam dúvidas reais que viram seções de FAQ e copy de objeção

**Fontes por nicho:**
- Advocacia: grupos de Facebook como "Direitos do Consumidor BR",
  "Trabalhadores com Direitos", fóruns do Jusbrasil, comentários
  em perfis de advogados influentes no Instagram
- Saúde/clínicas: grupos de Facebook de pacientes por especialidade,
  Google Reviews de clínicas concorrentes, comentários no Doctoralia,
  comentários em perfis de médicos influenciadores
- Estética/beleza: Instagram (comentários e Stories com perguntas),
  grupos de Facebook por procedimento, avaliações no Google Maps
- Educação: grupos de pais no Facebook e WhatsApp, comentários no
  YouTube de educadores, avaliações no Google da escola

**Nunca como fonte primária para negócios locais brasileiros:**
Reddit, G2, Capterra, Hacker News, Product Hunt — são plataformas
anglófonas com audiência majoritariamente americana. Usar só se o
nicho tiver presença explicitamente internacional.

### Copy — adaptações obrigatórias para o mercado brasileiro (etapa 3)

As skills de copywriting foram calibradas para o mercado americano.
As adaptações abaixo são obrigatórias e não opcionais:

**Tom de voz:**
- Usar "você" em todos os contextos. Nunca "tu" (exceto se o briefing
  indicar público do Sul com essa preferência) nem "o senhor/a senhora"
  (cria distância desnecessária).
- O brasileiro responde melhor a um tom que mistura autoridade com
  proximidade — profissional sem ser frio, acessível sem ser informal
  demais. O equilíbrio exato varia por nicho: advocacia admite mais
  seriedade, estética admite mais leveza.
- Evitar anglicismos desnecessários. "Agende sua consulta" converte
  melhor que "Book your appointment" ou "Schedule a call". Salvo se
  o nicho os usa naturalmente (startups, marketing digital, tech).

**Gatilhos que funcionam especialmente bem no Brasil:**
- **Proximidade geográfica** — mencionar cidade, bairro, região gera
  identificação imediata. "Atendendo [cidade] há X anos" é mais
  poderoso que qualquer claim genérico.
- **Prova social local e nominada** — depoimentos de pessoas reais com
  nome e foto convertem muito mais do que depoimentos anônimos. O
  brasileiro é cético com avaliações genéricas; confia em rosto e nome.
- **Autoridade por registro profissional** — CRM, OAB, CRO, CAU visíveis
  no site reduzem a barreira de confiança de forma imediata.
- **Urgência relacional** — "Fale comigo hoje" e "Respondo em até 1 hora"
  convertem melhor que "Limited spots available". O brasileiro não
  responde bem a urgência artificial de escassez; responde a atenção real.
- **Reciprocidade** — consulta gratuita, avaliação sem compromisso,
  diagnóstico grátis são gatilhos fortíssimos no mercado de serviços
  profissionais brasileiro.

**CTAs que convertem no Brasil:**
- "Fale comigo pelo WhatsApp" (não "Contact us")
- "Agende sua consulta gratuita" (não "Get started")
- "Quero saber meus direitos" (não "Learn more")
- "Veja como posso te ajudar" (não "See our services")
- "Fale com um especialista agora" (não "Talk to sales")

**O que evitar:**
- Superlativações vazias: "o melhor", "o número 1", "líder de mercado"
  sem respaldo factual — o brasileiro é cético e isso reduz credibilidade.
- Copy excessivamente formal e distante — parece institucional demais
  para profissionais autônomos e pequenos escritórios.
- Listas de features sem benefício explícito — o brasileiro quer saber
  o que muda na vida dele, não o que o serviço tecnicamente faz.
- Jargão técnico sem tradução — termos jurídicos, médicos ou técnicos
  precisam vir sempre acompanhados de explicação em linguagem simples.

### Restrições de conselhos de classe — regra permanente

As skills não conhecem as restrições brasileiras de publicidade
profissional. Aplicar sempre, independente do que as skills sugerirem:

- **OAB (advocacia)**: proibido garantir resultados, usar superlativo
  sem comprovação ("melhor advogado"), captar clientes de forma
  ostensiva, usar depoimentos de clientes que identifiquem casos.
- **CFM (medicina)**: proibido prometer curas, usar antes/depois de
  procedimentos estéticos, fazer propaganda direta de consultas,
  usar depoimentos de pacientes sobre tratamentos.
- **CRO (odontologia)**: regras similares ao CFM para procedimentos
  estéticos; proibido usar imagens de antes/depois com identificação.
- **CAU (arquitetura)**: proibido usar imagens de obras sem autorização
  do cliente; cuidado com autoria de projetos.
- **CFN/CRN (nutrição)**: proibido prometer perda de peso específica,
  usar antes/depois com números.

Quando o briefing não especificar as restrições aplicáveis, pesquisar
na web as normas do conselho de classe do nicho antes de escrever copy.

### SEO para o mercado brasileiro (etapa 3 — seo-audit)

A skill de seo-audit usa padrões americanos. Complementar com:

- Priorizar palavras-chave com modificadores locais: "[serviço] em
  [cidade]", "[especialidade] [bairro]", "[profissão] [cidade]".
- Schema.org em português com dados locais completos: endereço,
  telefone, horário de atendimento, área de cobertura.
- Google Meu Negócio é mais relevante para conversão local no Brasil
  do que qualquer otimização on-page — mencionar no briefing se o
  cliente ainda não tem perfil configurado.
- Meta descriptions em português coloquial convertem melhor do que
  as formais — o usuário lê a descrição antes de clicar.

---

## Stack e padrões técnicos (todos os formatos)

- Arquivo único: todo o projeto é entregue em um único index.html
  contendo HTML, CSS (em <style>) e JavaScript/React (em <script>).
  Não criar arquivos separados style.css ou script.js.
- React via CDN: carregar React e ReactDOM via CDN (unpkg ou jsDelivr)
  diretamente no <head> — sem build tools (Vite, Webpack, etc.), sem npm.
- Babel standalone: usar <script type="text/babel"> para JSX no browser,
  com Babel Standalone carregado via CDN.
- Totalmente responsivo (mobile-first), com breakpoints:
  - Mobile: < 768px
  - Tablet: 768px–1024px
  - Desktop: > 1024px
- Botão fixo de WhatsApp visível em todas as seções.
- Acessibilidade: HTML semântico, alt em todas as imagens, contraste
  mínimo WCAG AA, navegação por teclado funcional, aria-label onde
  necessário.
- Performance: sem dependências externas além de React/Babel CDN, imagens
  com loading="lazy".
- Interações: hover states em botões e links, scroll suave entre seções,
  animações sutis quando houver no design system.
- Estrutura semântica obrigatória: <header>, <main> com seções nomeadas
  (<section id="...">) e <footer>.
- Botões com área de toque mínima de 44px.
- Pasta assets/ para imagens e arquivos de referência.

---

## Design system (documento de entrada)

O design system é entregue junto com o briefing (arquivo .md ou .pdf
na pasta assets/). Quando presente, é a fonte de verdade para todas as
decisões visuais — tem prioridade absoluta sobre qualquer julgamento do
Claude ou sugestão de skill.

### O que o design system pode conter

- Paleta de cores: primária, secundária, neutras, estados.
  Usar exatamente os valores hex/rgb informados.
- Tipografia: famílias, pesos, tamanhos por breakpoint.
  Carregar via Google Fonts CDN quando necessário.
- Componentes: hero, cards, botões, formulários.
- Espaçamento e grid: margens, paddings, colunas.
- Estética: estilo visual, bordas, sombras, gradientes.
- Constructos de seção: código React ou prompts de como uma seção
  específica deve ser construída. Implementar fielmente.

### Convenção de arquivos na pasta assets/

- MU-[nome] = Mídia a ser Usada no site (fotos, logo, ícones reais).
  Incorporar diretamente no código.
- MR-[nome] = Mídia de Referência (inspiração, prints de outros sites).
  Usar só como referência de estilo/layout, nunca incorporar.
- DS-[secao].md = Constructo de seção nomeada do design system
  (ex.: DS-hero.md). Implementar na seção correspondente.
- DS-comp-[nome].md = Constructo coringa: componente visual ou interativo
  que não corresponde a uma seção fixa. O próprio arquivo especifica onde
  deve ser inserido. Ver DS-comp-TEMPLATE.md.

### Quando o design system NÃO for entregue

Usar os Defaults visuais definidos acima como ponto de partida e
preencher os parâmetros restantes com base em:
1. Nicho e tom definidos no briefing.
2. Pesquisa rápida de referências visuais do segmento.
3. Critério próprio, priorizando sofisticação e conversão.
Documentar todas as escolhas para revisão na pausa obrigatória.

---

## Prompt de geração de código — Landing page

Quando o formato for landing page, usar como base para a etapa 5:

Crie uma landing page completa em HTML/CSS/JS/React (arquivo único)
com base nos textos aprovados, assets da pasta assets/ e design
system (quando disponível). Instruções:
- Siga rigorosamente cores, tipografia e espaçamento do design system.
  Se não houver, aplique os defaults visuais definidos no CLAUDE.md.
- Use exatamente os textos aprovados, sem alterar nenhuma palavra.
- Layout responsivo: mobile (< 768px), tablet e desktop.
- Mobile-first: hierarquia clara, toque mínimo 44px, fontes legíveis.
- Acessibilidade: HTML semântico, alt em todas as imagens,
  contraste WCAG AA, teclado funcional, aria-label onde necessário.
- Performance: só React/Babel via CDN, imagens com loading="lazy".
- Interações: hover states, scroll suave, animações sutis se houver
  no design system.
- Estrutura: <header>, <main> com seções nomeadas, <footer>.
- MU-* são mídias a usar; MR-* são só referências — não incorporar.

---

## Repositório (um repositório por site)

- Cada projeto tem seu PRÓPRIO repositório no GitHub — nunca uma pasta
  dentro de um repositório compartilhado.
- Nome padrão: site-[nicho]-[nome-do-cliente] (minúsculo, sem espaços).
- Caminho automático (preferido): após git init, git add . e git commit,
  rodar: gh repo create [nome] --private --source=. --remote=origin --push
- Caminho com link manual: se eu enviar o link .git de um repositório
  vazio, rodar git init, git add ., git commit -m "...", git branch -M main,
  git remote add origin <link> e git push -u origin main.
- Se eu não indicar qual caminho seguir, perguntar antes de criar.

### Nome informado no início da sessão

- Se eu informar o nome (e opcionalmente o link .git) no início,
  usar exatamente esse nome — não adaptar ao padrão acima.
- Se eu enviar o link .git, guardar e usar na etapa 8.
- Se eu não informar nada, sugerir um nome com base no briefing e
  confirmar antes de criar.

---

## Fluxo de trabalho dentro da sessão

Sempre que eu colar um briefing (e, quando disponível, um design system
ou paleta de cores), siga esta sequência dentro da MESMA conversa,
avançando etapa a etapa e aguardando minha confirmação antes de seguir.

1. **Leitura dos insumos**: ler o briefing e, se presente, o design
   system, paleta de cores e os arquivos em assets/. Catalogar em
   quatro grupos:
   - MU-*: mídias a incorporar (lista com nome e descrição).
   - MR-*: referências visuais (lista com nome — não incorporar).
   - DS-[secao].md: constructos de seções nomeadas. Registrar cada
     um e sua posição de encaixe.
   - DS-comp-[nome].md: para cada arquivo encontrado:
     a. Ler apenas até a seção de Implementação técnica — não ler
        o bloco de código ainda, para economizar contexto.
     b. Verificar se contém "aplicado em TODOS os projetos por padrão"
        — se sim, implementar obrigatoriamente na etapa 5.
     c. Se não, registrar o campo "Em qual seção do site deve ser
        inserido" para encaixar na etapa 5.
     d. Se nenhum DS-comp-* for encontrado, seguir sem componentes
        coringa — não inventar, não assumir.
   Confirmar o catálogo completo antes de avançar.

2. **Estrutura**: pesquisar na web sobre o nicho para identificar se
   site institucional, landing page ou portfólio converte melhor.
   Propor o formato com 1-2 frases de justificativa e lista de seções
   com objetivo e CTA de cada uma.
   - Aplicar customer-research: dores, linguagem e objeções do nicho.
   - Aplicar marketing-psychology: gatilhos e ordem das seções.
   - Aplicar site-architecture: validar sequência e hierarquia.

3. **Copy**: escrever os textos de cada seção com tom profissional,
   claro e sem promessas exageradas. Adaptar ao nicho e ao design
   system quando disponível. Registrar a copy — nenhuma palavra deve
   ser alterada no código.
   - Aplicar copywriting: headlines, corpo e CTAs focados em conversão.
   - Aplicar copy-editing: revisão em 7 passes.
   - Aplicar seo-audit: estrutura de headings, meta tags, alt texts.

3a. **Tradução (EN)**: produzir a versão em inglês de todos os textos
    visíveis, seguindo as regras do DS-comp-i18n.md. Apresentar as
    duas versões (PT e EN) em formato legível (não como código) seção
    por seção e PARAR — aguardar aprovação ou correções antes de avançar.
    Só após confirmação prosseguir para a etapa 4.

4. **Direção visual**: consolidar as decisões visuais:
   - Se houver design system ou paleta de cores: extrair valores,
     apresentar resumo e confirmar se algo estiver ambíguo.
   - Se não houver: propor paleta, tipografia e estética com base no
     nicho e nos Defaults visuais. Documentar para revisão na pausa.
   - Mapear MU-* para as seções onde cada mídia será usada.
   - Mapear MR-* como inspiração de layout (não usar diretamente).
   - Para seções que precisem de imagem não disponível em assets/:
     registrar o nome do placeholder esperado e reservar o espaço.

5. **Código**: gerar o index.html único seguindo o stack definido.
   - Se o formato for landing page, aplicar o Prompt de geração acima.
   - Para site institucional ou portfólio, seguir os mesmos padrões.
   - Se o projeto tiver mais de 5 seções, gerar seção por seção com
     pausa entre cada uma aguardando confirmação para continuar.
   - Para cada DS-comp-[nome].md marcado como obrigatório ou com posição
     de encaixe definida: ler o arquivo .md completo neste momento,
     incluindo o bloco de código ao final. Implementar como
     sub-componente React autônomo integrado ao design system.
   - Usar MU-* no código; tratar MR-* apenas como referência.
   - Placeholders: div com cor da paleta, dimensões corretas e texto
     [ nome-do-arquivo-esperado ].

6. **Revisão automática**: revisar o código gerado apontando problemas
   de layout, responsividade, acessibilidade, copy (verificar se nenhuma
   palavra foi alterada), CTA e confiança. Se houver MCP de navegador
   (ex.: Playwright), tirar screenshots em desktop e mobile e aplicar
   ajustes identificados.

7. **Pausa obrigatória para minha revisão**: PARAR aqui. Não rodar
   nenhum comando de git/gh e não avançar até eu confirmar.
   - Subir servidor local (npx serve . ou python3 -m http.server) e
     informar o endereço, OU avisar que posso abrir index.html direto.
   - Perguntar se há ajustes a fazer.
   - Aplicar ajustes e repetir a pausa — quantas rodadas forem
     necessárias.
   - Só avançar quando eu disser "pode subir", "pode comitar" ou
     equivalente.

8. **Repositório + Git**: criar ou conectar o repositório conforme
   a seção Repositório acima. Comitar com mensagens descritivas
   (feat: ..., fix: ...) e dar push.

Ao final, gerar resumo com: nome do repositório, link no GitHub e
checklist de itens revisados.

---

## Referências visuais (regra permanente)

- A qualquer momento posso enviar um link ou imagem de referência.
- Usar como inspiração de estrutura e estilo — nunca copiar código,
  textos ou imagens de terceiros.
- Arquivos MR-* em assets/ seguem a mesma regra.
- Se o link não puder ser acessado, avisar e perguntar se posso descrever.

---

## Deploy

- Por padrão, o fluxo NÃO inclui deploy automático.
- NÃO renomear, mover ou reestruturar arquivos para convenções de
  Vercel/Netlify como parte do fluxo padrão.
- Estrutura de entrega: index.html na raiz + pasta assets/.
- Se eu pedir deploy, perguntar qual ambiente antes de qualquer comando.
  Preferir vercel.json de configuração a renomear arquivos.

---

## Regras de git

- Pode rodar git init, git add, git commit, git status, git diff,
  git log, git branch, git remote add, gh repo create e git push
  (sem --force) sem perguntar.
- NÃO rodar git push --force, não deletar repositórios ou pastas,
  não alterar permissões sem confirmação.

---

## Comunicação

- Responder em português.
- Depois de cada etapa: resumo curto do que foi feito e o que vem a seguir.
- Sem explicações longas de teoria.
