# Turvemaat.fi – GitHub Pages

Staattinen HTML/CSS/JavaScript-versio. Ei palvelinta tai WordPressiä.

## Julkaisu
1. Pura toimitettu ZIP ja siirrä sen sisältö repositorion juureen.
2. Settings → Pages → Deploy from a branch → main / (root).
3. Testaa sivut, suodattimet, ZIP-lataus ja ulkoiset kartat GitHub Pages -osoitteessa.
4. Kun toimivuus on varmistettu, aseta Custom domain (www.turvemaat.fi), päivitä DNS GitHubin ohjeen mukaan ja ota HTTPS käyttöön. CNAME-tiedosto syntyy asetuksista.
5. Pidä vanha Azure-palvelu toiminnassa testauksen ajan.

Aineistokatalogin CSV ja QGIS ZIP ovat alkuperäiset toimitetut tiedostot. Jos CSV muuttuu, päivitä myös assets/catalog-data.js (JSON-taulukko muuttujassa datasets). Kartat käyttävät alkuperäisiä ulkoisia karttaosoitteita; upotuksen toimivuus riippuu palveluntarjoajasta.
