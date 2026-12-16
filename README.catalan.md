# ta05-g05-gonzalezJoel-valyaevAlexander-AsixC1

<div align="center">

# Portfoli personal · TA05 Web: HTML, CSS i JavaScript

**CFGS Administració de Sistemes Informàtics en Xarxa (ASIX) · Mòduls 0373 · 1665 · 170 · Curs 26/27**

![HTML5](https://img.shields.io/badge/HTML5-semàntic-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-responsiu-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-181717?logo=github&logoColor=white)
![Estat](https://img.shields.io/badge/estat-lliurat-success)

### [Veure el portfoli en directe](https://<usuari>.github.io/<repositori>/)

*Institut Tecnològic de Barcelona · [itb.cat](https://www.itb.cat/)*

</div>

---

> **Abans de lliurar:** substitueix tots els textos entre `<...>` (usuari, repositori, parella, grup, projectes, funcionalitats JS…) per les teves dades reals i elimina aquest avís.

## Índex

1. [Descripció](#descripció)
2. [Autoria](#autoria)
3. [Demo i enllaços](#demo-i-enllaços)
4. [Disseny previ](#disseny-previ)
5. [Estructura del projecte](#estructura-del-projecte)
6. [Arquitectura HTML](#arquitectura-html)
7. [Pàgines del web](#pàgines-del-web)
8. [Funcionalitats JavaScript](#funcionalitats-javascript)
9. [Formulari de contacte](#formulari-de-contacte)
10. [Disseny CSS i responsiu](#disseny-css-i-responsiu)
11. [Accessibilitat i bones pràctiques](#accessibilitat-i-bones-pràctiques)
12. [Com executar-lo en local](#com-executar-lo-en-local)
13. [Publicació a GitHub Pages](#publicació-a-github-pages)
14. [Compliment dels requisits](#compliment-dels-requisits-de-lenunciat)
15. [Resultats d'aprenentatge treballats](#resultats-daprenentatge-treballats)
16. [Aportacions personals](#aportacions-personals)
17. [Recursos i crèdits](#recursos-i-crèdits)

---

## Descripció

Aquest repositori conté el **portfoli personal** desenvolupat per a la tasca **TA05 – Web: HTML, CSS** del mòdul *0373 Llenguatge de Marques*.

El projecte és un lloc web multipàgina, escrit amb **HTML5 semàntic**, estilitzat amb un **fitxer CSS extern** i amb interactivitat feta amb **JavaScript pur** (sense frameworks), pensat per presentar qui sóc, què sé fer i quins projectes he desenvolupat. Està dissenyat amb enfocament ***mobile-first*** i publicat a **GitHub Pages**.

> El treball s'ha fet en parella: l'equip comparteix disseny i funcionalitats, però **cada membre publica el seu portfoli amb les seves pròpies dades**.

## Autoria

| Rol | Nom | GitHub |
| --- | --- | --- |
| Autor d'aquest portfoli | **Joel González** | [`@<usuari>`](https://github.com/<usuari>) |
| Company/a d'equip | `<Nom Cognom>` | [`@<usuari-parella>`](https://github.com/<usuari-parella>) |

- **Grup de classe:** `<A / B / C / D>`
- **Formadors:** Javier Amaya · Meritxell Durany
- **Nom del projecte:** `taXX-gXX-cognomNom-cognomNom-grupDeClasse`

## Demo i enllaços

| Recurs | Enllaç |
| --- | --- |
| Web publicat (URL pública) | `https://<usuari>.github.io/<repositori>/` |
| Repositori | `https://github.com/<usuari>/<repositori>` |
| Esbós inicial | [`docs/esbos/`](docs/esbos/) |
| Arbre d'etiquetes HTML | [Veure a la secció d'arquitectura](#arquitectura-html) |

## Disseny previ

Abans de programar es va dissenyar l'estructura visual de les pàgines (esbós dibuixat a mà o amb eines tipus Canva).

| Pàgina principal | Detall de projecte | Llistat de projectes | Contacte |
| :---: | :---: | :---: | :---: |
| ![Esbós home](docs/esbos/home.png) | ![Esbós detall](docs/esbos/detall.png) | ![Esbós llistat](docs/esbos/llistat.png) | ![Esbós contacte](docs/esbos/contacte.png) |

> Nota: afegeix les imatges a `docs/esbos/` o modifica les rutes.

## Estructura del projecte

```text
taXX-gXX-cognomNom-cognomNom-grupDeClasse/
│
├── index.html                  # Pàgina principal (home + 2 projectes destacats)
├── README.md
│
├── pages/
│   ├── projecte-1.html         # Detall del projecte destacat 1
│   ├── projecte-2.html         # Detall del projecte destacat 2
│   ├── projectes.html          # Llistat de tots els projectes
│   └── contacte.html           # Formulari de contacte
│
├── css/
│   └── style.css               # Full d'estils extern únic
│
├── js/
│   └── main.js                 # Funcionalitats JavaScript
│
├── img/                        # Logo, fotos i captures dels projectes
│
└── docs/
    └── esbos/                  # Esbós inicial i arbre d'etiquetes
```

> Ajusta l'arbre perquè coincideixi exactament amb la teva carpeta final.

## Arquitectura HTML

Totes les pàgines usen **etiquetes semàntiques** i comparteixen la mateixa capçalera i peu de pàgina per garantir coherència.

### Esquelet de la pàgina principal

| Bloc | Etiqueta | Contingut |
| --- | --- | --- |
| Metadades | `<head>` | `charset`, `viewport`, `description`, `author`, títol, enllaç a `style.css` |
| Capçalera | `<header>` | Logo + menú de navegació (`<nav>`) |
| Contingut | `<main>` | `<section>`, `<article>` i `<aside>` |
| Peu | `<footer>` | Copyright i xarxes socials |

### Arbre de jerarquia d'etiquetes (arrel: `<main>` de la pàgina principal)

```mermaid
graph TD
    main[main]
    main --> s1[section#presentacio]
    main --> s2[section#projectes-destacats]
    main --> s3[section#habilitats]
    main --> a1[aside#contacte-rapid]

    s1 --> h1[h1]
    s1 --> p1[p]
    s1 --> img1[img]

    s2 --> h2[h2]
    s2 --> art1[article.projecte]
    s2 --> art2[article.projecte]
    art1 --> t1[h3]
    art1 --> d1[p]
    art1 --> l1["a.btn → detall"]
    art2 --> t2[h3]
    art2 --> d2[p]
    art2 --> l2["a.btn → detall"]

    s3 --> h2b[h2]
    s3 --> ul[ul > li]

    a1 --> pa[p]
    a1 --> la["a.btn"]
```

> Nota: edita el diagrama perquè reflecteixi l'arbre real que vas treballar prèviament.

## Pàgines del web

| # | Pàgina | Fitxer | Descripció |
| --- | --- | --- | --- |
| 1 | **Inici** | `index.html` | Presentació personal i **2 projectes destacats**, cadascun enllaçat al seu detall. |
| 2 | **Projecte destacat 1** | `pages/projecte-1.html` | Descripció completa: objectiu, tecnologies, captures i resultat. |
| 3 | **Projecte destacat 2** | `pages/projecte-2.html` | Descripció completa: objectiu, tecnologies, captures i resultat. |
| 4 | **Tots els projectes** | `pages/projectes.html` | Llistat complet; els **dos primers** enllacen a la seva pàgina de detall. |
| 5 | **Contacte** | `pages/contacte.html` | Formulari amb validació de dades. |

### Projectes destacats

1. **`<Nom del projecte 1>`** – `<descripció breu>` · Tecnologies: `<...>`
2. **`<Nom del projecte 2>`** – `<descripció breu>` · Tecnologies: `<...>`

## Funcionalitats JavaScript

El projecte implementa **tres funcionalitats** en JavaScript pur (`js/main.js`):

| # | Funcionalitat | Descripció | Tècnica |
| --- | --- | --- | --- |
| 1 | `<Mode clar / fosc>` | Canvia el tema del web i recorda la preferència. | `classList.toggle`, `localStorage` |
| 2 | `<Menú hamburguesa>` | Obre i tanca el menú de navegació en mòbil. | Esdeveniments `click`, `aria-expanded` |
| 3 | `<Validació del formulari>` | Valida les dades abans d'enviar i mostra errors. | Expressions regulars, `addEventListener` |

> Substitueix les files per les funcionalitats que has implementat realment (altres idees: filtre de projectes per categoria, botó «tornar a dalt», comptador animat, galeria amb *lightbox*, typewriter…).

## Formulari de contacte

El formulari valida les dades **tant amb atributs HTML5 com amb JavaScript**:

| Camp | Control | Patró / Regla |
| --- | --- | --- |
| Nom | `required`, `minlength` | Només lletres i espais: `^[A-Za-zÀ-ÿ·'\s]{2,50}$` |
| Correu electrònic | `type="email"`, `required` | `^[^\s@]+@[^\s@]+\.[^\s@]{2,}$` |
| Telèfon (opcional) | `type="tel"`, `pattern` | `^(\+34)?[6-9][0-9]{8}$` |
| Assumpte | `required` | Entre 3 i 80 caràcters |
| Missatge | `required`, `minlength` | Mínim 10 caràcters |
| Privacitat | `checkbox required` | Cal acceptar-la per enviar |

Els errors es mostren en línia, sota cada camp, amb missatges clars i accessibles (`aria-live`).

## Disseny CSS i responsiu

Un únic fitxer extern: [`css/style.css`](css/style.css).

- **Variables CSS** (`:root`) per a colors, tipografia i espaiats.
- Estils definits per a **títols, paràgrafs, botons, formularis, llistes i imatges**.
- Ús de **colors, tipografies, marges, paddings i posicionament** (Flexbox i/o Grid).
- **Enllaços amb aspecte de botó** que canvien en passar el cursor (`:hover`) i en rebre focus (`:focus-visible`); són els que porten a les pàgines de detall.
- **Disseny responsiu** amb enfocament *mobile-first* i *media queries*:

| Dispositiu | Rang | Comportament |
| --- | --- | --- |
| Mòbil | < 600 px | Una columna, menú desplegable |
| Tauleta | 600 – 992 px | Targetes en dues columnes |
| Escriptori | > 992 px | Disseny complet, menú horitzontal |

## Accessibilitat i bones pràctiques

- Etiquetes semàntiques a **totes** les pàgines (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`).
- Atribut `alt` descriptiu a totes les imatges.
- Jerarquia correcta de títols (un sol `<h1>` per pàgina).
- Contrast de colors suficient i navegació completa per teclat.
- `<label>` associat a cada camp del formulari.
- Codi indentat, comentat i amb noms de classes coherents.
- Validat amb [W3C Markup Validator](https://validator.w3.org/) i [W3C CSS Validator](https://jigsaw.w3.org/css-validator/).

| Comprovació | Resultat |
| --- | --- |
| Validador HTML (W3C) | Sense errors |
| Validador CSS (W3C) | Sense errors |
| Lighthouse (Rendiment / Accessibilitat / SEO) | `<xx>` / `<xx>` / `<xx>` |

## Com executar-lo en local

**Requisits:** un navegador modern, [Visual Studio Code](https://code.visualstudio.com/) i l'extensió **Live Server**.

```bash
# 1. Clona el repositori
git clone https://github.com/<usuari>/<repositori>.git

# 2. Entra a la carpeta
cd <repositori>

# 3. Obre-la amb VS Code
code .
```

4. Fes clic dret sobre `index.html` → **Open with Live Server**.
5. El navegador s'obrirà a `http://127.0.0.1:5500/`.

> També es pot obrir `index.html` directament al navegador, però Live Server recarrega els canvis automàticament.

## Publicació a GitHub Pages

1. Puja el projecte al repositori (`git add . && git commit -m "Lliurament TA05" && git push`).
2. A GitHub: **Settings → Pages**.
3. A *Build and deployment*, selecciona **Deploy from a branch**.
4. Tria la branca `main` i la carpeta `/ (root)`, i desa.
5. Al cap d'un parell de minuts el web estarà disponible a:

```text
https://<usuari>.github.io/<repositori>/
```

## Compliment dels requisits de l'enunciat

### Contingut mínim

- [x] Pàgina principal amb informació general i **2 projectes destacats**
- [x] Cada projecte destacat enllaça a una **pàgina de detall** amb descripció
- [x] Pàgina amb el **llistat de tots els projectes** (els dos primers enllaçats al seu detall)
- [x] **Formulari de contacte** amb control de dades (patrons)
- [x] **3 funcionalitats JavaScript**

### Estructura HTML

- [x] `<head>` amb dades **META**
- [x] `<header>` amb logo i menú de navegació
- [x] `<main>` amb `<section>`, `<article>` i `<aside>`
- [x] `<footer>` amb copyright o xarxes socials
- [x] Capçalera i peu de pàgina reutilitzats a les altres pàgines
- [x] Etiquetes semàntiques a totes les pàgines

### CSS

- [x] Fitxer extern `style.css`
- [x] Estils per a títols, paràgrafs, botons i formularis
- [x] Colors, tipografies, marges, paddings i posicionament
- [x] Enllaços tipus botó amb efecte `:hover`
- [x] Disseny **responsiu** (ordinador i mòbil)

### Lliurament (Classroom)

- [x] URL pública del web publicat
- [x] Carpeta `taXX-gXX-cognomNom-cognomNom-grupDeClasse.zip`
- [x] Enllaç al repositori Git
- [x] `README` coherent amb el projecte *(aquest fitxer)*
- [x] Esbós / dibuix inicial de la pàgina
- [x] Arbre d'etiquetes HTML treballat prèviament
- [ ] Presentació tècnica (màx. **4 minuts** per equip)

## Resultats d'aprenentatge treballats

| RA | Descripció | Com es treballa en aquest projecte |
| --- | --- | --- |
| **RA1** | Reconèixer característiques dels llenguatges de marques | Anàlisi i interpretació del codi HTML/CSS propi |
| **RA2** | Transmissió i presentació d'informació al web | Estructura semàntica de documents i identificació d'elements |
| **RA3** | Accedir i manipular documents web amb llenguatges de guions de client | Manipulació del DOM amb JavaScript |
| **RA4** | Validació de documents | Validació amb W3C i patrons al formulari |

**Capacitats transversals (30 %):** autonomia, innovació, organització del treball, responsabilitat i treball en equip.

## Aportacions personals

Més enllà del contingut mínim, s'han afegit les millores següents:

- `<Mode fosc amb persistència>`
- `<Animacions suaus en aparèixer els elements>`
- `<Secció de habilitats amb barres de progrés>`
- `<Una altra millora pròpia>`

## Recursos i crèdits

- [MDN Web Docs](https://developer.mozilla.org/ca/) – referència HTML, CSS i JS
- [W3C Validator](https://validator.w3.org/) – validació del codi
- [GitHub Pages](https://pages.github.com/) – allotjament
- [Google Fonts](https://fonts.google.com/) – tipografies `<nom de la font>`
- Icones: `<Font Awesome / Heroicons / ...>`
- Imatges: `<font o autoria>`

---

<div align="center">

**Joel González** · ASIX · Institut Tecnològic de Barcelona · Curs 2026/27

`<correu>` · [GitHub](https://github.com/ITB2627-GonzalezJoel
) · [LinkedIn](https://linkedin.com/in/<usuari>)

</div>
