# Slovník pojmov

Každý pojem má jednu definíciu a jeden anglický názov, ktorý sa používa v kóde, v JSON poliach aj v URL API.
V scenároch, v API aj v kóde používame **iba pojmy z tejto tabuľky** (napr. vždy „výdavok“, nikdy „náklad“).

| Pojem | Definícia | V kóde / API | Príklad |
|---|---|---|---|
| Domácnosť | Skupina ľudí so spoločným rozpočtom | `Household` | Rodina Novákových |
| Používateľ | Účet osoby v systéme (prihlásenie) | `User` | jana@example.com |
| Člen domácnosti | Používateľ zaradený do domácnosti s určitou rolou | `HouseholdMember` | Jana, rola Člen |
| Hlava rodiny | Rola člena, ktorý spravuje domácnosť, limity a plán | `role = HEAD` | otec, mama |
| Člen | Bežná rola člena domácnosti | `role = MEMBER` | dieťa |
| Transakcia | Jeden pohyb peňazí, buď výdavok, alebo príjem | `Transaction` | nákup 50 € |
| Výdavok | Transakcia typu výdavok, peniaze z rozpočtu odchádzajú | `type = EXPENSE` | potraviny |
| Príjem | Transakcia typu príjem, peniaze do rozpočtu prichádzajú | `type = INCOME` | výplata |
//todo .. dorobiť podľa scenárov

## Číselníky

**Výdavky (`EXPENSE`):** Bývanie, Potraviny, Oblečenie, Drogéria, Reštaurácie / Kaviarne, Doprava / Pohonné hmoty, Zdravie / Lekáreň, Zábava / Voľný čas, Sporenie, Iné

**Príjmy (`INCOME`):** Mzda, Prídavky / Dávky, Predaj, Dar, Sporenie, Iné

//todo .. dorobiť podľa scenárov