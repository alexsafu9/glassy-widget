<div align="center">

<img src="icon.png" width="140" alt="Icono de Glassy">

# Glassy

**Un widget de cristal líquido para tu escritorio de Windows 11**

Reloj, tiempo real y un cristal que desenfoca tu fondo, incluso si está animado.

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?style=flat-square)
![Electron](https://img.shields.io/badge/Electron-37-47848F?style=flat-square&logo=electron&logoColor=white)
![Licencia](https://img.shields.io/badge/licencia-MIT-green?style=flat-square)
![Sin claves](https://img.shields.io/badge/API%20keys-ninguna-8A2BE2?style=flat-square)

[**⬇️ Descargar la última versión**](../../releases/latest)

</div>

<!-- Añade aquí una captura: ![Glassy en el escritorio](captura.png) -->

---

## ✨ Qué incluye

| | |
|---|---|
| 🕰️ **Reloj** | Formato 24 h, segundos opcionales, fecha, día del año y saludo según la hora |
| 🌤️ **Tiempo** | Temperatura, sensación térmica, máxima y mínima, próximas 6 horas e iconos animados |
| 📍 **Ubicación** | Automática por IP o escribiendo tu ciudad |
| 🔋 **Estado** | Batería (en portátiles) y conexión |
| 🪟 **Cristal en vivo** | Desenfoca fondos animados, como los de Lively Wallpaper |
| 🎨 **Personalización** | 8 materiales, 10 temas y tus propios temas guardados |

## 📦 Instalación

1. Descarga `Glassy Setup 1.0.0.exe` desde [Releases](../../releases/latest).
2. Ejecútalo.
3. Si aparece **«Windows protegió su PC»**, pulsa **Más información → Ejecutar de todas formas**. Ocurre porque el instalador no está firmado.

## 🖱️ Cómo se usa

| Acción | Cómo |
|---|---|
| Mover el widget | Arrástralo desde el saludo |
| Ver más detalles | Haz clic en el reloj o en el tiempo |
| Abrir Ajustes | Botón ⚙, o doble clic en el icono de la bandeja |
| Ocultar o cerrar | Clic derecho en el icono de la bandeja |
| Iniciar con Windows | Ajustes → Widget → **Iniciar con Windows** |

El widget recuerda su posición y tu configuración.

## 🎨 Personalización

- **Materiales:** Liquid Glass, Crystal Glass, Frosted Glass, Dark Glass, Sólido, Transparente, Neumorphism y Minimal.
- **Colores:** principal, secundario, texto, iconos, cristal, degradado y reflejos.
- **Efectos:** opacidad, desenfoque, brillo, bordes, sombras, profundidad y animaciones.
- **Diseño:** tipografía, tamaños, radio, espaciado, alineación y tres distribuciones (vertical, horizontal y compacta).

Los controles que no afectan al material elegido aparecen atenuados.

## 🌊 Fondo animado en vivo

Actívalo en **Ajustes → Material → Fondo animado en vivo**.

> [!NOTE]
> Mientras está activo, el widget **no aparece en capturas ni grabaciones**, para no capturarse a sí mismo. También consume más CPU y GPU, así que conviene desactivarlo al jugar.

## 🛠️ Compilar desde el código

Necesitas [Node.js LTS](https://nodejs.org).

```bash
npm install
npm start        # ejecutar en modo desarrollo
npm run dist     # crear el instalador en dist/
```

<details>
<summary>¿«Electron failed to install correctly»?</summary>

Comprueba que npm no haya bloqueado el script de instalación:

```bash
npm install-scripts approve electron
cd node_modules/electron && node install.js
```

</details>

### Estructura

```
main.js       Ventanas, bandeja, ajustes y captura en vivo
preload.js    Puente seguro entre la app y la interfaz
index.html    Widget, panel de ajustes, materiales y temas
icon.png/ico  Icono de la aplicación
```

## 🔒 Privacidad

- No hay cuentas ni telemetría.
- La ubicación automática consulta [ipwho.is](https://ipwho.is), que recibe tu IP. Puedes desactivarla y escribir tu ciudad.
- El tiempo y la búsqueda de ciudades usan [Open-Meteo](https://open-meteo.com).
- La captura en vivo se procesa en tu PC; no se guarda ni se envía.
- Los ajustes se guardan en `%APPDATA%\Glassy\config.json`.

## ⚠️ Limitaciones

- Sin el modo en vivo, el cristal usa el fondo estático de Windows.
- `Win + D` puede ocultar el widget.
- No muestra las alarmas de Windows.
- La API gratuita de Open-Meteo es solo para uso no comercial.

## 🙏 Créditos

- Datos meteorológicos de [Open-Meteo](https://open-meteo.com) (CC BY 4.0).
- Tipografía [Inter](https://rsms.me/inter/), bajo licencia SIL OFL 1.1.

## 📄 Licencia

Código publicado bajo licencia **MIT**. Consulta el archivo `LICENSE`.

---

<div align="center">
<sub>Glassy es un proyecto independiente, sin relación con Apple ni con Microsoft.</sub>
</div>
