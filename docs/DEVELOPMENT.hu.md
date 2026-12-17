🇬🇧 [en](DEVELOPMENT.md)&nbsp;&nbsp;|&nbsp;&nbsp;🇭🇺 [hu](DEVELOPMENT.hu.md)

# 🚀 Fejlesztési útmutató

Ez a dokumentum bemutatja a Node-alapú fejlesztői eszközöket, a
commit-szabályokat, a Git hookok működését, az automatikus formázást és a
**semantic-release** és **GitHub Actions** segítségével tervezett
automatizált kiadási folyamatot. Az elágazási modellt az
[Egyszerűsített Git-flow](../BRANCHING_MODEL.hu.md) határozza meg. A hibajegyek,
hozzájárulások és kiadások kezelését a
[Projekt életciklusok és gyakorlatok útmutatója](../PRACTICES.hu.md) ismerteti.

> **Beállítási állapot:** a kiadási konfiguráció véglegesítése folyamatban
> van. A jelenlegi sablonhoz még szükséges a commitolt lockfájl, a
> támogatott Node.js-verzió, a semantic-release konfigurációbetöltésének
> javítása, a commitlint és a kiadási bővítmények egységes commitértelmezése,
> valamint a kiadási token és az ág jogosultságainak ellenőrzése. Az alábbi
> kiadási parancsokat ezek beállítása és tesztelése után használd.

---

## 📦 1. Telepítés (klónozás után)

Használd a `.nvmrc` fájlban megadott Node.js-verziót és a `package.json`
fájlban meghatározott támogatott verziótartományt. A repó klónozása után
telepítsd a fejlesztői eszközöket:

```bash
npm ci
```

Ez telepíti a `package-lock.json` fájlban rögzített verziókat, és a
`prepare` script segítségével beállítja a helyi Git hookokat. A lockfájl
első létrehozásakor vagy a függőségek szándékos frissítésekor futtasd az
`npm install` parancsot, és commitold a frissített csomagleíró fájlt és
a lockfájlt.

Az eszközök helyi fejlesztői függőségek. A Husky, a commitlint, a Prettier
és a semantic-release globális telepítése szükségtelen.

A sablonból új projekt indításakor igazítsd a tároló metaadatait az új
projekthez, és hozd létre a `develop` ágat a `main` ágból, ha még nem létezik.

---

## ✏️ 2. Commit üzenetek szabályai (Conventional Commits)

