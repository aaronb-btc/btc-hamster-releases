# BTC-Hamster – Releases

Fertige Versionen des BTC-Hamsters zum Herunterladen – Programmieren lernen, Block für Block.

## Spielen

1. Unter [Releases](https://github.com/aaronb-btc/btc-hamster-releases/releases/latest) die Datei `btc-hamster-<version>.html` herunterladen.
2. Per Doppelklick im Browser öffnen – fertig. Keine Installation, kein Server nötig.

Fortschritt, Programme, eigene Level und die Garderobe werden im Browser gespeichert und bleiben bei einem Update erhalten.

Die Datei `index.html` in diesem Repo ist immer die neueste Version. Was sich geändert hat, steht im [CHANGELOG](CHANGELOG.md).

## Wie Releases entstehen

Dieses Repo enthält keinen Quellcode – der liegt in [aaronb-btc/btc-hampter](https://github.com/aaronb-btc/btc-hampter).

1. Im Quellcode-Repo wird ein Versions-Tag gepusht (z. B. `0.3.0`).
2. Der dortige Workflow testet und baut das Spiel und legt `index.html` und den CHANGELOG-Eintrag hier ab – mit demselben Tag.
3. Der Workflow [`release.yml`](.github/workflows/release.yml) in diesem Repo legt daraufhin das GitHub-Release an und hängt `btc-hamster-<version>.html` an.

`index.html` und `CHANGELOG.md` bitte nicht von Hand bearbeiten – sie werden bei jedem Release überschrieben bzw. ergänzt.
Ein Release lässt sich über **Actions → GitHub-Release anlegen → Run workflow** auch für einen vorhandenen Tag neu anlegen.
