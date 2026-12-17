# TODO

Offene Aufgaben für den Betrieb. Erledigtes bitte löschen.

## Images neu bauen (Stand 2026-12-17)

Einige Updates wurden nur in die **laufenden Container** kopiert. Ein Neustart
behält sie, ein **Neuerstellen** des Containers (`docker compose up` nach
Änderungen, `setup.sh`, `start-*.sh`) setzt sie auf den Stand im Image zurück.

- [ ] **BungeeCord (meckminecraft.de):** Build 2119 (Commit `99e8f16`,
      „Minecraft 26.4.1 support“) läuft per `docker cp` im Container `bungee`.
      Ohne ihn können 26.4.1-Clients die Lobby nicht betreten (Verbindung bricht
      nach „InitialHandler has connected“ ohne Meldung ab). Das Image enthält
      noch Build 2118. Neu bauen ohne Cache, damit `lastSuccessfulBuild` neu
      geladen wird:
      `docker compose build --no-cache bungee`
      Danach im Log prüfen: `Enabled BungeeCord version ...:2119` (oder neuer).
      Hinweis: hub.spigotmc.org antwortet von 2.56.99.112 (nc3) mit 403,
      von meckminecraft.de aus klappt der Download.
- [ ] **Spigot-Images (nc3 und meckminecraft.de):** ViaVersion/ViaBackwards
      5.13.2 sind im Katalog (`spigot/plugin-catalog.json`) eingetragen, wurden
      in den laufenden Containern aber nur per Katalog-Patch +
      `/mc-plugins.sh install` installiert. Die Images enthalten noch 5.13.0 →
      Spigot-Images neu bauen, damit `fetch-catalog.sh` 5.13.2 holt.

## Allgemein

- [ ] Bei jeder neuen Minecraft-Version (auch Patch-Versionen wie 26.4.1)
      **beides** aktualisieren: ViaVersion/ViaBackwards auf den Servern **und**
      BungeeCord. Patch-Versionen können eine neue Protokollnummer haben.
