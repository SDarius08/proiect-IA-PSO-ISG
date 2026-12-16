# Storm data

Imagini in infrarosu (10.2-11.2 um) cu cicloni tropicali, din setul HURSAT-B1 v06 (NOAA NCEI), taiate descentrat la 201x201 px (~8 km/pixel). Cate un folder pentru fiecare uragan, cu 2 momente in care vantul a fost cel mai puternic:

| Folder | Uragan | Bazin |
|---|---|---|
| `katrina_2005/` | Katrina | Atlantic |
| `rita_2005/` | Rita | Atlantic |
| `wilma_2005/` | Wilma | Atlantic |
| `ivan_2004/` | Ivan | Atlantic |
| `haiyan_2013/` | Haiyan | Pacificul de Vest |
| `patricia_2015/` | Patricia | Pacificul de Est |

Centrul real al fiecarei furtuni (center_x, center_y, in pixeli) e in `selection.csv`, coloana `folder` arata calea imaginii.

Fisiere pentru fiecare imagine:
- `ir.png`: canalul infrarosu, norii reci = albi
- `ir_kelvin.npy`: temperaturile de stralucire in Kelvin
- `center.png`: imaginea cu centrul real marcat (doar pentru verificare)

Toate sursele si licentele sunt in `../SURSE.md`.
