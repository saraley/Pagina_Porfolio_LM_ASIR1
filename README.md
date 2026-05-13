# Los Cachorros de Madrid - Restaurante

##  Descripción del Proyecto

Este proyecto corresponde al sitio web oficial del restaurante **Los Cachorros de Madrid**, un establecimiento de cocina tradicional española ubicado en el centro de Madrid. El sitio web incluye información sobre el restaurante, menú, sistema de reservas y datos de contacto.

---

##  Estructura del Proyecto

```
Proyecto_Restaurante/
├── contactos.html          # Página de contacto
├── formulario.html        # Página de reservas
├── menu.html              # Carta del restaurante
├── portada.html           # Página principal
├── pedidos.xml            # Pedidos en formato XML
├── pedidos.xsd            # Esquema validador de pedidos
├── README.md              # Documentación del proyecto
└── imag/
    ├── estilos.css        # Hoja de estilos global
    ├── bocatas.jpg
    ├── burguer.jpg
    ├── croquetas.JPG
    ├── entrantes.webp
    ├── IMG_6060.jpeg
    ├── jamon_iberico.jpeg
    ├── los_cachorros.webp
    ├── pizza.jpg
    └── raciones.webp
```

---

##  Páginas del Sitio Web

### 1. Portada (portada.html)
- Hero section con imagen de fondo
- Navegación principal
- Sección informativa con características del restaurante
- Botones de acceso a datos XML/XSD de pedidos

### 2. Menú (menu.html)
- Categorías: Entrantes, Principales, Postres
- Catálogo de platos con imágenes, descripciones y precios
- Diseño responsive con grid de tarjetas

### 3. Formulario de Reservas (formulario.html)
- Campos: Nombre, Email, Teléfono, Fecha, Hora, Comensales, Observaciones
- Validación HTML5 nativa
- Botones de acceso a datos XML/XSD de pedidos

### 4. Contacto (contactos.html)
- Información de contacto (dirección, teléfono, email)
- Horario de apertura
- Mapa placeholder
- Botones de acceso a datos XML/XSD de pedidos

---

##  Datos XML

### pedidos.xml
Archivo XML con ejemplos de pedidos/reservas del restaurante:
- 10 pedidos con información completa
- Datos de clientes (id, nombre, teléfono)
- Información de empleados (id, nombre, rol)
- Líneas de pedido (id plato, nombre, cantidad, precio)
- Resumen con estadísticas (total pedidos, ingresos, ticket medio)
- Pedidos por día

---

##  Esquemas XSD

### datos.xsd
Esquema XML que valida la estructura del archivo `datos.xml`:
- Tipos complejos para cada sección
- Restricciones de tipo de datos
- Elementos opcionales y requeridos

### pedidos.xsd
Esquema XML que valida la estructura del archivo `pedidos.xml`:
- Enumeraciones para estados de pedido
- Tipos para clientes, reservas, items
- Resumen estadístico

---

##  Estilos CSS

El archivo `estilos.css` contiene un diseño moderno y elegante:

### Paleta de Colores
| Color | Valor | Uso |
|-------|-------|-----|
| Primario | #1a1a1a | Fondos oscuros |
| Secundario | #2d2d2d | Tarjetas |
| Acento | #c9a227 | Elementos destacados |
| Acento Claro | #e8c547 | Precios |
| Texto | #f5f5f5 | Textos principales |
| Fondo | #0d0d0d | Fondo general |

### Características del Diseño
- Tema oscuro elegante
- Navegación fija con efecto blur
- Transiciones suaves
- Diseño responsive (mobile-first)
- Botones con efectos hover
- Grid de tarjetas adaptativo

---

##  Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Estilos modernos con variables CSS
- **XML**: Almacenamiento de datos
- **XSD**: Validación de esquemas XML

---

##  Cómo Usar

1. **Ver el sitio web**: Abrir `portada.html` en un navegador web
2. **Navegar**: Usar el menú de navegación para acceder a las diferentes secciones
3. **Hacer una reserva**: Completar el formulario en `formulario.html`
4. **Ver datos XML**: Hacer clic en los botones de la sección "Datos del Restaurante"
5. **Validar XML**: Utilizar un validador XML con los archivos XSD correspondientes

---

##  Convenciones de Código

- **ID y Class**: En español, camelCase
  - Ejemplos: `navegacionPrincipal`, `botonReservar`, `tarjetaMenu`
- **Comentarios**: En español
- **Nomenclatura**: Descriptive y coherente

---

##  Información del Proyecto

- **Versión**: 1.0
- **Fecha de creación**: Abril 2026
- **Autor**: Los Cachorros de Madrid
- **Idioma**: Español

---

##  Contacto

- **Dirección**: Calle Mayor, 45, Bajo A, 28013 Madrid
- **Teléfono**: +34 915 123 456
- **Email**: info@loscachorros.com
- **Web**: https://www.loscachorros.com

---

##  Licencia

Este proyecto es propiedad del restaurante Los Cachorros de Madrid. Todos los derechos reservados.