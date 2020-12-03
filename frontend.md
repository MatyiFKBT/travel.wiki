# Frontend dokumentáció

## Esetdiagramm

## Fejlesztői környezet
- vscode
- node v12.16.1

## Technológiák
- angular 11
- angular material

## Könyvtárstruktóra
- api (backend kommunikáció)
  - dto
  - interceptor
  - service
- components (közös komponensek)
- pages (megjelenő oldalak)

## Szolgáltatások
### Saját utazások
Bejelentkezés után azonnal a saját utazásaink jelennek meg.
A `New` gombra kattintva megjelenik egy modal, melyben felvehetjük az új utazás alap adatait, ezután a `Save` gombra kattintva elmenthetjük azt.
Ekkor automatikusan frissül a lista, melyben kiválasztva az utazást, láthatjuk az általunk megadott alapadatokat valamint kiegészíthetjük `tag`-ekkel.
A részletek felületen lehetőségünk van megjegyzéseket hozzáadni az utazáshoz.
Itt lehetőség van a saját kommentünk módosítására vagy törlésére.

### Tag-ek
A létrehozott tag-eket lehet adminisztrálni, azaz újakat létrehozni, listázni szerkeszteni vagy törölni.

## Kommunikáció
A kommunikáció REST protokolon keresztül megy, JWT token authentikációval.