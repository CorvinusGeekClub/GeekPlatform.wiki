# GeekPlatform adatbázis-szerkesztés beállítás

## Indulási helyzet
- Az adatbázis kezeléséhez a [már meglévő **Visual Studio** + **GitHub** setupra](https://corvinusgeekclub.slack.com/files/zsombor/F3XR3MUKU/Visual_Studio_es_projekt_beallitas) fogunk építeni
- plusz még szükséges a *Microsoft SQL Server Data Tools* kiegészítő, amit [itt telepítettünk](http://imgur.com/a/5vJSz)
- **A most következő lépésekről a screenshotokat [itt találsz](http://imgur.com/a/ugSWi)**

## A projekt betöltése
1. Nyisd meg Visual Studio-ban, a **GeekPlatform** git projektet
2. Az ablak jobb also sarkaban válts **branch**-et a legszélső nyíl lenyitásával, majd **Manage branches**, es valaszd ki duplaklikkel: **`db-1`** az egy panellel feljebb megjeleno listan
3. Ezt követően letöltődik a git branch és VS pár rövidesen `Restoring packages`-t csinál, utána megint használható

## SQL!
- a git-es Team Explorer nezetbol valts a **Solution Explorer**-re, es itt táblákat az **`src/GeekDatabase`** -> **Add** -> **Table** módon tudsz hozzáadni
- a meglévő táblákat gyanitt a `GeekDatabase` alatt látod, `.sql` kiterjesztéssel, szerkeszteni úgy lehet mint egy file-t, rákattintasz majd ha kész akkor mented
- az SQL változtatásokat amiket a `.sql`-ekben végeztél úgy tudod lefuttatni az adatbázis szerveren, hogy a GeekDatabase alprojektet build-eled, jobb klikkel rajta Solution Explorerben

## Vissza git-hez!
- Miután elégedett vagy a módosításokkal amiket végeztél, és build futtatáskor a program is boldognak tűnik velük, itt az idő megosztani ezeket a királyságokat!
- Ezt úgy fogjuk végezni, hogy létrehozunk egy git `commit`-ot, és azt felküldjük (más néven `push`-oljuk) GitHub-ra.

1. Lépj át a **Team Explorer** *Home* oldalara a hazikoval
2. Kattints a **Sync**-re, majd azon belül: **Pull** (ezt a pull lépést egyébként érdemes minden munkamenet elott elvegezni, hogy a **legfrissebb verzion** dolgozz)
3. Menjunk vissza a Team Explorer Home-ba
4. **Changes** -> Adj meg egy uzenetet a modositasokhoz, es rogzitsd a **Commit All** gombbal
5. Megint **Home**, es most **Push**, amivel pedig most a helyi valtoztatasokat kuldjuk a kozos git repo-ba
6. **Last step:** dőlj hátra és csodáld meg milyen szép munkát végeztél! ;) 