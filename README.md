# Unreal Tournament 2004 – Traducción al español (Legacy)

Este repositorio contiene mi traducción al español de **Unreal Tournament 2004**.

> ⚠️ **Estado de esta versión:**
> Esta traducción corresponde a una versión **anterior al parche de OldUnreal** (versión legacy).
> Puede requerir ajustes adicionales para instalaciones modernas parcheadas.

## Contenido del paquete

La estructura de este repositorio está preparada para copiarse en la carpeta raíz del juego:

- `Help/`
- `Sounds/`
- `System/`

## Instalación

1. Abre la carpeta raíz de Unreal Tournament 2004.
   - En Steam: Biblioteca → clic derecho en el juego → **Propiedades** → **Archivos instalados** → **Examinar**.
2. Copia las carpetas de este repositorio (`Help`, `Sounds`, `System`) dentro de la carpeta raíz del juego.
3. Inicia el juego una vez (si no existe todavía) para que se genere `UT2004.ini`.
4. Abre `UT2004.ini` con un editor de texto.
5. Busca esta línea:

   `Language=int`

6. Cámbiala por:

   `Language=est`

7. Guarda el archivo y ejecuta el juego.

## Notas

- Si `UT2004.ini` no aparece, inicia el juego al menos una vez y vuelve a revisar la carpeta `System`.
- Puedes conservar voces en inglés y usar solo textos en español modificando únicamente `UT2004.ini`.
- Este repositorio se mantiene como referencia histórica de la versión publicada originalmente.
