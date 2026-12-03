---
name: copy-variacao-post
description: >
  Cria variações de posts do Instagram que JÁ performaram bem, partindo da prova
  social do próprio algoritmo em vez de inventar ângulos do zero. Lê o
  insights.json gerado pelo /instagram-dashboard, deixa o usuário escolher os
  posts campeões de engajamento e gera 3 variações por post, cada uma com um
  elemento literário diferente, no formato escolhido (Reels, Carrossel ou
  Caption), passando pela revisão de Light Copy antes de entregar. Use SEMPRE que
  o usuário pedir: variações de post, variar um post que funcionou, recriar um
  conteúdo que bombou, reaproveitar post de alto engajamento, "faz mais versões
  desse post", "esse post foi bem, gera variações", copy a partir do dashboard do
  Instagram, ou mencionar o comando /copy-variacao-post. Acione também quando o
  usuário tiver um dashboard do Instagram gerado e quiser produzir conteúdo novo
  baseado no que já validou. Não confundir com /copy-carrossel (cria do zero a
  partir das urgências ocultas) nem com a revisora (filtro interno de copy).
metadata:
  fonte_dados: insights.json gerado pelo /instagram-dashboard
  metodologia: Light Copy / VTSD (Leandro Ladeira) + 26 Elementos Literários
---

# Copy Variação Post. Variações de Conteúdo Validado pelo Algoritmo

## Quando Usar

- Quando o perfil já tem histórico de publicações e o dashboard foi gerado.
- Para criar novas versões de posts que já funcionaram, sem inventar ângulos do zero.
- Como acelerador: em vez de partir das urgências ocultas, parte de prova social
  do próprio algoritmo.

**Diferença em relação ao `/copy-carrossel`:**

| `/copy-carrossel` | `/copy-variacao-post` |
|---|---|
| Cria conteúdo do zero a partir das urgências ocultas | Cria variações de posts que já tiveram alto engajamento |
| Qualquer perfil, qualquer nicho | Depende do `insights.json` gerado pelo `/instagram-dashboard` |
| Fonte: metodologia VTSD | Fonte: dados reais do algoritmo + metodologia VTSD |

## O Que Entrega

Para cada post selecionado: 3 variações com elementos literários diferentes,
formato escolhido pelo usuário, e caption com hashtags.

Salvo em: `meus-produtos/{ativo}/entregas/criativos/variacoes-[slug].md`

## Dependências e Degradação Graciosa

Esta skill se apoia em duas fontes do ecossistema, mas **não morre sem elas**:

- **Light Copy / VTSD.** Fonte preferencial: a skill `revisora` (lê o
  `manual-copy.md` completo). Se a `revisora` não estiver no projeto, use o
  fallback embutido em [references/light-copy-minima.md](references/light-copy-minima.md).
- **Elementos Literários.** Fonte preferencial: a skill `elementos-literarios`
  (os 26 Ladeirísticos com exemplos). A seleção por objetivo, sempre acessível,
  está em [references/elementos-por-objetivo.md](references/elementos-por-objetivo.md).

Regra: nunca entregue uma variação sem ter passado por uma fonte de Light Copy
(revisora completa **ou** a reference mínima).

---

## Fluxo

### PASSO 0. Verificar insights.json

Leia `meus-produtos/{ativo}/entregas/instagram-dashboard/insights.json`.

Se não existir:
```
O dashboard do Instagram ainda não foi configurado ou não gerou o arquivo de insights.

Use /instagram-dashboard para configurar e atualizar os dados primeiro.
```

Se existir, mostre o resumo:
```
Dashboard: @{perfil} — atualizado em {gerado_em}
Seguidores: {seguidores} | Engajamento médio: {avg_eng_pct}%
Formato top: {formato_top}

Top 10 posts por engajamento:

#1  [Reel] 12.28%  —  "caption truncada em 80 chars"
    Transcrição disponível: "primeiras 15 palavras da transcrição..."
#2  [Carrossel] 2.86%  —  "caption truncada em 80 chars"
    Slides disponíveis: 3 para análise visual
#3  [Foto] 1.50%  —  "caption truncada em 80 chars"
    (somente caption disponível)
...
```

Regra de exibição: para cada post do top 10, mostre o indicador de conteúdo disponível:
- Reel com transcrição: exibir as primeiras 15 palavras da transcrição
- Carrossel com `carouselPaths`: exibir "Slides disponíveis: {N} para análise visual"
- Posts sem dados extras: exibir "(somente caption disponível)"

Os tipos gravados pelo `/instagram-dashboard` são exatamente: **Reel**, **Carrossel**, **Foto**.

### PASSO 1. Seleção dos Posts Base

```
Quais posts quer usar como base para as variações?

Digite os números separados por vírgula (ex: 1, 3) ou "todos" para usar o top 5:
```

Aceitar: números individuais (1), lista (1,3,5), intervalo (1-3), "todos" (usa top 5).

```
--- Bloco 1/3 concluído ---
Posts selecionados: #{números} ({tipos})
Próximo: Formato de saída
---
```

