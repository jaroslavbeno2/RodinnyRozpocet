# Doménový model

Doménový model opisuje, **čo v realite existuje** a aké pravidlá platia. Nie je to databázová schéma ani DTO v API:
- vypočítané hodnoty (zostatok sporenia, čerpanie limitu, stav rozpočtu, nezaradené prostriedky) sú súčasťou modelu, ale **neukladajú sa**,
- API môže tie isté údaje posielať v inom tvare (napr. zostatok sporenia priamo v odpovedi).

Názvy entít sú podľa [slovníka](01-slovnik.md).

## Diagram entít

## Entity a pravidlá
- V tejto sekcii si chceme určiť pravidlá a aké údaje majú jednotlivé objekty obsahovať.
- k jednotlivým údajom pridávame typ hodnoty a ak treba aj default hodnoty, napríklad "EUR" pre currency typu string
- PK je skratka pre primárny kľúč
- FK je skratka pre cudzí klúč, ktorý slúži na prepájanie medzi objektami napríklad uuid userId FK v HOUSEHOLD_MEMBER odkazuje na uuid id PK v USER

### Domácnosť (`Household`)
- Vždy má aspoň jedného člena s rolou hlava rodiny.
- Má jednu menu, v ktorej sú všetky sumy.
```
    HOUSEHOLD {
        uuid id
        string name
        string currency "EUR"
    }
```
### Používateľ a člen domácnosti (`User`, `HouseholdMember`)
- Používateľ je účet osoby, člen je jeho zaradenie do domácnosti s rolou.
- používateľ patrí najviac do jednej domácnosti
- Ten istý používateľ nemôže byť v jednej domácnosti dvakrát [SC011](/docs/scenare/SC011-pridanie-člena-domácnosti.md).
```
    USER {
        uuid id PK
        string email
        string name
    }
    
    HOUSEHOLD_MEMBER {
        uuid id PK
        uuid householdId FK
        uuid userId FK
        enum role "HEAD | MEMBER"
        string nickname "voliteľné"
    }
```


//todo dorobiť