A projekt a [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
szabványt használja. A fejlesztési commitok üzenetének formátumát a
commitlint ellenőrzi. A kiadási bővítményeknek ugyanezeket a
commitértelmezési szabályokat kell használniuk.

A commitüzenet felépítése:

```text
<típus>[(<hatókör>)][!]: <leírás>

[opcionális törzs]

[opcionális láblécek]
```

- Használj kisbetűs típuselőtagot. Az opcionális hatókör az érintett
  komponenst jelöli, például `fix(parser):`.
- A leírást kisbetűvel kezdd, használj felszólító módot, és ne tegyél
  pontot a végére. Törekedj tömör, lehetőleg körülbelül 50 karakteres
  tárgysorra. A commitlint alapértelmezett korlátja 100 karakter.
- Az opcionális törzset és lábléceket üres sorral válaszd el. A törzsben a
  változtatás okát fejtsd ki, sorait lehetőleg körülbelül 72 karakterenként
  tördeld.
- Szükség esetén adj meg hibajegy-hivatkozást, például `Refs: #123`.
- A merge commitoknál kövesd az elágazási modellt. A kiadási elemzés a merge
  commitokkal megőrzött fejlesztési commitokat használja.

| Típus | Jelentés | Verziólépés |
| --- | --- | --- |
| `feat:` | Új funkció | Minor |
| `fix:` | Hibajavítás | Patch |
| `perf:` | Teljesítményjavítás | Patch |
| `revert:` | Egy korábbi commit visszavonása | Patch, ha kiadott változtatást vonunk vissza, és az elemző felismeri a visszavonást |
| `build:` | Buildrendszer vagy függőség módosítása | Alapértelmezés szerint nincs |
| `chore:` | Karbantartás | Alapértelmezés szerint nincs |
| `ci:` | CI-konfiguráció vagy scriptek módosítása | Alapértelmezés szerint nincs |
| `docs:` | Dokumentáció frissítése | Alapértelmezés szerint nincs |
| `refactor:` | Átszervezés viselkedésváltozás nélkül | Alapértelmezés szerint nincs |
| `style:` | Formázás vagy stílus módosítása működésbeli változás nélkül | Alapértelmezés szerint nincs |
| `test:` | Tesztek módosítása | Alapértelmezés szerint nincs |

A visszafelé nem kompatibilis változtatást a típus vagy a hatókör utáni
`!` jellel, a változást leíró `BREAKING CHANGE:` lábléccel, vagy mindkettővel
jelöljük. Ez a commit típusától függetlenül major verzióemelést indokol.
Részletesebb magyarázat esetén használd a láblécet.

Commit visszavonásakor a `revert:` után add meg az eredeti commit tárgysorát,
a törzsben pedig a `This reverts commit <hash>.` sort az eredeti commit teljes
SHA-azonosítójával. Így a kiadási elemző felismerheti a visszavonást. Egy még
kiadatlan változtatás és annak visszavonása a kiadási elemzés során kiolthatja
egymást. Mindkét eset értelmezését a kiválasztott elemzőkonfigurációval
ellenőrizni kell.

Példák:

```text
feat: add user authentication
fix(parser): correct null reference crash
chore: update development dependencies
```

```text
feat(api)!: replace the authentication API

BREAKING CHANGE: The legacy authentication endpoint has been removed.
```

A felhasználókat érintő hibát vagy biztonsági problémát javító
függőségfrissítést a tényleges hatása szerint jelöljük, például
`fix(deps):`. A fejlesztői függőségek rutinszerű frissítéséhez használható
a `chore(deps):` típus.

A táblázatban feltüntetett verziólépések a kiválasztott kiadási szabályok
szerint, az első kiadást követően értendők. A kiadási elemző a commitok
közül a legnagyobb alkalmazható verziólépést választja.

---

## 🔧 3. Automatikus Git hookok

A hookok telepítése után a Husky a helyi commitolás megfelelő szakaszaiban
futtatja a beállított ellenőrzéseket.

### ✔ Prettier (lint-staged segítségével)

A `pre-commit` hook a commitra előkészített, konfigurált fájltípusokat
formázza. A lint-staged a sikeres formázás módosításait automatikusan
bevonja a commitba. Ha az ellenőrzés sikertelen, javítsd a jelzett hibát,
majd próbáld újra a commitot.

### ✔ Commitlint (Husky segítségével)

A `commit-msg` hook ellenőrzi a commit üzenetét. Futása során a szabálynak
nem megfelelő fejlesztési commitüzenetet visszautasítja. A GitHub Actions
a kiadási beolvasztás előtt szintén ellenőrizheti a commitüzeneteket és a
formázást.

---

## 🤖 4. Automatizált kiadások (semantic-release)

A kiadási folyamat a jóváhagyott változtatások `main` ágba olvasztása és
GitHubra történő feltöltése után indul el. A verziószámot a Git tagek és
a commitüzenetek határozzák meg.

1. A semantic-release elemzi az előző kiadási tag óta bekerült commitokat.
2. Kiválasztja a legnagyobb szükséges verzióemelést (patch, minor vagy major).
   Ha egyetlen commit sem indokol kiadást, nem publikál új verziót.
3. A beállított kiadási bővítmények frissítik a `CHANGELOG.md` fájlt és,
   ha használjuk, a `CITATION.cff` fájlt is, majd a kiadási commit részévé
   teszik őket.
4. A semantic-release létrehozza a Git taget, például a `v1.4.0`-t.
5. A GitHub-bővítmény közzéteszi a hozzá tartozó GitHub Release-t.

Korábbi kiadási tag nélküli tárolóban az első kiadást indokoló változtatás
alapértelmezés szerint a `v1.0.0` verziót eredményezi. A privát Node-eszközcsomag
`version` mezője nem határozza meg a projekt verziószámát.

Az ezt a folyamatot alkalmazó projektekben a változtatások leírását a
Conventional Commits üzenetekben rögzítjük. A változásnapló, a tag és a
kiadási jegyzetek automatikusan készülnek. A sikeres kiadás után a generált
kiadási fájlokat tartalmazó commitot a `develop` ágba is visszajuttatjuk.

### Példa helyi feature-beolvasztásra és kiadási PR-re

A sablonból létrehozott repó klónozása után indítsd a `develop` ágat a `main`
első commitjából, ha még nem létezik. A kezdeti projektbeállításokhoz hozz
létre egy feature ágat.

```bash
git switch -c develop main
git push -u origin develop
git switch -c feature/project-setup
```

Igazítsd a sablon metaadatait a projekthez. Minden logikai egységet külön
commitban rögzíts. A README és a hivatkozási
metaadatok frissítése után például így járhatsz el:

```bash
git add -- README.md CITATION.cff
git commit -m "docs: personalize project metadata"
git switch develop
git merge --no-ff feature/project-setup
git push origin develop
```

Az első működő funkciót ugyanígy olvaszd be helyben. Erre példa a
`feat: add the first command` commit. Az alapértelmezett kiadási szabályok
mellett a `docs:` és `chore:` jellegű kezdeti commitok addig maradnak a
`develop` ágon, amíg lesz kiadást indokló változtatás is.

Amikor a `develop` kiadásra kész, nyiss pull requestet a GitHubon a
`develop` forráságból a `main` célágba. Írd le, mit ad hozzá a kiadás és
miért áll készen. A `Checks` job sikeres futása után válaszd a
**Create a merge commit** lehetőséget, hogy megmaradjon a `--no-ff` előzmény.

A `main` frissítésekor a `Checks` ismét lefut. Sikeres ellenőrzés után
indul a kiadási job. Ha a semantic-release talál kiadást indokló
változtatást, és még nincs korábbi kiadási tag, alapértelmezés szerint a
`v1.0.0` verziót publikálja. A sikeres kiadás után kérd le a friss
`origin/main` ágat, és `--no-ff` módban olvaszd vissza a `develop` ágba.

### Példa hozzájárulásra saját forkból

Ha egy sablonból létrehozott projekthez járulsz hozzá, a projekt repóját
forkold a GitHubon. A példában a `maintainer/example-project` az eredeti
projekt, az `alice/example-project` pedig a hozzájáruló forkja.

A fork helyi klónjában a két távoli tároló eltérő szerepet kap.

- Az `origin` a saját forkodra mutat. Ide töltsd fel a feature ágat.
- Az `upstream` az eredeti projektre mutat. Innen kérd le a `develop` ágat.

```bash
git clone https://github.com/alice/example-project.git
cd example-project
git remote add upstream https://github.com/maintainer/example-project.git
git fetch upstream
git switch --no-track -c feature/usage-example upstream/develop
```

Miután hozzáadtál egy használati példát a `README.md` fájlhoz, commitold
helyben a változtatást, majd töltsd fel a feature ágat a saját forkodba.

```bash
git add -- README.md
git commit -m "docs: add a usage example"
git push -u origin feature/usage-example
```

Nyiss pull requestet a GitHubon. Célrepónak és célágnak (**base repository**
és **base branch**) a `maintainer/example-project:develop` ágat válaszd.
Forrásnak (**head fork** és **compare branch**) az
`alice/example-project:feature/usage-example` ágat add meg.

Az átnézés és a sikeres ellenőrzések után a karbantartó a
**Create a merge commit** lehetőséggel olvasztja a PR-t a `develop` ágba.
A későbbi `develop → main` PR a fent leírt kiadási folyamatot követi.

---

## ☁️ 5. GitHub Actions kiadási workflow

A [release.yml](../.github/workflows/release.yml) workflow a `Checks` jobot
a `develop` vagy `main` ágat célzó pull requesteknél és a `main` ágra történő
push esetén futtatja. A kiadási job `main` push után, sikeres ellenőrzéseket
követően indul. Ehhez teljes Git-előzmény, az esetleges korábbi kiadási tagek
és működő
semantic-release-konfiguráció szükséges.

### 🔐 A GITHUB_TOKEN használata

A workflow a GitHub Actions által biztosított beépített tokent használhatja:

```yaml
env:
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

A GitHub minden workflow-futáshoz biztosít egy tokent. A kiadási feladatnak
`contents: write` jogosultságra van szüksége a tagek és kiadások létrehozásához,
valamint a kiadási commit feltöltéséhez. Ha az issue- és a
pull request-megjegyzések engedélyezettek, a megfelelő írási jogok is
szükségesek.

Az ágvédelemnek és a tároló szabályainak lehetővé kell tenniük a kiadási bot
által generált kiadási commit feltöltését a `main` ágra. Ellenőrizd ezt
az új projekt beállításakor. Ha a beolvasztás után a kiadás sikertelen, az
újrapróbálkozás előtt vizsgáld meg a workflow naplóját, és ellenőrizd,
létrejött-e már a kiadási commit, a tag és a GitHub Release.

---

## 🧪 6. Opcionális: a kiadás szimulálása helyben

Ellenőrzött konfigurációval, a kiadásra kijelölt `main` ágon és a szükséges
tároló-hozzáféréssel megnézheted a várható kiadást:

```bash
npm run release -- --dry-run
```

A dry run megmutatja a várható verziót és a kiadási jegyzeteket, kiadás
publikálása nélkül. Eközben ellenőrizheti a Git push jogosultságát és a
beállított bővítmények előfeltételeit.

---

## 📄 7. Projektfájlok karbantartása

Az alábbi táblázat meghatározza a kiegészítő projektfájlok karbantartási módját.
A fájlok szerepét és az elsődleges feladatnyilvántartó kiválasztását a
[Projekt életciklusok és gyakorlatok útmutatója](../PRACTICES.hu.md) ismerteti.

| Fájl | Karbantartás módja |
| --- | --- |
| [`AUTHORS.md`](../AUTHORS.md) | Kézi |
| [`CONTRIBUTORS.md`](../CONTRIBUTORS.md) | [All Contributors](https://allcontributors.org/en/) |
| [`ACKNOWLEDGEMENTS.md`](../ACKNOWLEDGEMENTS.md) | Kézi |
| [`TODO.md`](../TODO.md) | Kézi |
| [`CITATION.cff`](../CITATION.cff) | semantic-release (verziószám és kiadási dátum); egyéb metaadatok kézzel |

Az All Contributors eszközt a `CONTRIBUTORS.md` frissítésére, valamint a
kódhoz kapcsolódó és egyéb hozzájárulások nyilvántartására állítjuk be.

Ha használjuk a `CITATION.cff` fájlt, a semantic-release frissíti a `version`
és a `date-released` mezőit, ellenőrzi a fájl szabványosságát, majd a
`CHANGELOG.md` fájllal együtt a kiadási commit részévé teszi. A többi
hivatkozási metaadatot kézzel kell karbantartani.

Az All Contributors integrációja és a hivatkozási fájl frissítése tervezett;
használatuk előtt be kell állítani és tesztelni őket.

---

## ✔ Összefoglalás

- Használd a beállított Node.js-verziót, és meglévő lockfájl esetén
  telepítsd a függőségeket az `npm ci` paranccsal.
- Kövesd a Conventional Commits szabványt és az egyszerűsített Git-flow-t.
- Használd a helyi Husky hookokat és futtasd a projekt ellenőrzéseit.
- A jóváhagyott kiadási változtatásokat `--no-ff` módban olvaszd a `main` ágba.
- A verziót, a változásnaplót, a taget és a GitHub Release-t a semantic-release
  készíti el.
- A sikeres kiadást olvaszd vissza a `develop` ágba.

Ha hozzájárulsz ehhez a repóhoz, vagy erre a sablonra építesz,
kérjük, olvasd el ezt a dokumentumot a commitolás és a kiadás előtt.
