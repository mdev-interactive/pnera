# Painel PNERA — Educação na Reforma Agrária

Painel analítico dos dados da **Pesquisa Nacional de Educação na Reforma Agrária**
(PNERA II e III — INCRA / Universidade de Brasília) sobre os cursos do **Pronera**.

Converte a planilha `OFICIAL PNERA_23-12-2026.xlsx` em JSON limpo e serve um
dashboard estático com filtros cruzados. **Não precisa de servidor, build nem
internet** — basta abrir `index.html`.

---

## Como usar

Abra `index.html` no navegador (duplo clique já funciona).

Há uma segunda página, `maps-interativo.html` — o mapa de círculos proporcionais
por município. **Ela é a única que precisa de internet** (ver abaixo).

A terceira, `creditos.html`, traz os créditos do projeto (ver
[Créditos](#créditos-creditoshtml)). Abre pelo botão **Créditos** no cabeçalho do
painel e pelo link no rodapé do painel e do mapa.

Para regerar os dados depois de atualizar a planilha:

```bash
node tools/xlsx-to-json.mjs
```

Sem argumento, o script pega a planilha `OFICIAL PNERA*.xlsx` mais recente na
raiz do projeto ou em `data/` — recente pela data no nome (`DD-MM-AAAA`), não
pela ordem alfabética. Para apontar outra, passe o caminho:
`node tools/xlsx-to-json.mjs "data/OFICIAL PNERA_03-09-2026-.xlsx"`.

As colunas são localizadas **pelo texto do cabeçalho** (linha 3), não pela letra.
A planilha de 16/09/2026 inseriu `SITUACAO` em `F` e empurrou todas as colunas
seguintes uma casa: com letras fixas, a conversão teria trocado município por
código e coordenador por titulação **sem acusar erro**. O casamento percorre os
cabeçalhos em ordem, então uma coluna nova no meio é inofensiva; se faltar uma
coluna essencial, o script aborta.

A planilha de 23/09/2026 dividiu `NOME DA ORGANIZACAO DEMANDANTE` em três
colunas: `MOVIMENTO / INSTITUICAO` (um movimento só), `COMUNIDADE` e
`ARTICULACAO DE MOVIMENTOS / INSTITUICOES` (vários movimentos juntos). O
conversor une as três na mesma lista `demandante.nomes` que o painel já usa e
guarda em `demandante.tipo` de qual coluna veio cada curso. Planilhas antigas,
com a coluna única, continuam funcionando.

A planilha de 23/12/2026 — a base atual — **voltou à coluna única**
`NOME DA ORGANIZACAO DEMANDANTE`. O conversor avisa que as três colunas faltam
(é esperado) e `demandante.tipo` sai vazio; o painel não usa esse campo. Os
totais são os mesmos de 23/09/2026; o que mudou foi o conteúdo:

- demandante revisto em 130 cursos (266 organizações distintas, eram 256) e
  abrangência preenchida em 3;
- o curso 494 passou de "Tecnologia em Agropecuária" (Ciências Agrárias) para
  "Tecnologia em Agroecologia" (Agroecologia).

Ela também trouxe dois vícios de digitação que o conversor passou a absorver:

- **organizações separadas só por quebra de linha** dentro da célula, sem `;`.
  Como a limpeza troca a quebra por espaço, dois nomes viravam um. Agora a
  quebra de linha separa nomes como o `;` (demandantes e parceiras);
- **códigos gravados como número decimal**: `41852.0` no número do instrumento,
  `1.4548732E7` no NUP, `2015.0` no ano de fim. Inteiro com ponto ou expoente
  volta a ser só dígitos; código só de dígitos passa intacto, zeros à esquerda
  incluídos (`0057905`).

Fica para corrigir **na planilha**: na linha 314 da aba `CURSOS GERAL`,
"SINDICATO … DE SANTAREMç" tem um `ç` digitado no lugar do `;`.

O nome do curso vem **só** da coluna `NOME PROCESSUAL DO CURSO` (D). A coluna
`CURSO (Ocultar)` (E) está desativada e o conversor a ignora.

O script imprime um relatório de sanidade. Os valores conferidos contra a aba
`CURSOS GERAL` são:

| Medida | Valor |
|---|---|
| Cursos | 587 |
| Matriculados | 203.229 |
| Concluintes | 96.194 |
| Turmas | 9.142 |
| Bolsistas | 5.718 |
| UFs | 27 |
| Municípios | 247 |
| Instituições realizadoras | 147 |
| Período | 1998–2026 (início) |
| Situação | 519 concluídos · 68 em andamento |

Se algum número divergir, a conversão quebrou — não publique.

Ante a planilha de 16/09/2026: entraram dois cursos novos no RJ (linha 586,
“Especialização em Trabalho, Educação e Movimentos Sociais”, 50 matriculados;
linha 587, “Educar para Emancipar”, EJA em Seropédica, sem nº de matriculados),
o que sobe cursos de 585 para 587, matriculados de 203.179 para 203.229 e turmas
de 9.129 para 9.142. As três Licenciaturas em Ciências Sociais saíram de
“Saúde e Serviço Social” para uma área temática nova, **Ciências Sociais**.
Concluintes, bolsistas, UFs, municípios e instituições não mudaram.

Ante a planilha de 03/09/2026, os totais mudaram em um único ponto: a linha 472
(“Formação de Educadores de EJA”) moveu 1.394 de *meta final* para
*matriculados*, o que sobe matriculados de 201.785 para 203.179 e desce a meta
final na mesma medida. Todo o resto — cursos, turmas, concluintes, bolsistas,
UFs, municípios e instituições — bate com a conversão anterior.

As medidas **Concluintes** (e a taxa de conclusão derivada dela) e **Bolsistas**
seguem sendo extraídas e conferidas aqui, mas **não são exibidas no painel** nem
no CSV exportado — permanecem apenas como checagem de sanidade da conversão.

A geometria do mapa (`assets/js/uf-paths.js`) já está gerada e versionada.
Só precisa ser refeita se a malha do IBGE mudar:

```bash
node tools/build-uf-map.mjs
```

As coordenadas dos municípios (`assets/js/municipio-coords.js`), usadas pela
camada de círculos do mapa do painel e pelo mapa interativo, também já estão
geradas. Refaça só se a planilha passar a citar municípios novos:

```bash
node tools/build-municipio-coords.mjs
```

O relatório tem de fechar em **246 de 246 municípios resolvidos, 0 faltando**. O
script quebra se algum código ficar sem coordenada, sem nome ou com coordenada
fora do Brasil — um círculo no lugar errado é pior que nenhum círculo.

### Ao publicar: incremente a versão dos assets

O painel é estático e sem build, então o navegador cacheia CSS e JS pelo
caminho do arquivo. Para que uma correção chegue a quem já abriu o painel, cada
asset próprio é carregado com um selo de versão em `index.html`:

```html
<link rel="stylesheet" href="assets/css/app.css?v=2">
<script src="assets/js/app.js?v=2"></script>
```

**Sempre que alterar qualquer arquivo em `assets/css/` ou `assets/js/`,
incremente esse número em todas as linhas com `?v=` no `index.html`, no
`maps-interativo.html` e no `creditos.html`.** URL nova,
download novo. O `assets/vendor/` fica de fora: Bootstrap e Chart.js só mudam
quando o arquivo é substituído por outra versão.

O selo só resolve se o próprio `index.html` não vier do cache. Ele carrega um
`<meta http-equiv="Cache-Control" content="no-cache">` como reforço, mas o
correto é o servidor mandar esse cabeçalho para o HTML — e, aí sim, cache longo
para `assets/` (as URLs versionadas tornam isso seguro).

### Manual do Usuário

`Manual do Usuário - DATAPRONERA.pdf` (25 páginas, versão 1.0 de 24/11/2026)
segue o modelo “Manual do Usuário - SIGLA DO SISTEMA.docx” do INCRA/DOT: capa,
histórico de revisões, sumário e capítulos de visão geral, acesso, filtros e
busca, as seis abas, recursos dos cartões, mapa interativo e observações sobre
os dados, com 17 capturas de tela do painel. As capturas mostram a base de
23/09/2026 (587 cursos). A base de 23/12/2026 tem os mesmos totais, então os
números do manual continuam valendo; se a interface ou os totais mudarem, ele
precisa ser refeito.

A fonte editável é `Manual do Usuário - DATAPRONERA.docx`. Ao alterá-la,
atualize o sumário no Word (clique no sumário › Atualizar campo › Atualizar o
índice inteiro) e exporte de novo o PDF (Arquivo › Salvar como › PDF), para os
dois arquivos não divergirem.

---

## Estrutura

```
index.html                      o painel
maps-interativo.html            o mapa de círculos proporcionais (exige internet)
creditos.html                   créditos do projeto (página estática, sem JS)
Manual do Usuário - DATAPRONERA.pdf   manual do usuário (modelo INCRA/DOT)
Manual do Usuário - DATAPRONERA.docx  o mesmo manual, editável no Word
tools/
  xlsx-to-json.mjs              conversor, sem dependências
  build-uf-map.mjs              gera o SVG das 27 UFs a partir da malha do IBGE
  build-municipio-coords.mjs    gera os centroides dos 246 municípios (IBGE)
data/
  OFICIAL PNERA_23-12-2026.xlsx   planilha original, base atual (nunca é modificada)
  OFICIAL PNERA_*.xlsx            planilhas anteriores, guardadas para comparação
  pnera.json                    587 cursos normalizados
  pnera.meta.json               dicionários, coberturas e totais
  ibge-uf.geojson               malha das UFs em cache
  ibge-municipios/              malhas municipais em cache (6 MB, fora do git)
assets/
  vendor/                       Bootstrap 5.3.3, Chart.js 4.4.4 e Leaflet 1.9.4 locais
  img/logo_pronera.png          logo do Pronera (original)
  img/logo_pronera-impressao.png  a mesma, aparada, no rodapé impresso
  img/logo-pronera-desenho.jpeg   desenho do Pronera, ao lado dela no rodapé
  img/logo_pronera-dashboard.png  logo oficial, no cabeçalho das duas páginas
  css/theme.css                 tokens (paleta, tipografia, superfícies)
  css/app.css                   layout e componentes
  css/maps-interativo.css       estilos do mapa interativo (só dessa página)
  css/creditos.css              estilos da página de créditos (só dessa página)
  js/dataset.js                 os dados embutidos (para funcionar em file://)
  js/uf-paths.js                paths SVG das UFs e os parâmetros da projeção
  js/municipio-coords.js        lat/lon e nome acentuado dos 246 municípios
  js/data.js                    formatação e agregação
  js/filters.js                 estado dos filtros, cruzamento e URL
  js/charts.js                  padrões de marca, ciclo de vida dos cartões e a impressão de um cartão
  js/map.js                     mapa do painel: círculos por município e aparato cartográfico
  js/views.js                   definição de cada visual
  js/table.js                   base de dados, detalhe e exportação CSV
  js/quadros.js                 aba Quadros: relatórios tabulares, CSV e impressão
  js/app.js                     montagem do painel
  js/maps-interativo.js         lógica do mapa interativo (só dessa página)
```

`data/pnera.json` e `assets/js/dataset.js` têm o mesmo conteúdo. O `.json` é o
artefato de dados; o `.js` existe porque `fetch()` é bloqueado no protocolo
`file://`, e o painel precisa abrir sem servidor.

---

## O que o painel faz

Seis visões, todas governadas pelo **mesmo painel de filtros** (nunca filtro
por cartão):

- **Visão geral** — KPIs, cursos iniciados por ano, matriculados por área
  temática, nível de ensino e macrorregião.
- **Territórios** — mapa “Brasil - Número de Cursos do Pronera por Município”
  (o título acompanha o seletor de medida: com “matriculados”, vira “Número de
  Matriculados”): círculos proporcionais por município, com cruzetas de coordenada, norte,
  legenda e escala gráfica (clique no círculo ou no estado filtra); ranking
  das 27 UFs, municípios e superintendências do INCRA.
- **Cursos e áreas** — matriz área temática × nível, roscas de composição por
  modalidade, nível e área temática (clique na fatia filtra), composição das
  modalidades por macrorregião, duração e meta de vagas × matrículas efetivas.
- **Instituições e redes** — instituições realizadoras, natureza, titulação da
  coordenação, organizações demandantes e parceiras.
- **Base de dados** — tabela completa ordenável, detalhe do curso e exportação
  do recorte em CSV.
- **Quadros** — relatórios tabulares: organizações demandantes por
  macrorregião (tabela cruzada), por superintendência, por estado e por
  município (agrupadas, recolhíveis), e o quadro das instituições que
  realizaram os cursos. Cada quadro tem busca, exportação CSV e impressão.

**Todo cartão imprime sozinho.** No canto de cada cartão — os 19 gráficos, o
mapa, os quadros e a base de dados — há um botão de impressora que manda só
aquele cartão para a folha, com o recorte que está na tela. A folha leva o que o
cartão mostra no momento: se o gêmeo em tabela estiver ligado, saem os números,
não o desenho.

Filtros disponíveis: situação (concluído / em andamento), fase, área temática,
nível, modalidade, área do conhecimento, macrorregião, UF, superintendência,
município, natureza da instituição, instituição, organização demandante,
instrumento, período de início e busca textual livre. (O filtro “matrículas por
curso” está desativado; a lógica segue em `filters.js` — ver comentário em
`GRUPOS`, `app.js`.)

Os filtros são **cruzados**: a contagem ao lado de cada opção mostra quantos
cursos sobrariam se ela fosse marcada, considerando os outros filtros ativos.
Opções que zeram ficam desabilitadas em vez de desaparecer, para a lista não
pular sob o cursor.

O estado inteiro vive no hash da URL — dá para compartilhar um recorte:

```
index.html#aba=territorios&areaTematica=Agroecologia&uf=Bahia~Paraná&de=2010&ate=2020
```

---

## Mapa interativo (`maps-interativo.html`)

Página à parte, com CSS e JS próprios. O mapa do painel já mostra o município,
mas sobre a malha calada do IBGE; aqui os mesmos 246 pontos entram sobre base
cartográfica com zoom, escala e reenquadramento — para localizar de fato o
lugar, não só a nuvem.

Duas séries de círculos sobrepostas, no desenho do Atlas da Questão Agrária:

| Série | Cor | Medida |
|---|---|---|
| Matriculados | folha (`--series-1`) | soma de matriculados no município |
| Cursos | terracota (`--series-4`) | nº de cursos realizados no município |

Terracota e não vermelho puro porque é o slot 4 da paleta já validada — cor nova
não se inventa nem no mapa.

**Área proporcional, nunca raio.** `r = 3 + 27·√(v/máx)`. Escalar o raio pelo
valor bruto infla os grandes ao quadrado; é o erro clássico deste tipo de mapa.
A escala é recalculada a cada filtro, e a legenda de círculos concêntricos diz
isso. Dentro de cada série os círculos entram do maior para o menor, para que os
pequenos fiquem por cima e continuem clicáveis.

**Cobertura declarada, como no resto do painel.** 558 dos 587 cursos têm
município na fonte; os 29 restantes ficam fora do mapa e o rodapé diz quantos
são. Ausência de matriculados nunca vira zero.

**Coordenadas.** A planilha traz o código IBGE de 7 dígitos, não a coordenada.
`tools/build-municipio-coords.mjs` resolve os 246 códigos no centroide do maior
anel da malha do IBGE (mesmo critério que ancora as siglas das UFs) e traz de
quebra o **nome acentuado** do município — que na planilha vem sem acento.

**Filtros próprios e enxutos:** situação, fase, área temática, nível,
macrorregião, UF, período de início e busca livre, com chips e estado no hash
da URL. Sem contagem
cruzada por opção — essa complexidade fica no painel principal (`js/filters.js`).

```
maps-interativo.html#macrorregiao=Sul&areaTematica=Agroecologia&de=2010&ate=2015
```

### Esta página precisa de internet

O fundo vem dos tiles do **OpenStreetMap** — é a única dependência de rede do
projeto inteiro. Sem conexão a página abre, os 246 círculos aparecem sobre o
plano trigo, filtros e tabela funcionam; só o mapa de fundo fica vazio, e um
aviso abaixo do mapa explica por quê. A atribuição do OpenStreetMap é exigência
da licença e não pode ser removida.

O Leaflet fica vendorizado em `assets/vendor/`, como Bootstrap e Chart.js — CDN
continua fora do projeto. Os tiles do OSM passam por
`filter: saturate(.32)` para o fundo recuar e os círculos, que são o dado,
ficarem em primeiro plano.

---

## Créditos (`creditos.html`)

Página estática com os créditos do projeto **Desafios do acesso, ingresso e
permanência dos e das jovens do campo no ensino superior**, transcritos de
`Creditos-PRONERA.pdf` (23/12/2026): coordenador do projeto, identificação
institucional, coordenação da pesquisa, elaboração (14 nomes) e a equipe de TI
que desenvolveu o painel. Mesmo cabeçalho do painel, com **Voltar ao painel**;
sem dados nem JavaScript, abre sem internet e imprime como uma folha limpa
(sem cartão nem sombra).

O texto está escrito direto no HTML. Para acrescentar ou corrigir um nome,
edite `creditos.html`; os estilos ficam em `assets/css/creditos.css`. O botão
**Voltar ao painel** (`.topbar__back`) saiu de `maps-interativo.css` para
`app.css`, porque agora serve às duas páginas secundárias.

---

## Decisões que valem saber

**Fonte única.** Só a aba `CURSOS GERAL` é lida. As outras 36 abas — 35 ocultas
mais a `CURSOS FINALIZADOS`, visível — são recortes da mesma aba, deslocados uma
coluna à esquerda; `LINGCOMART` e `SC` são cópias integrais desatualizadas.
Usá-las duplicaria registros: `CURSOS FINALIZADOS` traz 586 linhas que já estão
todas na `CURSOS GERAL`, uma delas repetida.

**Ausência não é zero.** A planilha marca dado faltante como `NAO LOCALIZADO`, e
isso é frequente: 88 cursos sem nº de matriculados e 154 sem
concluintes. Tudo isso vira `null`, fica **fora dos cálculos**, e
cada cartão declara no rodapé sua base real (“base: 499 de 587 cursos com nº de
matriculados”). Médias e taxas nunca são diluídas por zeros inventados.

**Normalização.** Números com sufixo `.0` do Excel, variantes de macrorregião
(`NORDETE`, `CENTRO OESTE`), níveis duplicados (`SUPERIOR` / `NIVEL SUPERIOR`),
espaços duplos e campos multivalorados separados por `;` são resolvidos no
conversor. Acentos são restaurados nas listas fechadas (UFs, áreas, níveis,
modalidades, naturezas); nomes próprios de municípios e pessoas permanecem sem
acento, como estão na fonte. A macrorregião é derivada da UF, que é mais
confiável que a coluna de região.

**Ferramentas em Node, sem dependências.** Os três scripts de `tools/` importam
apenas a biblioteca padrão (`node:fs`, `node:path`, `node:zlib`, `node:url`): o
`.xlsx` é descompactado e lido direto, sem pacote de terceiros. Não há
`npm install`, `package.json` nem cadeia de suprimentos para auditar, e a
conversão inteira leva ~0,8 s. Python foi considerado e descartado: exigiria
`openpyxl` (pip e ambiente virtual, num projeto cuja regra é não depender de
instalação nem de rede) ou reescrever do zero as 997 linhas já validadas do
conversor — sem ganho de velocidade, já que `openpyxl` monta um modelo de
objetos célula a célula. Node ainda mantém uma só linguagem nas duas pontas: o
conversor escreve `assets/js/dataset.js`, que é JavaScript, e as regras de
normalização falam o mesmo vocabulário de `data.js` e `filters.js`. Python
continua útil fora do pipeline, para análise avulsa e conferência da planilha.

**Cores.** A paleta é agro, mas foi **validada, não escolhida a olho**: 7 slots
categóricos em ordem fixa, pior par adjacente com ΔE 16,6 sob protanopia e
deuteranopia e 20,6 em visão normal (OKLab ×100; alvo 8 e piso 15). Sete e não
oito porque nenhum oitavo tom agro passou o piso de visão normal — verdes,
ocres e marrons se aglomeram justamente onde a visão de cores colapsa. Passado o
sétimo, a cauda vira “Outros” em cinza; nunca uma cor nova.

A matriz área × nível usa rampa sequencial de um só tom (verde, 5 passos,
lightness monótona), com o passo mais claro recuando até a superfície de
propósito — significa “perto de zero”. As roscas de composição seguem a mesma
divisão: dimensão nominal (modalidade, área temática) recebe os slots
categóricos com a cauda em cinza; dimensão ordinal (nível) segue a ordem da
escala e recebe a rampa, **interpolada** entre os passos quando há mais
categorias que passos — arredondar para o passo mais próximo daria a mesma cor a
dois níveis vizinhos, e em fatias encostadas isso apaga a fronteira. O buraco da
rosca guarda o total do recorte: a proporção está no ângulo, o número absoluto
não depende do tooltip.

**O mapa do painel é monocromático.** A malha das UFs é base, não dado:
preenchimento neutro uniforme (`--seq-empty`, um passo mais escuro em
`--border-strong` na UF filtrada) e divisas em contorno hairline. Nenhuma sigla
de estado. Todo o dado vive nos círculos por município, em terracota
(`--series-4`) — o mesmo slot do mapa interativo. Uma coroplética de estado
sobre os círculos disputaria a mesma leitura duas vezes e, pior, faria o Pará
inteiro parecer homogêneo justamente onde o círculo mostra o contrário. Área
proporcional ao valor (raio pela raiz quadrada) e legenda de anéis concêntricos,
como no mapa interativo.

**Aparato cartográfico dentro do SVG.** Quatro cruzetas de coordenada (0°/70°O,
0°/40°O, 25°S/60°O, 25°S/40°O), seta de norte, escala gráfica em km e a legenda
dos círculos ficam no próprio desenho — não em HTML ao lado. Legenda e escala
levam os cabeçalhos “Legenda” e “Escala”, no mesmo estilo (`text.map-heading`). Assim o mapa
continua completo se virar imagem, e o aparato acompanha qualquer largura.
Posições verificadas por ponto-em-polígono contra as 27 UFs e os 246 municípios:
nenhuma peça cai sobre a malha ou sobre um círculo.

**A escala declara a latitude.** Mercator não tem escala única — a mesma unidade
vale 4,43 km no equador e 3,83 km em 30° S. A barra é calculada em 15° S, a
latitude média da nuvem de pontos, e traz a nota `km · em 15° S`. Sem declarar,
a barra seria uma afirmação falsa em metade do mapa. O comprimento sai de
`UF_MAP.projection.scale`, nunca de número fixo.

**Aparato escala por peça, não por fonte.** O texto está em unidades do viewBox,
calibrado para o cartão largo (~600 px de SVG, rótulo a ~11 px). Onde a grade
colapsa, o SVG cai para ~360 px; aumentar só a fonte quebraria o encaixe — o
número da escala ficaria mais largo que o segmento. Então cada peça cresce por
inteiro em torno da própria âncora (`ajustarAparato` em `assets/js/map.js`),
mantendo a razão entre texto, barra e cruzeta.

**Impressão: um mecanismo só, para todo cartão.** O botão de impressora marca o
cartão (`is-print-target`) e liga um modo no `body` (`imprimindo-cartao`); o CSS
esconde tudo que não está no caminho até ele. Não há segunda janela nem cópia
paralela da página para manter em dia — a folha sai com o tema, a legenda de
cores e a nota de cobertura que já estão na tela. O motor vive em
`Viz.imprimirCartao` (`assets/js/charts.js`) e serve gráfico, mapa, quadro e base
de dados; antes eram três implementações quase iguais, que divergiriam na
primeira correção.

Saem da folha a dica de uso (“clique na fatia…”), os seletores e as barras de
busca e ordenação: no papel não há o que clicar. Entram dois apensos que só
existem ali — a linha do recorte (filtros ativos, nº de cursos e data), porque o
painel de filtros não vai junto e sem ela a folha não diz de que recorte é, e um
rodapé em dois blocos: à esquerda o crédito em duas linhas — **PRONERA**, Fonte:
Data Pronera, 2026, e o endereço https://mdev-interactive.github.io/pnera/ —, à
direita duas imagens lado a lado: o desenho do Pronera
(`assets/img/logo-pronera-desenho.jpeg`, a 16 mm — os ~60 px pedidos) e, ao lado,
a logo (`assets/img/logo_pronera-impressao.png`, cópia aparada da original, a
9,8 mm de altura). O ano do crédito não é fixo no código: sai da data de
conversão da planilha, então planilha nova atualiza o ano sozinha. A impressão
espera as duas imagens carregarem antes de abrir o diálogo. Em
cartão de tabela longa, que pode virar várias folhas, a linha do recorte vai no
topo, sob o título; na figura ela fecha o desenho, como legenda.

**A logo do cabeçalho é a oficial do projeto.** No lugar do ícone desenhado e do
título "PNERA", a topbar do `index.html` e do `maps-interativo.html` mostra
`assets/img/logo_pronera-dashboard.png` (250×71, fundo transparente) a 40 px de
altura — 32 px em tela de celular —, com o subtítulo da página ao lado, separado
por um filete: "DATAPRONERA - Banco de dados do PRONERA" no painel e "Mapa
interativo · círculos proporcionais" no mapa. A altura cabe na topbar de 64 px sem esticá-la.

**O mapa imprime em folha limpa.** Só o título, o desenho e o crédito: a linha do
recorte e a nota de cobertura (“base: 558 de 587 cursos com município
localizado”) ficam de fora. O desenho já ocupa a página inteira, e as duas linhas
encavaladas entre o mapa e o crédito poluíam a folha. Na tela nada muda — o
recorte e a base continuam declarados ali, como em todo cartão. É o único cartão
assim, e diz isso de forma declarativa: `impressaoLimpa: true` na sua spec
(`assets/js/views.js`).

**O gráfico vai à folha como imagem, não como `<canvas>`.** O canvas é um bitmap
do tamanho que tinha na tela: esticado até a largura da página, deformaria
texto, barras e fatias. Antes de imprimir, o cartão congela o gráfico em PNG com
`devicePixelRatio` 3 — o papel tem muito mais pontos por polegada que a tela, e
no ratio da tela o desenho sairia serrilhado. A imagem some quando a impressão
termina. Se a exportação falhar, o canvas volta a valer: a folha nunca sai em
branco. O mapa não precisa disso — é SVG, e escala sozinho.

**A imagem do gráfico tem teto de altura: 200mm.** A largura acompanha a
página, mas um gráfico alto e estreito esticado até essa largura passa da
folha. Era o caso de "Estados com mais cursos": 27 barras dão 974px de altura
numa coluna span-5, e na largura da página a imagem chegava a ~390mm, mais que
uma A4 inteira. Como imagem não se divide e o cartão pede `break-inside:
avoid`, o navegador soltava duas folhas em branco antes do gráfico e o rodapé
caía por cima das barras. Com o teto (A4 retrato menos margens, título, nota,
legenda e rodapé), a imagem encolhe mantendo a proporção e o cartão sai numa
folha só. Os gráficos baixos e largos nunca chegam ao teto e saem como antes —
conferido imprimindo os 17 cartões de gráfico: todos em uma página.

**Nenhuma tabela sai cortada na margem.** Na tela as larguras mínimas e o
`nowrap` existem porque há rolagem horizontal; no papel não há para onde rolar,
então na folha o cabeçalho quebra linha e as larguras mínimas caem. A quebra de
palavra é `break-word`, nunca `anywhere`: `anywhere` entra no cálculo da largura
mínima da coluna e o navegador passa a quebrar no meio de qualquer palavra —
“2026” vira “2.0 26” e “UF” vira “U F”. Número não quebra nunca. Onde as colunas
ainda não cabem em retrato — a base de dados, com 12 colunas, e o quadro das
instituições, com 11 — a impressão injeta `@page { size: A4 landscape }` só para
aquela folha. A base de dados imprime a página que está na tela, não o recorte
inteiro, e a legenda diz qual é: imprimir 587 linhas sem pedir seriam dezenas de
folhas de surpresa.

**Dimensão nominal em barras usa um único tom.** O comprimento da barra já mostra
o valor; colorir cada barra de um jeito gastaria o canal de identidade
duplicando o que o eixo diz. Já nível, titulação e duração **têm ordem natural**,
então recebem a rampa clara→escura.

**Um eixo, sempre.** Medidas comparadas no mesmo gráfico têm de compartilhar a
unidade e o eixo. Não existe gráfico de eixo duplo no painel.

**Rankings não têm barra “Outros”.** Uma barra somando 400 cursos achataria as 12
primeiras e esconderia a comparação que o ranking existe para mostrar. A cauda
fica de fora e o rodapé diz quantas categorias ficaram — nada é truncado em
silêncio.

**Rótulos por sigla.** Nomes longos de entidades são reduzidos à sigla entre
parênteses (`FETAGRI PA`, não `Federacao dos Trabalhadores n…`), porque é a sigla
que as distingue. O nome completo aparece no tooltip e na tabela.

**Ano não é quantidade.** Na base de dados, as colunas Início e Fim alinham à
direita como número, mas sem separador de milhar: com ele, 2026 era escrito
“2.026”. O formato é declarado na própria coluna (`fmt` em
`assets/js/table.js`); turmas e matriculados seguem com o separador, que ali
ajuda a ler.

**Todo gráfico tem gêmeo em tabela.** O botão no canto de cada cartão troca o
desenho pelos números. Nenhum valor depende de passar o mouse.

**Acessibilidade.** Contraste AA na tinta (16,1:1 primária, 7,0:1 secundária,
4,6:1 muted), foco visível, navegação por teclado no mapa e nos filtros, faixa
inteira da categoria como alvo de clique (o vão entre barras não é zona morta),
`aria-label` descritivo nos visuais e respeito a `prefers-reduced-motion`.

---

## Limitações conhecidas

- Nomes de municípios, pessoas e entidades vêm sem acento na planilha e assim
  permanecem no painel — restaurá-los exigiria uma base externa de topônimos.
  A exceção é o mapa interativo: lá o nome do município vem acentuado da API de
  localidades do IBGE, junto com a coordenada.
- `meta inicial` (46% de cobertura) e `meta final` (35%) são esparsos; a
  dispersão meta × matrícula cobre 182 dos 587 cursos e diz isso no rodapé.
- Alguns anos de fim são previsões (cursos de graduação iniciados em 2025 com
  término em 2030), como registrado na fonte.
- O painel é deliberadamente **light**, sem tema escuro.
- O `maps-interativo.html` **não tem botão de impressão**, por enquanto. Todo
  cartão do painel imprime, mas ali o desenho é um mapa Leaflet: os tiles do
  OpenStreetMap só existem para o tamanho que está na tela, e numa folha de
  outra largura o fundo sairia com faixas vazias. Imprimir essa página pede
  outra técnica — congelar o tamanho do mapa ou rasterizar antes de imprimir —
  e isso ficou para depois.
