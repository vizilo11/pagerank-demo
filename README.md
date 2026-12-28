# PageRank lépésről lépésre

Interaktív szemléltetés: minden csúcs 1 értékkel indul, és lépésenként egyenlően szétosztja azt a kimenő élein.

- **1. ütem:** az éleken megjelenik, mennyi fog átmenni.
- **2. ütem:** az érték átvándorol (az induló csúcsból levonjuk, az érkezőhöz hozzáadjuk).
- A kimenő él nélküli csúcs megtartja az értékét, ezért ott idővel minden összegyűlik.
- **Nyelővel** fül: bekapcsolható, hogy a nyelő teljes súlya lépésenként egy véletlen másik csúcsra ugorjon (a felhasználó máshol kezd böngészni).
- **Nyelő nélkül** fül: minden csúcsból vezet ki él; a „10 lépés egyszerre” gombbal jól látszik, hová konvergál a folyamat.
- A gráf szerkeszthető: csúcs és él felvétele, törlése, mozgatás, véletlen gráf.

Nincs függőség és build: elég megnyitni az `index.html`-t. Szóköz: következő ütem.