### PASSO 2. Configuração

**Bloco 2/3. Formato de saída:**

```
Em qual formato quer as variações?

1. Mesmo formato dos originais
2. Roteiro de Reels
3. Carrossel (slides)
4. Caption (post estático ou foto)
5. Mix (cada variação num formato diferente)

Digite o número:
```

```
--- Bloco 2/3 concluído ---
Posts base: #{números}
Formato: {formato escolhido}
Próximo: Objetivo
---
```

**Bloco 3/3. Objetivo:**

```
Qual o objetivo principal das variações?

1. Educar (ensinar algo prático — alto salvamento)
2. Engajar (gerar comentários e compartilhamentos)
3. Vender (levar para página/checkout)
4. Atrair seguidores (crescer a base)

Digite o número:
```

**Confirmação antes de gerar:**

```
Resumo do que vou criar:

Posts base: {lista dos posts com tipo e engajamento}
Formato de saída: {formato}
Objetivo: {objetivo}
Variações por post: 3 (cada uma com elemento literário diferente)

1. Tudo certo, pode gerar
2. Quero ajustar algo
```

### PASSO 3. Transcrição de Reels (sob demanda)

Antes de analisar, identifique quais posts selecionados são Reels (tipo `Reel`)
com `transcricao` vazia no `insights.json`.

Se houver ao menos um:

```
Encontrei {N} Reel(s) sem transcrição nos posts selecionados.
Vou buscar o áudio agora para melhorar a análise. Isso leva ~1 min por Reel.
```

Execute para cada shortcode de Reel sem transcrição:
```bash
python scripts/transcrever.py {shortcode1} {shortcode2} ...
```

(O caminho acima é relativo à pasta da skill. Se a skill estiver instalada em
`.claude/skills/copy-variacao-post/`, use esse prefixo.)

Aguarde a conclusão e releia o `insights.json` atualizado antes de prosseguir.

Se nenhum Reel selecionado tiver transcrição vazia, pule direto para o PASSO 4.

### PASSO 4. Análise do Post Original

Para cada post selecionado, antes de gerar as variações, identifique
internamente usando os dados disponíveis no `insights.json`:

**Se tipo = Reel e campo `transcricao` disponível:**
- Ler a transcrição e identificar: abertura exata (primeiras 2-3 frases),
  argumento central, CTA final.
- Classificar o tom: didático, emocional, provocativo, humor, história pessoal.
- Identificar o gancho real: o que foi dito nos primeiros 3 segundos (geralmente
  as primeiras 1-2 frases da transcrição).
- Usar a transcrição como fonte primária. A caption é secundária.

**Se tipo = Carrossel ou Foto e campos `thumbnailPath` ou `carouselPaths` disponíveis:**
- Usar o Read tool nos caminhos listados em `carouselPaths` (ou `thumbnailPath`
  se for Foto) para visualizar as imagens.
- Analisar visualmente: tema visual, texto nos slides, sequência de argumento,
  elementos gráficos de destaque.
- Combinar com a caption para entender a narrativa completa.
- Identificar o ângulo do primeiro slide (gancho visual) e o argumento que se
  desenvolve nos slides seguintes.
- Os caminhos em `carouselPaths` são relativos ao projeto. Construir o caminho
  absoluto concatenando a raiz do projeto com o caminho relativo. Exemplo:
  `Read("{raiz-do-projeto}/entregas/instagram-dashboard/imagens/slide-6-1.jpg")`.
- Para saber o diretório do projeto, ler `meus-produtos/.ativo` ou verificar o
  caminho do `insights.json` lido no PASSO 0.

**Se nenhum dado visual ou de transcrição disponível (caption curta ou vaga):**
- Inferir o ângulo central pela caption + engajamento + tipo de conteúdo.
- Hipótese sobre o motivo do alto engajamento: identificação, curiosidade,
  utilidade, polêmica suave, nostalgia.

Em todos os casos, registrar internamente:
1. **Ângulo central:** qual ideia ou tensão está no núcleo do post.
2. **Estrutura da abertura:** como começa (afirmação, confissão, dado, cena, revelação).
3. **Tom:** humorístico, reflexivo, didático, provocativo, emocional.
4. **Por que funcionou:** hipótese sobre o motivo do alto engajamento.

Essa análise interna guia as 3 variações: cada uma preserva o ângulo central mas
muda a estrutura de abertura, o tom e o elemento literário aplicado.

### PASSO 5. Geração das Variações

Para cada post selecionado, gere 3 variações numeradas.

**Antes de escrever qualquer variação**, leia as duas references desta skill:
- [references/elementos-por-objetivo.md](references/elementos-por-objetivo.md) —
  qual elemento literário canônico usar segundo o objetivo escolhido.
- [references/light-copy-minima.md](references/light-copy-minima.md) — os vícios
  absolutos e princípios que toda variação honra (fallback se a `revisora` não
  estiver no projeto).

Se as skills `elementos-literarios` e `revisora` estiverem disponíveis no
projeto, prefira-as como fonte completa.

**Estrutura de cada variação:**

