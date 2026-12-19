# Titán Launcher 3.0.0

## Nuevo

- **Pestaña Inicio**: cuatro tarjetas de arranque rápido (historia, servidor, dos de pruebas) y
  línea de estado con servidor, motores detectados y espacio libre.
- **Configuración de un clic**: Vodka estable 30 fps, Máximos fps y Calidad 1440p, aplicados al
  motor seleccionado.
- **Copia automática de partidas** antes de cada lanzamiento (pestaña Guardados).

## Correcciones

- El cierre del juego va por PID con `/T`, no por nombre: ya no mata otros procesos iguales.
- Casilla «Arrancar sin unirme al servidor», marcada por defecto, que además fuerza
  `start-mode = story` para que no entre en free roam.

# Titán Launcher 2.5.0

Primera publicación pública de Titán Launcher, el gestor y launcher de runtimes para GTA VI.

## Incluye

- Detección e instalación de motores compatibles.
- Verificación SHA-256 de juego, motores y componentes.
- Perfiles rápidos y perfiles por hardware.
- Configuración completa basada en `settings.ini`.
- Descarga y reparación de D3D12, DLSS, FidelityFX y Streamline.
- Lanzamiento con variables y flags por motor.
- Monitorización de procesos y ventanas.
- Copia y restauración de partidas.
- Comprobaciones de GPU, VRAM, RAM, paginación y estabilidad.

## Requisitos

- Windows 10 22H2 o Windows 11 de 64 bits.
- Visual C++ 2015-2022 x64.
- GPU NVIDIA RTX 20/30.
- Una copia local válida del juego.

## Instalación

Descomprime `Titan-2.5.0.zip` en una carpeta corta como `D:\TITAN` y ejecuta `TITAN.exe`.

Consulta [GUIA-USUARIO.md](GUIA-USUARIO.md) para la instalación, configuración y diagnóstico.

## Aviso

Titán no incluye ni distribuye archivos del juego ni motores. Las licencias y términos de los
motores son responsabilidad de sus respectivos proyectos.
