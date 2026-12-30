# OneSpace Workspace — instaladores

[English](README.md)

Aquí se publican los instaladores de OneSpace Workspace. Descárgalos desde
[Releases en GitHub](https://github.com/aarweb/onespace-releases/releases/latest)
o elige tu sistema en la [página de descargas](https://onespaceapp.net/es/descargar/).
Más información en la [web oficial de OneSpace Workspace](https://onespaceapp.net/).

| Sistema | Estado |
|---|---|
| Linux x64 | Disponible (`.tar.gz`) |
| Windows x64 | Disponible (instalador `-setup.exe`) |
| macOS Apple Silicon | Disponible hasta la [0.1.0-beta.526](https://github.com/aarweb/onespace-releases/releases/tag/v0.1.0-beta.526) (`.dmg`) |

Los instaladores de GitHub aún no llevan firma de Microsoft ni de Apple.
La firma OpenPGP autentica `SHA256SUMS`, que contiene las sumas con las que
puedes comprobar la integridad de los archivos descargados.

## Verificar la descarga

Cada release incluye `SHA256SUMS`, su firma `SHA256SUMS.asc` y la clave pública
`onespace-release-signing.pub.asc` (también en este repositorio).

Huella de la clave: `FC50 9615 2F0B 8505 CDF7  312A 38C6 A603 3FCF 75A4`

```sh
gpg --import onespace-release-signing.pub.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
```

En macOS, usa `shasum -a 256 --ignore-missing -c SHA256SUMS` para el último paso.
Descarga los tres archivos de la misma release que tu instalador.

## Windows

También puedes instalar OneSpace Workspace desde la
[Microsoft Store](https://apps.microsoft.com/detail/9nnscc56rds8).

Si has descargado el instalador de GitHub, ejecuta
`OneSpace-*-windows-x64-setup.exe`. SmartScreen avisará de un editor desconocido:
**Más información → Ejecutar de todas formas**.

Para verificar en PowerShell: `Get-FileHash .\OneSpace-*-setup.exe` y compara con `SHA256SUMS`.

## macOS

Abre el `.dmg` y arrastra OneSpace a Aplicaciones. Solo Apple Silicon (M1 o posterior).

Si al intentar abrir la app macOS avisa de que no puede verificar al desarrollador,
ve a **Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente** solo si
has verificado el archivo oficial con los pasos anteriores.
Consulta las [instrucciones de Apple](https://support.apple.com/es-es/102445).

## Linux

```sh
tar -xzf OneSpace-*-linux-x64.tar.gz
./OneSpace-Beta/start-beta.sh
```

Requiere entorno gráfico y las bibliotecas de Electron (GTK3, NSS, ALSA y GBM).
