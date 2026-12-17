# Raamatupäevik

Veebilehe aadress: **https://heino1.github.io/raamatupaevik/**

Eestikeelne isiklik raamatupäevik, kus on raamatuülevaated, osade märkmed, NotebookLM-ist eksporditud taskuhäälingud ning slaidid ja infograafikud.

## GitHub Pages

See repositoorium sisaldab ainult ehitatud veebilehte. Pagesi allikas on `main` haru `/docs` kaust. Fail `docs/.nojekyll` jätab Jekylli töötluse vahele.

## Sisu uuendamine

Raamatuandmeid ja meediat muudetakse Manus-e lähtekoodiprojektis. Seejärel käivitatakse:

```bash
pnpm build:pages
node scripts/export-pages.mjs
```

Uue `pages-export/` kausta sisu kopeeritakse selle repositooriumi `docs/` kausta ja saadetakse `main` harusse. Ehitus kasutab baasteed `/raamatupaevik/`.

Praegu on riiulil üks päris raamat, Matt Kesby „Untangling AI”, koos esimese osa taskuhäälingu ja infograafikuga. Ülejäänud viis raamatut on selgelt märgitud näidistena.

Avaldatud tekstid ja meedia on avalikult kättesaadavad. Ära lisa privaatseid märkmeid, salasõnu ega materjali, mille jagamiseks puudub õigus.
