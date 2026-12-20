# ARA 2647 — Earth Cartographer · Caves: Detailed Usage Guide

![Banner](banner.svg)

## English

ARA 2647 is a local-first, trilingual (EN/PT/ES) earth and climate agent page for an **Earth Cartographer** mapping **caves** and karst. Open `index.html` directly or via GitHub Pages; no account or network is required and notes stay on the device.

### Mapping a cave system
1. Fix the entrance with GNSS, record datum (e.g. WGS84/SIRGAS2000), altitude and estimated positional error; karst features move on maps when datums are mixed.
2. Survey grade matters: note instrument (tape/compass/clinometer, DistoX, LiDAR), station spacing and loop-closure error for every passage.
3. Plot surface and underground together: sinkholes, sinking streams, springs and lineaments above the cave explain passage direction and flood routes.
4. Symbolise consistently — stream passage, dry fossil level, breakdown, sediment fill, speleothems, bat roosts — and keep a legend with the map, in all three languages.

### Data care
- Protect sensitive locations: exact coordinates of vulnerable caves and roosts should not be published openly; share generalised locations publicly.
- Version every survey: date, team, grade and changes. A resurvey that shifts a passage is information, not an embarrassment.
- Cross-check old maps against new entrances; a "new" cave is often a known system from another portal.
- Export notes after fieldwork and run `node tests/run.mjs` before committing. Keep EN/PT/ES texts in parity.

## Português (pt-BR)

O ARA 2647 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), para um **Cartógrafo da Terra** que mapeia **cavernas** e carste. Abra `index.html` direto ou pelo GitHub Pages; nenhuma conta ou rede é necessária e as anotações ficam no dispositivo.

### Mapeando um sistema de cavernas
1. Fixe a entrada com GNSS, registre o datum (ex.: WGS84/SIRGAS2000), a altitude e o erro posicional estimado; feições cársticas "andam" no mapa quando datums são misturados.
2. O grau do levantamento importa: anote instrumento (trena/bússola/clinômetro, DistoX, LiDAR), espaçamento das estações e erro de fechamento de poligonal de cada galeria.
3. Plote superfície e subterrâneo juntos: dolinas, sumidouros, nascentes e lineamentos acima da caverna explicam a direção das galerias e as rotas de inundação.
4. Simbolize com consistência — galeria com rio, nível fóssil seco, desmoronamento, preenchimento sedimentar, espeleotemas, abrigos de morcegos — e mantenha uma legenda com o mapa, nos três idiomas.

### Cuidado com os dados
- Proteja locais sensíveis: coordenadas exatas de cavernas vulneráveis e abrigos não devem ser publicadas abertamente; compartilhe localizações generalizadas publicamente.
- Versione cada levantamento: data, equipe, grau e mudanças. Um re-levantamento que desloca uma galeria é informação, não constrangimento.
- Confira mapas antigos contra novas entradas; uma caverna "nova" costuma ser um sistema conhecido por outro portal.
- Exporte as anotações após o campo e rode `node tests/run.mjs` antes de commitar. Mantenha os textos EN/PT/ES em paridade.

## Español

ARA 2647 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), para un **Cartógrafo de la Tierra** que mapea **cuevas** y karst. Abre `index.html` directamente o mediante GitHub Pages; no se necesita cuenta ni red y las notas permanecen en el dispositivo.

### Mapeo de un sistema de cuevas
1. Fija la entrada con GNSS, registra el datum (p. ej. WGS84/SIRGAS2000), la altitud y el error posicional estimado; los rasgos kársticos se desplazan en el mapa cuando se mezclan datums.
2. El grado del levantamiento importa: anota instrumento (cinta/brújula/clinómetro, DistoX, LiDAR), espaciado de estaciones y error de cierre de cada galería.
3. Dibuja superficie y subterráneo juntos: dolinas, sumideros, surgencias y lineamientos sobre la cueva explican la dirección de las galerías y las rutas de inundación.
4. Simboliza con consistencia — galería con río, nivel fósil seco, derrumbe, relleno sedimentario, espeleotemas, refugios de murciélagos — y mantén una leyenda con el mapa, en los tres idiomas.

### Cuidado de los datos
- Protege lugares sensibles: las coordenadas exactas de cuevas vulnerables y refugios no deben publicarse abiertamente; comparte ubicaciones generalizadas en público.
- Versiona cada levantamiento: fecha, equipo, grado y cambios. Un nuevo levantamiento que desplaza una galería es información, no una vergüenza.
- Contrasta mapas antiguos con nuevas entradas; una cueva "nueva" suele ser un sistema conocido por otro portal.
- Exporta las notas tras el campo y ejecuta `node tests/run.mjs` antes de confirmar. Mantén los textos EN/PT/ES en paridad.
