# Port experimental a Android (mejorado)

**Solo para uso personal.** La licencia prohíbe distribuir binarios modificados con IA.

## Compilar
1. Crea un repositorio **privado** en GitHub y sube el contenido de esta carpeta
   (incluida la carpeta oculta `.github`).
2. Pestaña **Actions** → **Build Android64** → **Run workflow**.
3. Si termina bien, descarga el artefacto y copia el `.geode` en Geode
   (GD 2.2091, Geode 6.x).
4. Si falla, copia el texto completo del error de Actions.

## Cambios respecto al original (desktop)
- OpenGL ES 3.1 + compute shaders (sin OpenCL, sin OpenGL 4.3).
- El compute shader **expande los vértices** (evita SSBOs en el vertex shader, problema común en Mali).
- Draw path en Android usa `glDrawArrays` + lectura del buffer de comandos (no depende de `DrawIndirect` / `MultiDrawIndirect`, que no están en el core de ES 3.1).
- Desactivados en Android: vista de overdraw, temporizadores GPU y profiler.
- La GPU necesita ≥ 12 SSBO blocks en compute (si no, el mod se desactiva solo).
- "GPU core count" por defecto 128 (ajústalo en settings).
- CMake: OpenCL solo se descarga en builds no-Android; se excluye `src/unused/`.

## Notas
- Sigue siendo experimental. Puede fallar o verse mal en algunos dispositivos (especialmente GPUs Mali antiguas o con pocos recursos).
- Si el build de Actions falla, pega el log.
