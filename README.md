# UV-K1 Map

Outils pour afficher sur OpenStreetMap les positions sonde reçues du UV-K1
(`0x08`, touche 6 des apps `.f4alt`). Le GPS du téléphone reste sur la carte
et n’est plus envoyé à la radio.

## App Android (recommandé sur téléphone)

Voir **[android/README.md](android/README.md)** — Kotlin natif, USB OTG CDC,
GPS, osmdroid. C’est le chemin terrain : Web Serial ne marche pas de façon
fiable sur Chrome Android.

## PWA (PC / desktop)

Les fichiers à la racine du répertoire web (`index.html`, `serial/`, …) restent une PWA pour
**Chrome/Edge desktop** + Web Serial.

```sh
cd web
python3 -m http.server 8080
```

## Protocole

| Direction | Trame |
|-----------|--------|
| Host → radio | `55 AA 00 00` keepalive (~200 ms) |
| Radio → host | `AA 55 08` + label[12] + lat + lon + alt + source + XOR |

La carte n’affiche que `source` 1 (sonde). Les apps overlay `.f4alt` envoient
cette trame après la touche 6. Le keepalive et DTR restent : `serial_write`
les exige, et le viewer reprend à la sortie de l’app.
