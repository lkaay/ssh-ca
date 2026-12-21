# SSH-CA Heimnetz

Öffentliche Dateien der SSH-Zertifizierungsstelle (CA) für das Heimnetz. Hier liegt **nichts Geheimes**.

| Datei | Zweck |
|---|---|
| `ca.pub` | Öffentliche CA-Schlüssel (Haupt- und Notfall-CA). Werden **einmalig von Hand** auf jeden Server gelegt (`/etc/ssh/ssh-ca.pub`), nicht automatisch geholt |
| `revoked_keys` | Sperrliste (KRL). Die Server holen sie täglich (`server/ssh-ca-krl-update`) |
| `ausgestellt.md` | Verzeichnis aller ausgestellten Zertifikate (Seriennummer, Gerät, Rolle, Ablauf) |
| `server/` | Dateien für die Server: sshd-Einstellung, Abruf-Skript, systemd-Timer |

## Fingerabdrücke der CA

`ca.pub` **vor dem Einrichten eines Servers immer prüfen** (`ssh-keygen -lf ca.pub`). Stimmen die Werte nicht mit dieser Tabelle **und** mit dem Eintrag «SSH-CA» im Passwort-Manager überein, nicht verwenden – dann wurde die Datei verändert.

| CA | Fingerabdruck |
|---|---|
| Haupt-CA «SSH-CA Heimnetz 2026» | `SHA256:6nwTUNJnWF6ZtlXy7HnVv2WRu1+Lp/N69fsrqcVT2f8` |
| Notfall-CA «SSH-CA Heimnetz Notfall 2026» | `SHA256:4aTMTBKJlXhjZ4Gt1wB7s/ayEYFYJLtcZHWgjrse0NI` |

## Rollen (Principals)

| Rolle | Wer | Darf auf |
|---|---|---|
| `lukas` | Geräte von Lukas (PC, Notebook, Handy) | alle Server |
| `claude` | ai1 (Claude) | debian-light, debian-prd, debian-ext, Unraid |

Pro Server legt `/etc/ssh/principals_<benutzer>` fest, welche Rollen sich als dieser Benutzer anmelden dürfen.

## Zertifikat ausstellen (auf PC oder Notebook von Lukas)

```
ssh-keygen -s ssh-ca -I <gerät> -n <rolle> -V +52w -z <nächste Seriennummer> <gerät>.pub
```
Danach Zeile in `ausgestellt.md` ergänzen.

## Gerät sperren

```
echo "serial: <nummer>" > sperren.txt
ssh-keygen -k -u -s ca.pub -f revoked_keys sperren.txt
```
`revoked_keys` hochladen. Die Server übernehmen die Sperre spätestens nach einem Tag
(sofort: auf dem Server `sudo /usr/local/sbin/ssh-ca-krl-update`).

## Sicherheit

- Die privaten CA-Schlüssel (`ssh-ca`, `ssh-ca-notfall`) liegen nur im Passwort-Manager bzw. offline – nie in diesem Repo, nie auf einem Server, nie im Obsidian-Vault.
- Schreibrecht auf dieses Repo hat nur Lukas. Wer hier schreiben kann, kann Geräte sperren oder Sperren aufheben, aber keine neuen Zugänge schaffen (dafür braucht es den privaten CA-Schlüssel, und `ca.pub` wird nicht automatisch verteilt).
