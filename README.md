<div align="center">

<img src="docs/img/logo.png" width="96" alt="DataSquad BI">

# DataSquad BI

**Inteligencia de negocio de escritorio, con Python por dentro.**
Junta tus datos, transfórmalos, calcula y preséntalos a técnicos y no técnicos, sin código y con la puerta abierta a modelos de IA.

![Versión](https://img.shields.io/badge/versión-0.1-4f46e5)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11-0f172a)
![Python](https://img.shields.io/badge/programación-Python-3776ab)
![IA](https://img.shields.io/badge/IA-Ollama%20·%20Claude%20·%20ChatGPT%20·%20DeepSeek-22d3ee)
![Licencia](https://img.shields.io/badge/licencia-propietaria-6b7280)

[**Sitio web**](https://datasquad.pages.dev/bi/) ·
[**Descargar**](https://datasquad.pages.dev/suite/) ·
[**Contacto**](mailto:datasquadoficial@gmail.com)

</div>

> [!NOTE]
> Este repositorio es la **ficha pública** de DataSquad BI: explica qué es, cómo funciona y cómo obtenerlo.
> El código fuente es privado.

<p align="center">
  <a href="https://datasquad.pages.dev/bi/"><img src="docs/img/video.jpg" width="820" alt="Presentación de DataSquad BI (66 s)"></a>
  <br><sub>Presentación de 66 segundos · clic para verla en el sitio</sub>
</p>

---

## ¿Qué es?

DataSquad BI es un **diseñador de informes de escritorio**. Cargas tus tablas, las relacionas,
las limpias con pasos en Python, creas medidas y armas páginas con gráficas, tarjetas, tablas,
mapas y segmentaciones que se filtran entre sí. Al final lo presentas en pantalla completa,
con animaciones, o lo exportas a PDF.

<p align="center"><img src="docs/img/pres1.jpg" width="900" alt="Tablero de cristal de DataSquad BI"></p>

Al abrirlo, una **presentación de bienvenida** muestra lo que se puede lograr y una
**guía de herramientas** explica paso a paso dónde está cada cosa.

<p align="center"><img src="docs/img/guia.jpg" width="900" alt="Guía de herramientas al iniciar"></p>

## Por qué DataSquad BI

| | |
|---|---|
| 🐍 **Todo con Python** | Cada transformación es un paso de Python que puedes leer y cambiar; las fórmulas tienen modo estilo Python. |
| 🧠 **Modelos de IA** | Objetos visuales que corren modelos (scikit-learn, XGBoost, PyTorch…) con los datos filtrados, pronósticos y apps Streamlit dentro de la página. |
| 💬 **Asistente IA** | Pregúntale a tu informe en español con Ollama (local), Claude, ChatGPT o DeepSeek. Servidor MCP para Claude Desktop. |
| 🎨 **Diseño sin código** | Diseños de cristal, menús laterales, botones de navegación y tarjetas animadas desde el panel de formato. |
| 👥 **Para todo público** | Tableros claros para dirección; fórmulas, código y datos auditables para el equipo técnico. |
| 🖥️ **Local** | Corre en tu equipo. Tus datos no salen de tu computadora salvo que tú lo pidas. |

## Cómo funciona

```mermaid
flowchart LR
    A([Datos<br/>Excel · CSV · Parquet · Web/API]) --> B[Transformar<br/>pasos en Python]
    B --> C[Modelo<br/>tablas relacionadas]
    C --> D[Medidas<br/>fórmulas]
    D --> E[Páginas<br/>visuales + IA]
    E --> F([Presentar<br/>F5 · animado · PDF])
```

1. **Trae tus datos**: Excel, CSV, Parquet, páginas web y APIs; apila los archivos nuevos sobre los anteriores.
2. **Transforma** con una cadena de pasos en Python (pandas y tus funciones).
3. **Relaciona** tablas en la vista de modelo para que se filtren entre sí.
4. **Calcula** medidas y columnas, en modo simple o con fórmulas estilo Python.
5. **Visualiza** con más de veinte objetos visuales, 3D, mapas, ejes de reproducción y diseños de cristal.
6. **Presenta** en pantalla completa, en modo animado o exporta a PDF.

## Capturas

<table>
  <tr>
    <td width="50%"><img src="docs/img/pres2.jpg" alt="Página de ventas"><br><sub><b>Página con menú lateral</b> — tarjetas, barras apiladas y medidor.</sub></td>
    <td width="50%"><img src="docs/img/pipes.jpg" alt="Transformar con Python"><br><sub><b>Transformar datos</b> — cada paso es Python, con vista previa.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/modelo.jpg" alt="Vista de modelo"><br><sub><b>Vista de modelo</b> — relaciones entre tablas detectadas.</sub></td>
    <td><img src="docs/img/informe.jpg" alt="Editor de informes"><br><sub><b>Editor</b> — filtros, visualizaciones y campos a la mano.</sub></td>
  </tr>
</table>

## Funciones

- **Datos**: Excel, CSV, Parquet, web/API con actualización periódica, tiempo real, apilar datos nuevos, recortar fechas.
- **Transformar**: pipelines de pasos en Python, gestor de librerías Python (instalar/actualizar).
- **Modelado**: relaciones, medidas y columnas, tablas escritas a mano.
- **Visuales**: barras, líneas, áreas, dona, tarjetas, tablas, matrices, mapas, 3D, segmentaciones, botones y ejes de reproducción.
- **IA**: objetos visuales Python, pronósticos, apps Streamlit en la página, asistente (Ollama, Claude, ChatGPT, DeepSeek) y servidor MCP.
- **Presentar**: pantalla completa, presentación animada y exportación a PDF.
- **Temas** claro y noche; guía de herramientas integrada.

## Casos de uso

| Área | Ejemplo |
|---|---|
| **Retail y farmacias** | Ventas por cadena y tienda, inventario, sugerido de pedido de pie de camión y pronóstico de demanda. |
| **Finanzas** | Cartera, morosidad y metas por sucursal, con modelos de riesgo corriendo en Python dentro del informe. |
| **Operaciones** | Indicadores diarios que se actualizan solos desde Excel, carpetas o una API. |
| **Dirección** | Una presentación animada para la junta, con el mismo informe que usa el equipo técnico. |

## Para técnicos y no técnicos

| Si eres… | Lo que usas |
|---|---|
| **Usuario de negocio** | Arrastrar campos, segmentaciones, diseños listos, presentar y exportar a PDF. Sin código. |
| **Analista** | Relaciones, medidas, columnas calculadas, fórmulas estilo Python y transformaciones paso a paso. |
| **Científico de datos** | Python completo: pandas, scikit-learn, XGBoost, PyTorch, Streamlit y el servidor MCP. |

## Arquitectura (resumen)

| Componente | Rol |
|---|---|
| **Editor de informes** | Aplicación de escritorio en Rust: lienzo, páginas, objetos visuales y presentación. |
| **Motor de datos** | Tablas en memoria, relaciones, filtros cruzados y medidas calculadas al vuelo. |
| **Python** | El intérprete del equipo corre los pasos de transformación, los objetos visuales y los modelos. |
| **Asistente** | Ollama local o un proveedor en la nube que el usuario elige; servidor MCP para Claude Desktop. |
| **Archivo .dsbi** | Un solo archivo con datos, páginas, medidas y pipelines, fácil de compartir. |

## Requisitos

- Windows 10 u 11, 64 bits.
- Python 3 (opcional) para los pasos de transformación, los objetos visuales Python y los modelos de IA.
- Se instala desde el **lanzador DataSquad** ([descargar](https://datasquad.pages.dev/suite/)).

## Hoja de ruta

| Etapa | Contenido | Estado |
|---|---|---|
| Informes | Lienzo, objetos visuales, filtros cruzados, medidas y formato | ✅ Entregado |
| Python | Transformaciones, objetos visuales Python, librerías y Streamlit | ✅ Entregado |
| Presentar | Presentación animada, diseños de cristal y exportación a PDF | ✅ Entregado |
| IA | Asistente multi-proveedor, servidor MCP y guía de herramientas | ✅ Entregado |
| Mapas vivos | Mapa animado con clima (nubes, lluvia, noche) | ⏳ Pendiente |
| Streamlit en cuadrícula | Apps Python configurables dentro del lienzo | ⏳ Pendiente |

## Preguntas frecuentes

<details>
<summary><b>¿Necesito saber programar?</b></summary>
No. Puedes cargar, relacionar, calcular y diseñar sin código. Python está ahí para cuando quieras ir más allá.
</details>

<details>
<summary><b>¿Mis datos salen de mi computadora?</b></summary>
No. Todo corre localmente. El asistente IA es opcional; con Ollama también es local.
</details>

<details>
<summary><b>¿Puedo usarlo en mi empresa?</b></summary>
Escríbenos a <a href="mailto:datasquadoficial@gmail.com">datasquadoficial@gmail.com</a> y te contamos las opciones.
</details>

## Colabora

¿Tienes una idea, encontraste un error o quieres sumarte? Las propuestas se revisan, se platican
y las que encajan entran en las próximas versiones, con crédito para quien las propuso.

- 💡 [Proponer una idea](../../issues/new)
- 🐞 [Reportar un error](../../issues/new)
- 📧 [datasquadoficial@gmail.com](mailto:datasquadoficial@gmail.com) para pruebas, alianzas o acceso al código.

Lee la [guía para colaborar](CONTRIBUTING.md).

### Colaboradores

<a href="https://github.com/DataSquadOficial/BI/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=DataSquadOficial/BI" alt="Colaboradores">
</a>

<sub>Hecho con <a href="https://contrib.rocks">contrib.rocks</a>.</sub>

## Licencia

© 2026 DataSquad. Todos los derechos reservados. DataSquad BI es software propietario;
este repositorio contiene solo documentación e imágenes del producto. Consulta [LICENSE](LICENSE).

<div align="center">
<sub>Hecho en México por <a href="https://datasquad.pages.dev">DataSquad</a> · ¡El futuro se predice, con DataSquad se aprende!</sub>
</div>
