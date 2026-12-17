# 🗺️ mapaMarker

Mapa interactivo construido con **HTML, CSS y JavaScript** que utiliza la **API de Google Maps JavaScript** para mostrar la ciudad de **Vitoria-Gasteiz** y un marcador sobre la **Plaza de la Virgen Blanca**.

Al hacer clic en el marcador se abre una ventana de información (`InfoWindow`) con una breve descripción de la ciudad y un enlace a su artículo de Wikipedia.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?style=flat&logo=googlemaps&logoColor=white)
![License](https://img.shields.io/badge/License-GPLv3-blue.svg)

---

## 📋 Descripción

`mapaMarker` es un ejemplo sencillo y didáctico de integración de Google Maps en una página web. El proyecto:

- Inicializa un mapa centrado en Vitoria-Gasteiz.
- Añade un marcador en la Plaza de la Virgen Blanca.
- Muestra una ventana informativa al pulsar el marcador.
- Incluye enlaces y texto descriptivo de la ciudad.
- Registra mensajes de depuración en la consola del navegador.

Es un punto de partida ideal para aprender a trabajar con marcadores, ventanas de información y la API de Google Maps.

---

## ✨ Características

- 🗺️ Mapa a pantalla completa.
- 📍 Marcador personalizado con título.
- 💬 Ventana de información interactiva.
- 🔗 Enlace externo a Wikipedia.
- 📱 Diseño responsive gracias al viewport y al tamaño flexible del mapa.
- 🧩 Código ligero sin frameworks ni dependencias de compilación.
- 🐞 Mensajes de consola para facilitar el aprendizaje y la depuración.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página |
| CSS3 | Estilos y tamaño del mapa |
| JavaScript (ES5) | Lógica del mapa y eventos |
| Google Maps JavaScript API | Renderizado del mapa y marcadores |

---

## 📁 Estructura del proyecto

```text
mapaMarker/
├── css/
│   └── styles.css       # Estilos del mapa y de la página
├── script/
│   └── app.js           # Inicialización del mapa, marcador e InfoWindow
├── index.html           # Página principal
├── LICENSE              # Licencia GPLv3
└── README.md            # Documentación del proyecto
```

***

## ✅ Requisitos previos

Antes de ejecutar el proyecto necesitas:

1. Un navegador web moderno (Chrome, Firefox, Edge, Safari, etc.).
2. Una **API key de Google Maps** con la **Maps JavaScript API** habilitada.
3. Un proyecto en [Google Cloud Console](https://console.cloud.google.com/) con facturación configurada, si corresponde.

> Google Maps Platform requiere una clave válida y, en la mayoría de los casos, una cuenta de facturación activa. Consulta los precios y la cuota gratuita actuales en la documentación oficial.

***

## 🚀 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/mapaMarker.git
cd mapaMarker
```

### 2. Obtener una API key de Google Maps

1. Accede a [Google Cloud Console](https://console.cloud.google.com/).
2. Crea un proyecto o selecciona uno existente.
3. Habilita **Maps JavaScript API**.
4. Crea una credencial de tipo **API key**.
5. Restringe la clave a los dominios desde los que se usará el mapa.

### 3. Configurar la API key

Abre `index.html` y sustituye `APIKEY` por tu clave:

```html
<script async defer
  src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY&callback=initMap">
</script>
```

### 4. Ejecutar el proyecto

Puedes abrir `index.html` directamente en el navegador, aunque se recomienda usar un servidor local:

```bash
# Con Python 3
python -m http.server 8000
```

Después, visita:

```text
http://localhost:8000
```

También puedes usar extensiones como **Live Server** en Visual Studio Code.

***

## 🧭 Uso

1. Abre la página en el navegador.
2. El mapa se cargará centrado en Vitoria-Gasteiz con zoom 13.
3. Verás un marcador sobre la Plaza de la Virgen Blanca.
4. Haz clic en el marcador para abrir la ventana de información.
5. Usa los controles del mapa para hacer zoom, desplazarte o cambiar a vista de satélite.

***

## ⚙️ Personalización

### Cambiar la ubicación del mapa

En `script/app.js`, modifica las coordenadas y el nivel de zoom:

```javascript
var virgenBlanca = {
    lat: 42.846667,
    lng: -2.673056
};

var map = new google.maps.Map(document.getElementById('map'), {
    zoom: 13,
    center: virgenBlanca
});
```

Puedes obtener coordenadas desde [Google Maps](https://www.google.com/maps) haciendo clic derecho sobre un punto y copiando latitud y longitud.

### Cambiar el marcador

```javascript
var marker = new google.maps.Marker({
    position: virgenBlanca,
    map: map,
    title: 'Mi nuevo marcador'
});
```

### Cambiar el contenido de la ventana

Edita la variable `contentString` en `script/app.js`:

```javascript
var contentString =
    '<div id="content">' +
    '<h1>Mi lugar favorito</h1>' +
    '<p>Descripción del lugar.</p>' +
    '</div>';
```

### Añadir varios marcadores

Puedes crear un array de ubicaciones y recorrerlo:

```javascript
var lugares = [
    { lat: 42.846667, lng: -2.673056, titulo: 'Virgen Blanca' },
    { lat: 42.850000, lng: -2.670000, titulo: 'Otro punto' }
];

lugares.forEach(function (lugar) {
    var marker = new google.maps.Marker({
        position: { lat: lugar.lat, lng: lugar.lng },
        map: map,
        title: lugar.titulo
    });
});
```

***

## 🎨 Estilos

El mapa ocupa el 100% de la altura de la ventana gracias a `css/styles.css`:

```css
#map {
    height: 100%;
}

html,
body {
    height: 100%;
    margin: 0;
    padding: 0;
}
```

Puedes ajustar la altura, añadir una cabecera, un pie de página o integrar el mapa dentro de un contenedor con dimensiones concretas.

***

## 🧪 Solución de problemas

### El mapa no se carga

- Comprueba que has sustituido `APIKEY` por una clave válida.
- Verifica que **Maps JavaScript API** está habilitada en Google Cloud.
- Revisa que la clave no tenga restricciones que bloqueen tu dominio o `localhost`.
- Abre la consola del navegador para consultar errores relacionados con la API.

### Aparece el error `Google Maps JavaScript API error: RefererNotAllowedMapError`

La API key tiene restricciones de referente. Añade el dominio o `http://localhost:8000/*` a la lista de referentes permitidos.

### Aparece `This page can't load Google Maps correctly`

Suele indicar un problema de facturación, una clave no válida o que la API no está habilitada. Revisa la configuración del proyecto en Google Cloud.

### El mapa aparece en blanco

- Asegúrate de que el contenedor `#map` tiene altura.
- Comprueba que el script de Google Maps se carga después de `app.js` o que `initMap` está disponible globalmente.
- Revisa si hay errores de JavaScript en la consola.

### El marcador no aparece

- Verifica que las coordenadas están dentro del área visible del mapa.
- Comprueba que `map: map` está presente en la configuración del marcador.
- Asegúrate de que el objeto `google.maps.Marker` se crea después de que la API esté cargada.

***

## 🔐 Buenas prácticas con la API key

- No publiques claves privadas en repositorios públicos.
- Restringe la clave por dominio, aplicación o IP según el caso.
- Limita la clave únicamente a las APIs necesarias.
- Configura alertas de presupuesto y cuotas en Google Cloud.
- Rota la clave si sospechas que ha sido comprometida.

Para proyectos en producción, considera usar variables de entorno o un backend que sirva la clave de forma controlada.

***

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar el proyecto:

1. Haz un fork del repositorio.
2. Crea una rama para tu cambio:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza tus cambios y confirma:

```bash
git commit -m "Añade nueva funcionalidad"
```

4. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

5. Abre un Pull Request describiendo los cambios.

También puedes abrir un issue para reportar errores o proponer mejoras.

***

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0 (GPLv3)**. Consulta el archivo [LICENSE](LICENSE) para más información.

***

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [mapaMarker](https://github.com/jsersan/mapaMarker)

***

## ⭐ Apoya el proyecto

Si este proyecto te resulta útil, considera darle una estrella en GitHub. ¡Gracias!
