# Oil spill data

| Folder | Ce contine | Sursa |
|---|---|---|
| `mados_pete_vizibile/` | 10 decupaje Sentinel-2 (240x240 px, 10 m/pixel) in care pata de petrol se vede cel mai bine, cu masti | MADOS |
| `mados_nava_si_pata/` | 1 decupaj cu o nava si o pata de petrol etichetate | MADOS |
| `tanker_avariat_sabiti_2019/` | 2 imagini radar Sentinel-1 cu pata tankerului Sabiti (Marea Rosie, 2019), fara masti | Copernicus Browser |

In fiecare folder MADOS, `selection.csv` contine scorurile de vizibilitate (contrast, numar de pixeli de petrol).

Fisiere pentru fiecare decupaj MADOS:
- `rgb.png`: imaginea RGB
- `cl.tif`: masca de clase MADOS (6 = Oil Spill, 5 = Ship, 7 = Marine Water)
- `conf.tif`: increderea etichetelor (1 mare, 2 medie, 3 mica)
- `oil_mask.png`: masca binara a petei de petrol
- `rhorc_*.tif`: benzile de 10 m (albastru, verde, rosu, NIR)

Observatie: in imaginile optice MADOS pata apare de obicei mai deschisa decat apa (reflexia soarelui), iar in imaginile radar Sentinel-1 apare mai inchisa.

Toate sursele si licentele sunt in `../SURSE.md`.
