# ARA 2692 · Earth Cartographer · Horizons — Usage Guide

![Banner](banner.svg)

## English

### What this agent does
ARA 2692 is the Earth Cartographer of the Horizons theme: a local-first, trilingual (EN/PT/ES) earth & climate agent about mapping what the horizon shows. It combines a horizon-distance and dip calculator with searchable facts, a quiz, favourites, local notes and an interactive challenge, connecting eye height, bearing, scale, coordinates and Earth curvature. A map is an argument about the world; this agent helps you make it carefully.

### Getting started
1. Open `index.html` or the GitHub Pages site. No account, server or network for the core page.
2. Choose EN, PT or ES; labels, facts and quiz follow.
3. Enter eye height and note horizon distance and dip. Record the bearing of each skyline landmark and estimate its distance.
4. Sketch a horizon profile in local notes: left-to-right bearings, landmark names, estimated distances and uncertainty.

### Cartographer's toolkit
- **Bearing discipline:** state true vs. magnetic bearing and declination if known.
- **Scale honesty:** label near, middle and far layers; a horizon profile compresses depth.
- **Coordinates:** record the viewpoint's latitude/longitude, not distant landmarks you have not visited.
- **Projection awareness:** flat maps distort, especially near the poles.
- **Curvature:** dip grows with eye height; coastal cartographers used this long before satellites.

### Local-first data and limits
Notes, favourites and quiz progress stay in your browser; no telemetry, account or cloud sync. Export what you want to keep. This agent teaches mapping concepts; it is not a survey instrument or navigation chart — use official charts for navigation.

## Português

### O que este agente faz
O ARA 2692 é o Cartógrafo da Terra do tema Horizons: agente local-first e trilíngue (EN/PT/ES) sobre mapear o que o horizonte mostra. Combina calculadora de distância e depressão do horizonte com fatos pesquisáveis, quiz, favoritos, notas locais e desafio interativo, ligando altura dos olhos, rumo, escala, coordenadas e curvatura da Terra.

### Primeiros passos
1. Abra `index.html` ou o GitHub Pages, sem conta, servidor ou rede na página principal.
2. Escolha EN, PT ou ES.
3. Informe a altura dos olhos, anote distância e depressão, registre o rumo de cada marco e estime distâncias.
4. Desenhe um perfil do horizonte nas notas locais, com rumos, nomes, distâncias e incerteza.

### Ferramentas do cartógrafo
- **Rumo:** diga se é verdadeiro ou magnético e anote a declinação.
- **Escala honesta:** rotule camadas próxima, média e distante.
- **Coordenadas:** registre as do ponto de observação.
- **Projeções:** mapas planos distorcem, sobretudo perto dos polos.
- **Curvatura:** a depressão cresce com a altura dos olhos.

### Dados locais e limites
Notas, favoritos e quiz ficam no navegador, sem telemetria ou nuvem. Este agente ensina conceitos; não é instrumento de agrimensura nem carta de navegação.

## Español

### Qué hace este agente
ARA 2692 es el Cartógrafo de la Tierra del tema Horizons: agente local-first y trilingüe (EN/PT/ES) sobre mapear lo que muestra el horizonte. Combina calculadora de distancia y depresión del horizonte con datos buscables, cuestionario, favoritos, notas locales y desafío interactivo, uniendo altura de los ojos, rumbo, escala, coordenadas y curvatura terrestre.

### Primeros pasos
1. Abre `index.html` o GitHub Pages, sin cuenta, servidor ni red en la página principal.
2. Elige EN, PT o ES.
3. Indica la altura de los ojos, anota distancia y depresión, registra el rumbo de cada hito y estima distancias.
4. Dibuja un perfil del horizonte en tus notas locales, con rumbos, nombres, distancias e incertidumbre.

### Herramientas del cartógrafo
- **Rumbo:** di si es verdadero o magnético y anota la declinación.
- **Escala honesta:** etiqueta capas cercana, media y lejana.
- **Coordenadas:** registra las del mirador.
- **Proyecciones:** los mapas planos distorsionan, sobre todo cerca de los polos.
- **Curvatura:** la depresión crece con la altura de los ojos.

### Datos locales y límites
Notas, favoritos y cuestionario quedan en tu navegador, sin telemetría ni nube. Este agente enseña conceptos; no es instrumento topográfico ni carta de navegación.

## Development / Desenvolvimento / Desarrollo

```bash
node tests/run.mjs
```

Tests verify page, three READMEs, guide and banner with EN/PT/ES parity. / Testes verificam página, três READMEs, guia e banner com paridade EN/PT/ES. / Las pruebas verifican página, tres README, guía y banner con paridad EN/PT/ES.
