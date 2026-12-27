# VUT FEKT záznamy z kovidu (BPC-ALD & BPC-LOS)
Web pro lepší sledování záznamů přednášek a cvičení z předmětů BPC-ALD a BPC-LOS (VUT FEKT), které byly nahrány za kovidu.

🌐 **Web:** https://jakuslam.github.io/VUT_FEKT_ALD_zaznamy_kovid/

## Podrobněji
Tento projekt je jednoduchá statická html stránka, která má sloužit pro lepší přístup k přednáškám a cvičením Ing. Petra Petyovského, Ph.D., které byly nahrány za kovidu. Není to oficiální zdroj, pouze studentský projekt.

### Předměty
- **BPC-ALD** (Algoritmy a datové struktury): přednášky a cvičení 2021, přednášky 2022
- **BPC-LOS** (Logické obvody a systémy): přednášky a cvičení 2020 a 2021

### Funkce
- filtrování podle semestru a typu (přednášky / cvičení)
- vlastní přehrávač videa s náhledem při posunu, změnou rychlosti a celou obrazovkou
- klávesové zkratky: `mezerník` přehrát/pauza, `←`/`A` a `→`/`D` posun o 5 s, `F` celá obrazovka, `Esc` zavřít
- světlý a tmavý režim

## Struktura
| Soubor | Popis |
|---|---|
| `index.html` | rozcestník mezi předměty |
| `BPC-ALD.html` | záznamy BPC-ALD |
| `BPC-LOS.html` | záznamy BPC-LOS |

Seznam videí se při otevření stránky načítá přímo ze serveru VUT:
- https://www.uamt.fekt.vut.cz/~petyovsky/podcast/bpc-ald/videocast.xml
- https://www.uamt.fekt.vut.cz/~petyovsky/podcast/bpc-los/videocast.xml

Server VUT musí pro tyto soubory posílat hlavičku `Access-Control-Allow-Origin: https://jakuslam.github.io`, jinak prohlížeč načtení zablokuje (CORS). Z jiné adresy, třeba při lokálním spuštění, se seznam nenačte.

PS: Pokud máte nějaký nápad na zlepšení, neváhejte se mi ozvat.
