<h1 align="center">Portfolio · Contacto</h1>

<p align="center">
  Página de contacto de un portfolio web, responsive y con tema claro y oscuro, desarrollada con HTML y CSS.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Responsive-161b22?style=flat-square&logo=googlechrome&logoColor=white" alt="Responsive" />
  <img src="https://img.shields.io/badge/DAW-LMSGI-1f6feb?style=flat-square" alt="DAW · LMSGI" />
</p>

<br/>

Proyecto realizado como **práctica** del módulo de Lenguajes de Marcas del ciclo de **Desarrollo de Aplicaciones Web (DAW)**. Es la página de contacto de la web personal de una desarrolladora, con una cabecera, un formulario de contacto y un pie, que se adapta a móvil y a escritorio.

## Objetivo

- Practicar la **estructura semántica** de una página en HTML.
- Construir un **formulario accesible** con validación del navegador.
- Maquetar con **Flexbox y Grid** siguiendo el enfoque móvil primero.
- Usar **variables CSS** para tener un tema claro y otro oscuro.

## Tecnologías

- HTML5 y CSS3
- `paleta.css` con las variables de color de los dos temas
- Tipografía Inter desde Google Fonts

## Características

- Diseño **móvil primero**, con una sola media query para escritorio a partir de 1024 px.
- **Tema oscuro** automático según la preferencia del sistema.
- Menú que resalta la **página actual** con `aria-current="page"`.
- Formulario de contacto con:
  - campos de tipo texto, correo, teléfono, lista desplegable y área de texto,
  - campos obligatorios que el navegador no deja enviar vacíos,
  - autocompletado de los datos personales.
- Foco visible al navegar con el **teclado**.
- Clases en español siguiendo la convención **BEM**.

## Cómo se adapta

En móvil, todos los campos van uno debajo de otro. A partir de 1024 px, el formulario pasa a **dos columnas**:

```text
[ Nombre             ] [ Apellidos          ]
[ Correo electrónico ] [ Teléfono           ]
[ Motivo del contacto                       ]
[ Mensaje                                   ]
[x] He leído y acepto la política de privacidad
                        [ Cancelar ] [ Enviar ]
```

El motivo, el mensaje y la casilla de privacidad ocupan **todo el ancho**, y los botones se alinean a la derecha.

## Arquitectura

```text
practica-portfolio/
├── css/
│   ├── paleta.css       # Variables de color
│   └── estilos.css      # Hoja de estilos
├── index.html           # Estructura de la página
└── readme.md
```

La hoja de estilos sigue este orden:

1. Se definen los estilos base: tipografía, enlaces, foco y contenedor.
2. Se da estilo a la cabecera, la presentación, el formulario y el pie en móvil.
3. Se añade la media query de escritorio, solo con lo que cambia.
4. Se redefinen las variables de color para el tema oscuro.
5. Se añaden los efectos al pasar el ratón y las transiciones.

## Desarrollo local

### Requisitos

- Un navegador web actualizado

### Ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/ismaelmartinn/practica-portfolio.git
   cd practica-portfolio
   ```

2. Abre `index.html` en el navegador.

También puedes abrirlo con la extensión **Live Server** de Visual Studio Code.

## Estado del proyecto

**Terminado.** Entregado como práctica del ciclo DAW.

## Contacto

Puedes conocer más sobre mí y ver el resto de mis proyectos en mi portfolio:

[ismartin.com](https://ismartin.com/) · [LinkedIn](https://www.linkedin.com/in/ismaelmartinn) · [GitHub](https://github.com/ismaelmartinn)
