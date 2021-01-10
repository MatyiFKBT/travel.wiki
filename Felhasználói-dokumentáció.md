# Útmutató alkalmazás fejlesztéséhez
## Szerveroldal

Az adatok tárolása és az adatmanipuláció szerveroldalon történik. Alább a lokális telepítés menete van részletezve.

Előkövetelmények:

    Node.js
    az adatbázis manipulálásához: DB Browser for SQLite
    Fejlesztői környezet (opcionális): VSCode

Telepítés, lépések

    Github repo letöltése
    A server-family-expense-tracker mappában futtassuk le az npm install parancsot, ami letölti és telepíti a mappához a node_modules csomagot
    Ha egy teljesen új adatbázist akarunk létrehozni: npm run create:db
    Alkalamazás szerveroldali részének futtatása fejlesztői módban: npm run dev
    Az alkalmazás végpontjainak teszteléséhez/használásához telepítsük: Advanced REST client vagy Firecamp vagy Postman
    Tesztek futtatása: npm run test

Kliensoldal

Az alkalmazás UI szintű kezeléséhez a kliensoldali program szükséges.

Előkövetelmények:

    Node.js
    Fejlesztői környezet (opcionális): VSCode

Telepítés, lépések

    A client-family-expense-tracker mappában futtassuk le az npm install parancsot, ami letölti és telepíti a mappához a node_modules csomagot
    A szerveroldali alkalmazás elérési útját (baseURL) az src/environments/environment.ts fájlban kell megadni.
    Alkalmazás futtatása: ng-serve --open. A --open segítségével az alkalmazás automatikusan meg fog nyílni az alapértelmezett böngészőben egy új oldalon
