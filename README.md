# Proxy Radar Mod

Mod comunitario para **Slenderman Shadows Returns** que agrega una brújula HUD con temporizador, contador de objetivos y marcadores de coleccionables, llaves y salida. Está diseñado para ejecutarse con UE4SS.

> Proyecto comunitario independiente. No está afiliado, respaldado ni patrocinado por los creadores o distribuidores del juego.

## Funciones

- Brújula con orientación y marcadores dentro y fuera del radar.
- Puntos blancos para coleccionables y triángulos amarillos para llaves en mapas compatibles.
- Cuadro verde para indicar la salida cuando se han completado los objetivos.
- Pulso visual en los marcadores del radar; las flechas de dirección permanecen blancas y sin pulso.
- Temporizador y contador de objetivos restantes.
- Barra medidora de Stamina disponible en tiempo real.
- Soporte cooperativo sujeto a los actores y datos que el juego replique y exponga a cada jugador.

## Requisitos

- Una copia para PC de *Slenderman Shadows Returns*.
- UE4SS instalado y funcionando en el juego.

## Instalación

1. Instala UE4SS en el directorio del juego y comprueba que se carga correctamente.
2. Descarga y extrae el ZIP de este repositorio.
3. Copia la carpeta `SMSReturns` incluida aquí a la carpeta raíz del juego, junto al ejecutable. Si ya existe, combina las carpetas y conserva los archivos existentes.
4. Comprueba que estén `SMSReturns\Binaries\Win64\ue4ss\Mods\ProxyRadarMod\enabled.txt` y `SMSReturns\Binaries\Win64\ue4ss\Mods\ProxyRadarMod\Scripts\main.lua`.
5. Inicia el juego.

Para jugar en cooperativo, cada participante debe tener UE4SS y el mod instalado en su propio equipo. La detección de objetivos depende de la replicación y de los actores disponibles para cada jugador; por ello, el comportamiento puede variar entre mapas o sesiones.

## Herramienta para desactivar las consolas de UE4SS

En la raíz del paquete se incluyen `Desactivar consolas UE4SS.bat` y `Desactivar consolas UE4SS.ps1`. Ejecuta el archivo `.bat` y selecciona la unidad donde está la biblioteca de Steam del juego. La herramienta busca la instalación, crea una copia de seguridad de `UE4SS-settings.ini` y desactiva `ConsoleEnabled` y `GuiConsoleEnabled` en la sección `[Debug]`. Reinicia el juego para aplicar el cambio.

## Teclas

- **F6**: registra en el log de UE4SS las clases de actores del mapa actual.
- **F7**: activa o desactiva el mod.
- **F8**: activa el mod y recrea el HUD.

## Capturas In-Game

![Capturas de Pantalla](Capturas.jpg)

## Código y licencia

El script principal está en `SMSReturns/Binaries/Win64/ue4ss/Mods/ProxyRadarMod/Scripts/main.lua`. El código original de este proyecto se distribuye bajo la **GNU GPL versión 3**. Consulta [`LICENSE`](LICENSE) para leer el texto completo.

La licencia cubre el código de este mod, no el juego, UE4SS, sus marcas ni otros materiales de terceros.

## Descargo de responsabilidad

El mod se ofrece **sin garantía**, conforme a los términos de la GPL-3.0. Instálalo bajo tu responsabilidad y conserva copias de seguridad de tus archivos. No se garantiza compatibilidad con todas las versiones del juego, mapas, equipos o configuraciones multijugador. Consulta [`DISCLAIMER.md`](DISCLAIMER.md) para más información.
