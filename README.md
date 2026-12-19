<p align="center"><img src="docs/icono.png" width="128" alt="Titán Launcher"></p>

# Titán Launcher

![Inicio](docs/capturas/01-inicio.png)


Launcher y gestor de motores (*runtimes*) para ejecutar el dump de **GTA VI (Xbox Series)** en
Windows. Detecta los motores instalados, verifica su integridad, aplica perfiles por equipo y
lanza el juego con los ajustes de cada motor.

- Descarga: pestaña **Releases** de este repositorio.
- Requisitos: Windows 10/11 x64, tu propia copia del juego y uno de los motores compatibles.
- Este repositorio **solo publica el programa compilado**; el código fuente no se distribuye.

## Capturas

| Motores | Perfil rápido |
|---|---|
| ![Motores](docs/capturas/02-motores.png) | ![Perfil rápido](docs/capturas/03-perfil-rapido.png) |
| ![Ajustes](docs/capturas/04-ajustes.png) | |

## Qué hace

- **Inicio rápido**: cuatro tarjetas (historia, servidor, dos de pruebas) que seleccionan motor y
  perfil y lanzan de un clic, más tres botones de configuración: *Vodka estable 30 fps*,
  *Máximos fps* y *Calidad 1440p*.
- **Motores**: detecta larp, vodka, darner y SHADDER, cada versión en su carpeta, y nunca
  sobrescribe una instalación.
- **Integridad**: SHA-256 de juego, motores y componentes antes de instalar o lanzar.
- **Perfiles**: rápidos y por hardware, sobre el `settings.ini` real de cada motor.
- **Componentes**: descarga y repara D3D12, DLSS, FidelityFX y Streamline.
- **Guardados**: copia automática de la partida antes de cada lanzamiento.
- **Cierre seguro**: termina el juego por PID con su árbol de procesos, no por nombre.

## Requisitos

- Windows 10 22H2 o Windows 11, 64 bits.
- Tu propia copia del juego (este programa **no** incluye ni distribuye archivos del juego).
- Un motor compatible instalado (larp, vodka, darner o SHADDER) y una GPU con DirectX 12.

## Licencias de terceros

El ejecutable incluye CPython y Tcl/Tk. Sus licencias completas están en
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Aviso legal

Titán Launcher es una herramienta independiente. No está afiliado, asociado, autorizado,
respaldado ni vinculado de ninguna forma con los titulares de los derechos del juego. No
contiene, distribuye ni descarga archivos del juego, ni código de terceros. Los motores que
gestiona son proyectos de terceros con sus propias licencias; este programa solo los detecta y
los ejecuta.

El programa se distribuye **tal cual**, sin garantía de ningún tipo. Úsalo bajo tu
responsabilidad y solo con copias del juego que poseas legalmente.
