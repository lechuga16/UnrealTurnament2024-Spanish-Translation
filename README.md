# Unreal Tournament 2004 – Traducción al español

Este repositorio reúne la traducción al español de **UT2004 (Steam)** y los paquetes de voz para **UT2004 (Steam)** y **UT2004 (OldUnreal)**, incluida la corrección del tutorial de Combate mortal.

| Edición | Textos en español | Voces en español |
| --- | --- | --- |
| **UT2004 (Steam)** | Carpeta [`System/`](System/) de este repositorio. | Archivos `.est_uax` de [`Sounds/`](Sounds/). |
| **UT2004 (OldUnreal)** | Carpeta `SystemLocalized/est/` de OldUnreal. | Los mismos archivos `.est_uax` de [`Sounds/`](Sounds/). |

[Registro de cambios](CHANGELOG.md)

## Corrección del tutorial de Combate mortal

El paquete español de UT2004 reproduce dos clips en francés en el tutorial de Combate mortal (`DMTutorial_04` y `DMTutorial_10`). El repositorio incluye el [`NewTutorialSounds.est_uax`](Sounds/NewTutorialSounds.est_uax) del disco 3 de UT2003, que reproduce ambos clips en español. La introducción del tutorial conserva la mención a «Unreal Tournament 2003».

Verifiqué la reproducción de ambos clips en **UT2004 (Steam)**, versión 3369, y **UT2004 (OldUnreal)**, versión 3374. Gracias a **(CitN) MiLLaGui** por identificar el problema y documentar la corrección en el [issue #1](https://github.com/lechuga16/UnrealTurnament2024-Spanish-Translation/issues/1).

Si ya tienes el doblaje en español, cierra el juego, guarda una copia de `Sounds/NewTutorialSounds.est_uax` y sustitúyelo por el de este repositorio. Puedes comprobar el cambio en **Comunidad → Películas → Tutorial de Combate mortal**.

## Instalación en UT2004 (Steam)

1. Abre la carpeta raíz de Unreal Tournament 2004. En Steam, ve a **Biblioteca → UT2004 → Propiedades → Archivos instalados → Examinar**.
2. Copia las carpetas `Help/`, `Sounds/` y `System/` de este repositorio a la raíz del juego.
3. Activa el español como se indica más abajo.

## Instalación en UT2004 (OldUnreal)

1. Comprueba si el juego ya incluye los textos en español en `SystemLocalized/est/`. Si faltan, descarga [UT2004-Localization](https://github.com/OldUnreal/UT2004-Localization) y copia su carpeta `est/` dentro de `SystemLocalized/`.
2. Para instalar el doblaje y la corrección del tutorial, copia los `.est_uax` de [`Sounds/`](Sounds/) de este repositorio a la carpeta `Sounds` del juego.
3. [Activa el español](#activar-el-español).

**UT2004-Localization contiene solo archivos de texto.** Las voces en español y la corrección del tutorial se instalan desde este repositorio.

## Activar el español

1. Si `System/UT2004.ini` aún no existe, inicia el juego una vez y ciérralo.
2. Abre `System/UT2004.ini` con un editor de texto. En `[Engine.Engine]`, cambia `Language=int` por `Language=est`.
3. Guarda el archivo e inicia el juego.

Si prefieres los textos en español con voces en inglés, aplica los pasos de localización de texto de tu edición y omite la copia de los archivos `.est_uax`.

## Locutor de UT2003 con el juego en español

El menú de audio oculta el locutor de UT2003 cuando el juego está en español. Para usar su doblaje, copia [`announcermain.est_uax`](Sounds/announcermain.est_uax) a `Sounds/` si todavía falta.

Con el juego cerrado, abre `System/User.ini`. En `[UnrealGame.UnrealPlayer]`, reemplaza el valor de `CustomStatusAnnouncerPack` por el siguiente:

```ini
CustomStatusAnnouncerPack=UnrealGame.ClassicAnnouncer
```

Esto cambia el locutor de estado. El locutor de recompensas se configura por separado en `CustomRewardAnnouncerPack`.

### Mostrar UT2003 en el menú de audio

En **UT2004 (OldUnreal) 3374**, con el juego cerrado, abre `System/CacheRecords.ucl`. En la entrada `Announcer=` que contiene `ClassName=UnrealGame.ClassicAnnouncer`, cambia `EnglishOnly=1` por `EnglishOnly=0`. Al iniciar el juego, podrás elegir **UT2003** como locutor de estado en **Ajustes → Sonido**.

En la prueba con el menú original de OldUnreal, abrir y cerrar el menú de audio conservó el valor de `User.ini` aunque el selector mostrara «Mujer». Elegir otra voz y guardar sí reemplazó el valor.

Gracias a **Arkaivos** por señalar este ajuste en la guía de Steam.
