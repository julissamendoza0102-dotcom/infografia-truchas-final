Infografía Interactiva: Optimización Nutricional de la Trucha Arcoíris (2026)

Este proyecto consiste en una infografía web interactiva diseñada bajo el concepto de "Data Discovery". Su objetivo es comunicar estrategias técnicas y nutricionales para la crianza de la Trucha Arcoíris (Oncorhynchus mykiss) a productores acuícolas, técnicos y estudiantes del sector pesquero.

📌 Descripción del Proyecto

El problema central que aborda esta infografía es la ineficiencia en el crecimiento y el riesgo de enfermedades en la acuicultura debido a manejos nutricionales y ambientales inadecuados.

Para solucionar esto, la interfaz presenta un diseño visualmente muy limpio en su estado inicial. Al interactuar con las tarjetas (hacer hover o tap), se revelan datos duros, cifras críticas y gráficos estadísticos que cuentan una historia técnica coherente sobre las mejores prácticas proyectadas para el año 2026.

🚀 Características Técnicas

Data Discovery UI: La información compleja se oculta detrás de una interfaz minimalista, revelándose solo bajo interacción del usuario para evitar sobrecarga cognitiva.

Efectos CSS Nativos:

Efecto Hover (#15): Las tarjetas crecen ligeramente (transform: scale) y ganan una sombra pronunciada al pasar el cursor.

Sombra Interior / Cortina (#39): Una "cortina" de color se desliza desde abajo para revelar estadísticas profundas e información técnica.

Gráficos Generados con CSS y SVG: Incluye un gráfico circular (Pie Chart), gráfico de líneas, gráfico de barras, histograma y boxplot, construidos enteramente con conic-gradient, flexbox y SVG inline.

Iconografía Integrada: Los íconos vectoriales están embebidos directamente en el HTML para evitar dependencias externas, reducir tiempos de carga y permitir manipulación de color vía CSS.

Mobile First & Responsive Design: Adaptable a dispositivos móviles, tablets y escritorios utilizando CSS Grid Layout (auto-fit).

🛠️ Tecnologías Utilizadas

HTML5: Estructura semántica.

CSS3 (Vanilla): Estilos, animaciones, variables nativas (:root), y micro-interacciones sin necesidad de frameworks pesados como Bootstrap o Tailwind.

SVG: Gráficos e iconografía escalable integrada.

JavaScript (Vanilla): (Opcional/Preparado) Lógica lista y estructurada de forma no bloqueante (defer) para integrar consumo de datos estadísticos mediante un API o archivo .json mediante fetch().

🎨 Paleta de Colores (STORM)

Rol del Color

Hexadecimal

Uso

Principal

#005F73

Encabezados, fondos de cortina de datos, íconos iniciales.

Secundario

#0A9396

Fondos de tarjeta en hover, detalles gráficos.

Acento

#94D2BD

Bordes, textos de impacto (cifras), visualización de datos.

📁 Estructura del Proyecto

Gracias a la optimización del código, el proyecto es altamente portable y consta de un único archivo principal:

/infografia-trucha
│
├── index.html       # Archivo principal (Contiene todo el HTML, CSS, SVG y JS)
└── /data            # (Opcional)
    └── stats.json   # Archivo preparado para consumo de datos dinámicos futuros


💻 Instalación y Uso

Descarga o clona este repositorio.

No se requiere instalación de dependencias ni Node.js.

Simplemente haz doble clic en el archivo index.html para abrirlo en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).

📄 Créditos y Fuentes

Fuente de Datos: - Stanford STORM Research Lab. (2026). Optimal feeding strategies and nutritional management for Rainbow Trout farming.

Universidad Tecnológica del Perú. (2026). Manual de alimentación y cuidado: La trucha arcoíris (Oncorhynchus mykiss).

Diseño y Desarrollo: Julissa Mendoza Melgarejo