# Backend dokumentáció

## Fejlesztői környezet ismertetése
IDE: Visual Studio Code

Használt technológiák:
* Node.js
* Typescript
* Express (szerver)
* SQLite (adatbázis)
* Mikro-ORM (Typescript ORM)

Futtatható szkriptek:
* Projekt függőségeinek telepítése: `yarn` vagy `npm install`
* Futtatás: `yarn start` vagy `npm run start`
* Tesztek futtatása: `yarn test` vagy `npm run test`
* Adatbázis létrehozása: `yarn db` vagy `npm run db`
## Táblák kapcsolati UML diagramja
![UML](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/MatyiFKBT/travel/6b5ebab98fc3b7657485063caf7c555f795dbe0c/server/docs/uml.puml)
## Végpont bemutatása
> /entries/:id/comment [POST]

![UML](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/MatyiFKBT/travel/6b5ebab98fc3b7657485063caf7c555f795dbe0c/server/docs/vegpont.puml)