```
--- Variação {N} do Post #{posição_original} ---
Elemento literário: {nome do elemento canônico}
Formato: {Reels / Carrossel / Caption}
Objetivo: {objetivo escolhido}

[CONTEÚDO COMPLETO AQUI]

Caption:
[legenda completa com hashtags]
---
```

**Regra dos elementos literários:** cada variação usa um elemento **diferente**,
escolhido dentro do grupo do objetivo (ver `references/elementos-por-objetivo.md`).
Nunca repetir o mesmo elemento em duas variações do mesmo post.

**Reforços específicos de variação de post:**
- **Preservar o ângulo central do post original.** O que muda é a estrutura, o
  tom e o elemento literário. Se o ângulo mudar, não é variação, é post novo.
- **Gancho não pode ser pergunta nem frase óbvia.** Cada variação abre com um
  elemento literário diferente (metáfora visual, antítese, setup, cena, revelação).
- **Entregar valor real dentro do próprio post/vídeo.** Cada variação ensina,
  revela ou provoca uma virada de perspectiva. Conteúdo que só promete não publica.
- **Produto não aparece nos primeiros slides / 3s.** Só aparece depois de
  estabelecer a tese ou no slide/momento de CTA.
- **Uma ideia por variação.** Cada variação defende UMA tese e leva a UM CTA.

**Profundidade obrigatória:**
- Gancho: afirmação não óbvia, contra-intuitiva ou específica. Nunca pergunta.
  Nunca genérico.
- Desenvolvimento: mínimo 2 parágrafos substanciais com argumento, ensinamento
  ou insight concreto.
- O conteúdo entrega valor por si só: quem lê aprende algo, tem virada de
  perspectiva ou se reconhece.

**Estrutura por formato:**

Roteiro de Reels (~45-60s):
```
[0-3s]   GANCHO    — Afirmação contra-intuitiva. Texto na tela + fala simultâneos.
[4-15s]  TEASE     — Expande o gancho, contextualiza o problema.
[16-42s] ENTREGA   — Ensina, demonstra ou revela algo concreto. Nunca só promete.
[43-48s] REGANCHO  — Texto na tela sintetizando a ideia central.
[49-55s] CTA       — Convite direto e leve.
```

Carrossel (7-10 slides):
- Slide 1: Gancho forte (elemento literário escolhido).
- Slides 2-8: conteúdo que avança o argumento, não repete o anterior.
- Slide final: CTA + identidade visual.
- Caption: mínimo 2 parágrafos + hashtags.

Caption (post estático):
- Abertura: gancho de 1-2 linhas.
- Desenvolvimento: 2-3 parágrafos com o argumento completo.
- CTA no final.
- Hashtags.

**Checklist antes de entregar cada variação:** rode pela `revisora` (se
disponível) ou aplique o checklist final de
[references/light-copy-minima.md](references/light-copy-minima.md). Em caso de
dúvida sobre uma regra específica, consulte a fonte completa do projeto.

### PASSO 6. Aprovação e Salvamento

Apresente todas as variações geradas e pergunte:

```
1. Aprovar e salvar
2. Quero ajustar algo
```

Após aprovação, salve em:
`meus-produtos/{ativo}/entregas/criativos/variacoes-{slug-produto}-{data}.md`

Formato do arquivo:
```markdown
# Variações de Posts Validados — {nome do produto}
Gerado em: {data}
Dashboard base: @{perfil} ({gerado_em do insights.json})

---

## Post Base #1
Tipo: {tipo} | Engajamento original: {eng}% | Data: {data}
Caption original: "{caption}"
URL: {url}

### Variação 1.1 — {Elemento Literário}
...

### Variação 1.2 — {Elemento Literário}
...

### Variação 1.3 — {Elemento Literário}
...

---

## Post Base #2
...
```

### PASSO 7. Próximo Passo

```
Variações salvas em meus-produtos/{ativo}/entregas/criativos/variacoes-{slug}-{data}.md

Próximos passos:
- /criativo-estatico para gerar as artes dos carrosséis
- /copy-anuncio para transformar os ângulos validados em anúncios pagos
```

---

## Regras

- Nunca gerar variação sem antes ler o `insights.json`. Sem ele, o fluxo não tem
  base de dados.
- O ângulo central do post original deve ser preservado nas 3 variações. O que
  muda é a estrutura, o tom e o elemento literário.
- Cada variação precisa ser completamente diferente da anterior. Proibido trocar
  só palavras do gancho.
- Aplicar Light Copy (revisora completa ou `references/light-copy-minima.md`)
  antes de mostrar qualquer variação ao usuário.
- Nunca usar o mesmo elemento literário em duas variações do mesmo post.
- Elemento literário sempre sai dos 26 canônicos (ver
  `references/elementos-por-objetivo.md`). "Prova social", "urgência",
  "escassez", "confissão" são gatilhos, não elementos: podem entrar como
  argumento, nunca como rótulo da variação.
- Se o post original tiver caption curta ou vaga, inferir o ângulo central a
  partir do engajamento e do tipo de conteúdo.
