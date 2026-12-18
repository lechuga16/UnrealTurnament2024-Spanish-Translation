# Unreal Tournament 2004 – Traducción al español

Este repositorio reúne la traducción al español de **UT2004 (Steam)** y los paquetes de voz para **UT2004 (Steam)** y **UT2004 (OldUnreal)**, incluido el paquete de audio actualizado para los tutoriales de Combate mortal y Carrera de Bombardeo.

| Edición | Textos en español | Voces en español |
| --- | --- | --- |
| **UT2004 (Steam)** | Carpeta [`System/`](System/) de este repositorio. | Archivos `.est_uax` de [`Sounds/`](Sounds/). |
| **UT2004 (OldUnreal)** | Carpeta `SystemLocalized/est/` de OldUnreal. | Los mismos archivos `.est_uax` de [`Sounds/`](Sounds/). |

[Guía de Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=1674950536) · [Registro de cambios](CHANGELOG.md)

## Audio de los tutoriales

El paquete [`NewTutorialSounds.est_uax`](Sounds/NewTutorialSounds.est_uax) actualiza el doblaje de ambos tutoriales.

- En **Combate mortal**, los clips `DMTutorial_04` y `DMTutorial_10` se reproducen en español. La introducción editada omite la mención a «Unreal Tournament 2003».
- En **Carrera de Bombardeo**, se editaron las dos primeras frases de la narración y se ajustaron sus tiempos. La revisión del 15 de diciembre de 2026 elimina el chasquido que se oía en «es quizá», en la segunda frase.

Probé la nueva toma de Carrera de Bombardeo en **UT2004 (Steam) 3369** y **UT2004 (OldUnreal) 3374**. La frase se escucha completa y termina antes de que empiece la siguiente.

Gracias a **EN0L4cs** por editar las voces y a **(CitN) MiLLaGui** por extraer los audios y recompilar el paquete. MiLLaGui también documentó las frases en francés y realizó los ajustes de diciembre siguiendo las indicaciones de EN0L4cs. [Issue #2](https://github.com/lechuga16/UnrealTurnament2024-Spanish-Translation/issues/2) · [Issue #1](https://github.com/lechuga16/UnrealTurnament2024-Spanish-Translation/issues/1)

Si ya tienes el doblaje en español, cierra el juego, guarda una copia de `Sounds/NewTutorialSounds.est_uax` y sustitúyelo por el de este repositorio. Para probarlo, abre **Comunidad → Películas** y reproduce **Tutorial de Combate mortal** y **Tutorial de Carrera de bombardeo**.

## Instalación en UT2004 (Steam)

1. Abre la carpeta raíz de Unreal Tournament 2004. En Steam, ve a **Biblioteca → UT2004 → Propiedades → Archivos instalados → Examinar**.
2. Copia las carpetas `Help/`, `Sounds/` y `System/` de este repositorio a la raíz del juego.
3. Activa el español como se indica más abajo.

## Instalación en UT2004 (OldUnreal)

1. Comprueba si el juego ya incluye los textos en español en `SystemLocalized/est/`. Si faltan, descarga [UT2004-Localization](https://github.com/OldUnreal/UT2004-Localization) y copia su carpeta `est/` dentro de `SystemLocalized/`.
2. Para instalar el doblaje y el audio actualizado de los tutoriales, copia los `.est_uax` de [`Sounds/`](Sounds/) de este repositorio a la carpeta `Sounds` del juego.
3. [Activa el español](#activar-el-español).

**UT2004-Localization contiene solo archivos de texto.** Las voces en español y el audio actualizado de los tutoriales se instalan desde este repositorio.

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

## Locutor UT Clásico (UT99) con el juego en español

Este locutor usa las voces del Unreal Tournament original. Con el juego cerrado, copia [`AnnouncerClassic.est_uax`](Sounds/AnnouncerClassic.est_uax) a `Sounds/` si ya tenías instalado el doblaje. Si es tu primera instalación, el archivo va incluido al copiar la carpeta de sonidos.

### UT2004 (Steam)

1. Abre `System/User.ini`. Si aún no existe, inicia el juego una vez y ciérralo.
2. En la sección `[UnrealGame.UnrealPlayer]`, reemplaza el valor de `CustomStatusAnnouncerPack` por el siguiente y guarda el archivo.

```ini
CustomStatusAnnouncerPack=UnrealGame.UTClassicAnnouncer
```

### UT2004 (OldUnreal)

1. Con el juego cerrado, abre `System/CacheRecords.ucl`.
2. Busca la entrada `Announcer=` cuyo `ClassName` sea `UnrealGame.UTClassicAnnouncer`. En esa entrada, cambia `EnglishOnly=1` por `EnglishOnly=0` y guarda.
3. Inicia el juego y elige **UT Clásico** en **Ajustes → Sonido → Status Announcer** (locutor de estado).

El locutor de recompensas se configura por separado en `CustomRewardAnnouncerPack`. Algunos avisos, como el de arranque de la partida, usan la voz masculina de respaldo. El doblaje base incluye [`AnnouncerMale2k4.est_uax`](Sounds/AnnouncerMale2k4.est_uax) para esa voz en español.

Se verificaron los avisos de un minuto y treinta segundos, la cuenta final y el mensaje de derrota en partidas locales de **UT2004 (Steam) 3369** y **UT2004 (OldUnreal) 3374**.
