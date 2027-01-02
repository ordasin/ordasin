<p align="center"><img src="banner.svg" width="100%" alt="ordasin: compatibility layers and emulation"></p>

**I specialise in compatibility layers and emulation:** getting console software to run on Windows, from loading the executable to translating its GPU work to Vulkan. I also build native tools for playing on PC, a browser, a launcher and a control panel for Radeon cards, and [Silex](https://github.com/ordasin/silex), a systems language. [Español abajo](#español)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ordasin/rift"><img src="https://raw.githubusercontent.com/ordasin/rift/main/docs/inicio08.png" alt="RIFT start page with the Aurora theme"></a>
<h3><a href="https://github.com/ordasin/rift">RIFT</a></h3>
<b>Gaming browser in Rust.</b> The whole interface is native Win32, with no web UI. It pauses hidden tabs while you play, floats videos over the game and draws at your monitor's refresh rate. 10 languages.
<br><br><a href="https://github.com/ordasin/rift/releases/latest"><b>Download for Windows</b></a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ordasin/ordasin-vi"><img src="https://raw.githubusercontent.com/ordasin/ordasin-vi/HEAD/img/storm.png" alt="ORDASIN VI main menu during a storm"></a>
<h3><a href="https://github.com/ordasin/ordasin-vi">ORDASIN VI</a></h3>
<b>Full-screen game launcher in C# and HLSL.</b> The sea, sky and city are drawn live by your GPU. It manages mods, finds the one that crashes your game, and closes itself when you press Play.
<br><br><a href="https://github.com/ordasin/ordasin-vi#readme"><b>See it running</b></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ordasin/brasa"><img src="https://raw.githubusercontent.com/ordasin/brasa/main/docs/graficos.png" alt="Brasa graphics page with switches for Radeon features"></a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/ordasin/brasa">Brasa</a></h3>
<b>Lightweight control panel for AMD Radeon cards, in Rust.</b> Live temperatures, power and clocks, plus switches for Anti-Lag, Boost, Chill and more. A single 5 MB file with no ads and no telemetry. Experimental: tested only on an RX 6600.
<br><br><a href="https://github.com/ordasin/brasa/releases"><b>Download for Windows</b></a>
</td>
</tr>
</table>

### In the workshop

| Project | What it is | Status |
|---|---|---|
| **[Silex](https://github.com/ordasin/silex)** | Systems language with Rust-like ownership, a native compiler and a playground | Usable. Async, macros and annotated lifetimes are still missing |
| **[Lockhart](https://github.com/ordasin/lockhart)** | Compatibility layer in Rust: loader, kernel emulation, and shader and GPU translation to Vulkan | Reaches the 3D world at 2 to 3 FPS. Not playable yet |
| **ordasinAI** | Local workspace for AI agents on Windows, with approvals and MCP servers | First version |
| **Motor Libre** | Driving game with an engine and suspension workshop, made in Godot | Test build |
| **AI documentary studio** | Desktop app that turns a topic into a narrated 1080p documentary, without API keys | Private build |

**Lockhart will be public once it is finished.** Until then the code stays private and I only post [progress updates](https://github.com/ordasin/lockhart). If you want to collaborate, write to [misterios903@proton.me](mailto:misterios903@proton.me?subject=Lockhart) and tell me what you work on.

I also tune community compatibility layers for AMD Radeon cards. My test bench is an RX 6600.

**Works with:** Rust · C# · HLSL · Vulkan · Win32 · WebView2 · Python · TypeScript

---

## Español

**Mi especialidad son las capas de compatibilidad y los emuladores:** hacer que el software de consola funcione en Windows, desde cargar el ejecutable hasta traducir el trabajo de su GPU a Vulkan. También hago herramientas nativas para jugar en PC: un navegador, un launcher y un panel para gráficas Radeon. Y [Silex](https://github.com/ordasin/silex), un lenguaje de sistemas.

- **[RIFT](https://github.com/ordasin/rift)**: navegador gaming en Rust, con toda la interfaz nativa. Pausa las pestañas ocultas mientras juegas y saca los vídeos a una ventana flotante. [Descargar](https://github.com/ordasin/rift/releases/latest)
- **[ORDASIN VI](https://github.com/ordasin/ordasin-vi)**: launcher a pantalla completa en C# y HLSL. Gestiona los mods, encuentra el que falla y se cierra al empezar a jugar.
- **[Brasa](https://github.com/ordasin/brasa)**: panel ligero para gráficas AMD Radeon, en Rust. Muestra la gráfica en directo y enciende o apaga sus funciones. Experimental, probado solo en una RX 6600. [Descargar](https://github.com/ordasin/brasa/releases)
- **[Silex](https://github.com/ordasin/silex)**: lenguaje de sistemas con ownership al estilo de Rust, compilador nativo y playground. Se puede usar; todavía faltan async, macros y lifetimes anotados.
- **[Lockhart](https://github.com/ordasin/lockhart)**: capa de compatibilidad en Rust y Vulkan. Llega al mundo 3D a 2 o 3 FPS; todavía no es jugable. **Será público en cuanto esté acabado;** mientras tanto el código es privado y solo iré subiendo [los avances](https://github.com/ordasin/lockhart). Si quieres colaborar, escríbeme a [misterios903@proton.me](mailto:misterios903@proton.me?subject=Lockhart) y cuéntame en qué trabajas.
- **ordasinAI**, **Motor Libre** y un **estudio de documentales con IA**: en el taller.

¿Un fallo o una idea? Abre un *issue* en [RIFT](https://github.com/ordasin/rift/issues), [ORDASIN VI](https://github.com/ordasin/ordasin-vi/issues), [Brasa](https://github.com/ordasin/brasa/issues) o [Silex](https://github.com/ordasin/silex/issues).
