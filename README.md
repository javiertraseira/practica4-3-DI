# Práctica 4.3 Prototipos en Figma

En esta práctica utilizaremos Figma para diseñar interfaces gráficas, crear prototipos interactivos y mejorar interfaces previamente desarrolladas.

Aplicaremos los conocimientos adquiridos en la práctica 4.2 sobre Flexbox y CSS Grid Layout, relacionándolos con las herramientas de distribución y diseño adaptable disponibles en Figma.

Siempre que sea posible, se mantendrá la temática elegida en la práctica anterior.

## Parte 1 Prototipo de una aplicación móvil

Crea en Figma un prototipo interactivo de una aplicación móvil, preferiblemente relacionada con la temática de la interfaz web desarrollada en la `práctica 4.2`.

Puedes ayudarte de las plantillas, UI Kits y recursos disponibles en *Figma Community*.

**Estructura y navegación**

- Al menos 3 pantallas (frames) diferentes.
- Navegación funcional entre pantallas mediante prototipado interactivo (On Click / Navigate to).
- En cada pantalla deberá existir:
    - Un botón para avanzar o acceder a otra pantalla.
    - Un botón para regresar (si aplica).
- Un formulario sencillo, como un formulario de inicio de sesión, registro o contacto.

**Componentes visuales**

- Iconografía e imágenes, preferiblemente en formato SVG.
- Texto estructurado (títulos, párrafos, etiquetas).
- Creación de al menos un componente reutilizable y utilización de varias instancias.
- Utilización de Auto Layout para distribuir algunos de los elementos de la interfaz.
- Coherencia en los colores, tipografías y componentes visuales.
- Se podrán utilizar variantes de componentes, estilos y animaciones.

Puedes utilizar una guía de estilo como Material Design, las Human Interface Guidelines de Apple o definir una propia.

**Solución**

Crea un fichero `README.md` en la carpeta `parte1` que incluya:

- Breve descripción de la aplicación y su finalidad.
- Enlace al diseño y al prototipo interactivo en Figma.

Asegúrate de que el profesor dispone de permisos para visualizar el proyecto en Figma.

## Parte 2 Importación y diseño de la Landing Page

Recupera la interfaz web desarrollada en la práctica 4.2 e impórtala en Figma utilizando el plugin html.to.design y, si fuera necesario, su extensión para el navegador.

https://html.to.design/

El objetivo es importar y luego diseñar en Figma una sección de presentación que sirva como bienvenida y punto de acceso de la web desarrollada en la `práctica 4.2`.

### Importación de la interfaz

- Ejecuta la página web de la `práctica 4.2` desde Visual Studio Code.
- Captura e importa la página en Figma utilizando el plugin correspondiente.
- Comprueba que los elementos importados pueden editarse.
- Conserva una copia del diseño original y crea un duplicado sobre el que realizar las modificaciones.

> ⚠️ En caso de que no puedas importar correctamente la página, podrás utilizar una captura de pantalla como referencia para realizar el diseño.


### Diseño  de la Hero Section (Landing Page)

Diseña en Figma una sección de presentación de formato rectangular que sirva como bienvenida y punto de acceso a la interfaz web desarrollada en la `práctica 4.2`.

El diseño deberá ser visualmente atractivo, destacar sobre el resto de la interfaz y mantener una identidad visual coherente con la temática del proyecto.

Deberá incluir, al menos, los siguientes elementos:

- Un título y un breve texto de presentación.
- Uno o varios elementos gráficos, como fotografías, ilustraciones, iconos o formas vectoriales.
- Un fondo personalizado mediante colores, gradientes, imágenes o elementos decorativos.
- Al menos un elemento de llamada a la acción (*Call to Action* o CTA) que permita acceder a la interfaz desarrollada en la `práctica 4.2`.
- Algún elemento de interacción mediante las herramientas de prototipado de Figma.

Se podrán incorporar animaciones, transiciones, efectos visuales, componentes interactivos y otros recursos que enriquezcan el diseño.

La composición, las dimensiones y la distribución de los elementos serán libres. Se valorará la creatividad y la utilización de las diferentes herramientas de diseño y prototipado de Figma.

La Hero Section podrá diseñarse como una pantalla de bienvenida independiente o como una sección destacada dentro de la página web original.

### Exportación de recursos

Exporta desde Figma al menos un recurso gráfico en formato SVG para incorporarlo posteriormente a la interfaz web.

Este recurso podrá ser un icono, un logotipo, una ilustración, un fondo vectorial o cualquier otro elemento gráfico utilizado en el diseño.

**Solución**

Crea un fichero `README.md` en la carpeta `parte2` que incluya:

- Descripción de la Hero Section diseñada y de las decisiones de diseño.
- Enlace al diseño y al prototipo interactivo en Figma.

Incluye también en la carpeta los recursos gráficos exportados.

No te olvides asegurarte de que el profesor dispone de permisos para visualizar el proyecto en Figma.

## Parte 3. Exportación e integración de la Landing Page

Convierte el diseño de la Landing Page realizado en Figma a código HTML y CSS.

Puedes ayudarte del plugin **Figma to Code**, de las herramientas de inspección de Figma o de otros plugins de generación de código.

https://www.figma.com/community/plugin/842128343887142055

El objetivo no es únicamente generar código de forma automática, sino analizarlo, comprenderlo y realizar las modificaciones necesarias para integrarlo correctamente en una aplicación web.

### Requisitos técnicos

- Utiliza Flexbox y/o CSS Grid Layout para distribuir los elementos.
- Adapta la página a diferentes tamaños de pantalla.
- Exporta desde Figma al menos un recurso gráfico e incorpóralo a la página web.
- Implementa el funcionamiento de los elementos de llamada a la acción (CTA).
- Reproduce, en la medida de lo posible, las interacciones, transiciones o efectos visuales diseñados en Figma.
- Revisa y adapta manualmente el código generado por las herramientas utilizadas.

### Integración con la práctica 4.2

Incorpora la Landing Page como nueva página de inicio del proyecto desarrollado en la `práctica 4.2`.

Podrás realizar la integración de alguna de las siguientes formas:

- Como una nueva pantalla de bienvenida que permita acceder a la interfaz original.
- Como una sección destacada situada en la parte superior de la interfaz original.

En ambos casos, establece los enlaces o mecanismos de navegación necesarios para que los elementos de llamada a la acción permitan acceder al contenido de la interfaz web.

Si se utiliza una pantalla de bienvenida independiente, deberá existir también un mecanismo para regresar a ella.

El diseño incorporado y la interfaz original deberán mantener una identidad visual coherente en cuanto a colores, tipografías, imágenes y componentes visuales.


### Solución

Incluye en la carpeta `parte3`:

- El proyecto web completo, incluyendo la interfaz de la `práctica 4.2` y la nueva Hero Section.
- Los archivos HTML y CSS.
- Los recursos gráficos utilizados.
- Un fichero `README.md` de documentación.

