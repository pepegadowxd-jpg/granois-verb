# GRANOIS VERB — by Pepegadow

Plugin **VST3** de *reverse reverb* para voces e instrumentos, hecho con [JUCE](https://juce.com).
Funciona en FL Studio (y en cualquier DAW que acepte VST3).

## Qué hace

La reverb "sube" **antes** de cada sonido (efecto clásico de voz invertida). Se calcula en tiempo real por granos:
se toma un trozo del audio, se invierte, pasa por una reverb, se vuelve a invertir y se suman los granos con solapamiento.

## Controles (10 perillas)

| Perilla   | Qué hace |
|-----------|----------|
| LENGTH    | Largo del grano en ms (100–1200). Cuanto más largo, más espacio para el swell |
| SWELL     | Cuánto dura la subida de la reverb antes del sonido (proporción de LENGTH) |
| DECAY     | Tamaño/duración de la reverb |
| DAMPING   | Cuánto se apagan los agudos de la cola |
| WIDTH     | Ancho estéreo (0 = mono) |
| LOW CUT   | Filtro pasa-altos sobre el efecto |
| HIGH CUT  | Filtro pasa-bajos sobre el efecto |
| DRIVE     | Saturación suave del efecto |
| MIX       | Seco / efecto |
| OUTPUT    | Volumen de salida (dB) |

- **12 presets** de fábrica (selector arriba a la derecha, con flechas `<` `>`).
- **Pantalla de espectro** en tiempo real del audio de salida.
- Tu foto está dentro del plugin (`Assets/foto.jpg`). Para cambiarla, reemplaza ese archivo por otro `.jpg` con el mismo nombre y vuelve a compilar.

## Latencia (importante)

Un reverse reverb necesita "ver el futuro", así que el plugin tiene latencia = `1.5 × LENGTH + SWELL × LENGTH`
(unos 1.2 s con los valores por defecto). El plugin la informa al host y **FL Studio la compensa automáticamente**
(mantén activada la compensación de latencia del mixer). Si mueves LENGTH/SWELL mientras suena, puede haber un pequeño
desplazamiento temporal; si FL no se ajusta bien, vuelve a cargar el plugin.

## Cómo compilarlo

### Opción A — sin instalar nada (GitHub Actions)
1. Crea un repositorio nuevo en GitHub y sube **todo el contenido** de esta carpeta (incluida la carpeta oculta `.github`).
2. Entra a la pestaña **Actions**, espera a que termine "Build GRANOIS VERB" (unos 10–15 min la primera vez).
3. Abre la ejecución y descarga el artefacto **GRANOIS-VERB-VST3** (zip).

### Opción B — en tu PC con Windows
1. Instala [Visual Studio 2022 Community](https://visualstudio.microsoft.com/) con la carga de trabajo *Desarrollo para el escritorio con C++*, y [CMake](https://cmake.org/download/).
2. En una terminal dentro de esta carpeta:
   ```
   cmake -B build -G "Visual Studio 17 2022" -A x64
   cmake --build build --config Release --target GranoisVerb_VST3
   ```
3. El plugin queda en `build/GranoisVerb_artefacts/Release/VST3/GRANOIS VERB.vst3`.

## Instalación en FL Studio

1. Copia la carpeta/archivo `GRANOIS VERB.vst3` a `C:\Program Files\Common Files\VST3`.
2. En FL Studio: **Options → Manage plugins → Find installed plugins** (o *Verify plugins*).
3. Búscalo como **GRANOIS VERB** en el selector de efectos del mixer.

## Nota

El código no se pudo compilar en el entorno donde se generó, así que la primera compilación puede mostrar
algún error menor de sintaxis. Si pasa, copia el mensaje de error y se corrige rápido.
