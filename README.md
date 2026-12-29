# Circuite electronice fundamentale: materiale interactive

Aplicații interactive care însoțesc cursul universitar „Circuite electronice fundamentale” de Gabriel Bonteanu (Editura Performantica, Iași, 2026). În carte, ele sunt semnalate prin casetele „Material interactiv”, cu coduri QR.

Site: <https://gabrielbonteanu.github.io/cef/>

| Prelegerea | Material | Adresă |
|---|---|---|
| 1 | Metoda rapidă de analiză la semnal mic | <https://gabrielbonteanu.github.io/cef/p01-metoda-rapida/> |
| 2 | Comutația diodei semiconductoare | <https://gabrielbonteanu.github.io/cef/p02-comutatia-diodei/> |
| 3 | Comutația tranzistorului bipolar | <https://gabrielbonteanu.github.io/cef/p03-comutatia-tbj/> |
| 4 | Comutația TEC-MOS | <https://gabrielbonteanu.github.io/cef/p04-comutatia-tec-mos/> |
| 4 | Inversorul CMOS | <https://gabrielbonteanu.github.io/cef/p04-inversorul-cmos/> |
| 5 | Comutator ON/OFF cu un singur buton | <https://gabrielbonteanu.github.io/cef/p05-comutator-un-buton/> |
| 5 | Circuitul basculant astabil cu TBJ | <https://gabrielbonteanu.github.io/cef/p05-circuit-basculant-astabil/> |
| 6–7 | Etajul cu sursă comună pe toată gama de frecvențe | <https://gabrielbonteanu.github.io/cef/p06-domenii-de-frecventa/> |
| 6 | Etajul cu sursă comună la joasă frecvență | <https://gabrielbonteanu.github.io/cef/p06-joasa-frecventa/> |
| 6 | Metoda constantelor de timp la joasă frecvență (modul „Frecvență” al aplicației cu metoda rapidă) | <https://gabrielbonteanu.github.io/cef/p01-metoda-rapida/#ec/fr> |
| 7 | Efectul Miller și banda etajului cu sursă comună | <https://gabrielbonteanu.github.io/cef/p07-efectul-miller/> |
| 7 | Metoda constantelor de timp la înaltă frecvență (același mod, pornit cu amplificatorul cascodă) | <https://gabrielbonteanu.github.io/cef/p01-metoda-rapida/#casc/fr> |
| 8 | Proprietățile reacției negative | <https://gabrielbonteanu.github.io/cef/p08-reactia-negativa/> |
| 9 | Analiza unui amplificator cu reacție paralel–paralel | <https://gabrielbonteanu.github.io/cef/p09-reactia-paralel-paralel/> |
| 10 | Analiza unui amplificator cu reacție serie–serie | <https://gabrielbonteanu.github.io/cef/p10-reactia-serie-serie/> |
| 10 | Analiza unui amplificator cu reacție paralel–serie | <https://gabrielbonteanu.github.io/cef/p10-reactia-paralel-serie/> |
| 11 | Etajul diferențial cu două tranzistoare | <https://gabrielbonteanu.github.io/cef/p11-etajul-diferential/> |
| 12 | Stabilizatorul parametric cu diodă Zener | <https://gabrielbonteanu.github.io/cef/p12-stabilizatorul-zener/> |
| 12 | Stabilizatorul de tensiune cu element de reglaj serie | <https://gabrielbonteanu.github.io/cef/p12-stabilizatorul-cu-ers/> |
| 13 | Oscilatorul cu punte Wien | <https://gabrielbonteanu.github.io/cef/p13-oscilatorul-wien/> |
| 13 | Oscilatoare LC în trei puncte | <https://gabrielbonteanu.github.io/cef/p13-oscilatoare-lc/> |
| 14 | Etajul de putere în contratimp | <https://gabrielbonteanu.github.io/cef/p14-etajul-in-contratimp/> |
| 8, 14 | Amplificator audio în clasa B, cu reacție negativă | <https://gabrielbonteanu.github.io/cef/p14-audio-cu-reactie/> |

## Organizare

- Fiecare aplicație este o singură pagină HTML, `index.html`, în folderul ei. Nu are alte fișiere și nu trimite date nicăieri; fontul IBM Plex Sans se încarcă de la Google Fonts.
- `index.html` din rădăcină este pagina principală, cu lista aplicațiilor.
- `404.html` este pagina afișată pentru o adresă greșită.
- `.nojekyll` cere ca GitHub Pages să publice fișierele așa cum sunt.

## Adresele sunt tipărite în carte

Adresele din tabel apar în carte, ca text și sub formă de coduri QR. De aceea, numele contului, numele depozitului (`cef`) și numele folderelor nu trebuie schimbate: după o redenumire, GitHub Pages nu redirecționează vechile adrese.

O aplicație nouă se adaugă într-un folder nou, cu numele `pNN-nume-scurt` (NN este numărul prelegerii), care conține un fișier `index.html`, apoi se trece în lista din pagina principală și în tabelul de mai sus. Conținutul unei aplicații existente poate fi actualizat oricând, cât timp folderul își păstrează numele.
