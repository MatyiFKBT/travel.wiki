# Backend dokumentáció

## Fejlesztői környezet ismertetése

IDE: Visual Studio Code

Használt technológiák:

- Node.js
- Typescript
- Express (szerver)
- SQLite (adatbázis)
- Mikro-ORM (Typescript ORM)

Futtatható szkriptek:

- Projekt függőségeinek telepítése: `yarn` vagy `npm install`
- Futtatás: `yarn start` vagy `npm run start`
- Tesztek futtatása: `yarn test` vagy `npm run test`
- Adatbázis létrehozása: `yarn db` vagy `npm run db`

## Táblák kapcsolati UML diagramja

![UML](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/MatyiFKBT/travel/6b5ebab98fc3b7657485063caf7c555f795dbe0c/server/docs/uml.puml)

## Könyvtárstruktúra

- **src/index.ts**: az alkalmazás belépési pontja
- **src/app.ts**: Express.js szerver
- **test/**: teszteket tartalmazó könyvtár
- **src/routes**: az Express.js szerver útvonalait tartalmazza
- **src/entities**: Mikro-ORM entitásokat tartalmazó könyvtár
- **src/auth**: Express.js felhasználók kezelését elősegítő kódokat tartalmaz
- **package.json**: a futtaható szkripteket, illetve szükséges csomagokat tartalmazza
- **jest.config.js**: a tesztkörnyezet konfigurációs fájlja
- **mikro-orm.config.ts**: az ORM konfigurációs fájlja

## Végpontok leírása

### User (/users)

| típus | útvonal     | leírás                             |
| ----- | ----------- | ---------------------------------- |
| POST  | `/register` | új felhasználó regisztrációja      |
| POST  | `/login`    | meglévő felhasználó bejelentkezése |

### TravelEntry (/entries)

| típus | útvonal       | leírás                                                      | auth? |
| ----- | ------------- | ----------------------------------------------------------- | ----- |
| GET   | /             | bejelentkezett felhasználó összes bejegyzésének lekérdezése | igen  |
| GET   | /:id          | egy konkrét bejegyzés lekérdezése                           | igen  |
| POST  | /:id/commment | bejegyzéshez kommentelés                                    | igen  |
| PATCH | /:id/tag      | bejegyzés címkézése / címke eltávolítása                    | igen  |

### Tag (/tags)

| típus  | útvonal | leírás                                     | auth? |
| ------ | ------- | ------------------------------------------ | ----- |
| GET    | /       | összes elérhető címke lekérdezése          | nem   |
| POST   | /       | címke létrehozása                          | nem   |
| GET    | /:id    | egy konkrét címke részleteinek lekérdezése | nem   |
| PATCH  | /:id    | címke átnevezése                           | nem   |
| DELETE | /:id    | címke törlése                              | nem   |

### Comment (/comments)

| típus  | útvonal | leírás                                           | auth? |
| ------ | ------- | ------------------------------------------------ | ----- |
| GET    | /       | összes felhasználó által írt komment lekérdezése | igen  |
| GET    | /:id    | egy konkrét komment részleteinek lekérdezése     | igen  |
| PATCH  | /:id    | komment szerkesztése                             | igen  |
| DELETE | /:id    | komment törlése                                  | igen  |

## Végpont bemutatása

> /entries/:id/comment [POST]

![UML](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/MatyiFKBT/travel/6b5ebab98fc3b7657485063caf7c555f795dbe0c/server/docs/vegpont.puml)
