# Altura Cowork

Landing page responsive construida con HTML semántico y Tailwind CSS Play CDN. No requiere Node.js, npm, CLI, archivos CSS propios ni pasos de compilación.

## Abrir la página

1. Abre `index.html` en el navegador.
2. Ten conexión a internet para cargar Tailwind desde su CDN y la fuente Poppins desde Google Fonts.

El Play CDN genera los estilos en el navegador. Es práctico para aprender y hacer prototipos, pero Tailwind recomienda no usarlo como estrategia de estilos para un sitio de producción.

## ¿Qué es Tailwind?

Tailwind es un framework CSS de clases utilitarias. Cada clase representa una propiedad o un pequeño grupo de propiedades CSS. Se combinan en el atributo `class` del elemento HTML:

```html
<article class="rounded-card bg-surface p-6">
  <h2 class="text-xl font-semibold text-text">Un espacio para trabajar</h2>
</article>
```

En este ejemplo:

- `bg-surface` cambia el color de fondo.
- `p-6` agrega espacio interior.
- `rounded-card` aplica el radio de tarjeta configurado para esta página.
- `text-xl` cambia el tamaño de letra.
- `font-semibold` aplica peso seminegrita.

Las clases se pueden combinar para componer diseños completos:

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-3">
  ...
</div>
```

`grid` activa CSS Grid, `grid-cols-1` presenta una columna y `gap-4` separa las tarjetas.

## Diseño responsive

Tailwind funciona mobile-first: una clase sin prefijo se aplica en todos los tamaños y los prefijos agregan reglas desde un ancho mínimo:

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
  ...
</div>
```

El diseño usa una columna en móvil, dos desde `md` y tres desde `lg`. En esta página, esos breakpoints permiten adaptar navegación, tarjetas y formularios.

## Estados e interacciones

Los prefijos también permiten aplicar estilos según el estado del elemento:

```html
<a class="text-muted hover:text-accent focus-visible:outline-2" href="#about">
  Nosotros
</a>
```

`hover:` se activa al pasar el puntero y `focus-visible:` cuando el enlace recibe foco de teclado.

## Configuración de este proyecto

En la cabecera de `index.html` está el script de Tailwind CDN y un bloque `tailwind.config`. La configuración extiende el tema con los colores de Altura, la fuente Poppins y los radios `rounded-pill` y `rounded-card`.

Por ejemplo, `accent` permite usar `bg-accent` o `text-accent`; `surface` permite `bg-surface`. Para personalizar la página:

1. Agrega las clases Tailwind que necesitas en el atributo `class` de un elemento.
2. Usa una variante si hace falta, como `md:grid-cols-2` o `hover:bg-accent`.
3. Si necesitas un valor puntual, puedes usar una clase arbitraria, por ejemplo `min-h-[4.5rem]`.
4. Guarda `index.html` y recarga la página.

El CDN detecta las clases del HTML y crea sus estilos en el navegador. No edites archivos CSS compilados porque este proyecto no los utiliza.

## Carrusel automático sin JavaScript

Las opiniones avanzan con una animación CSS declarada en `tailwind.config`, dentro de `keyframes` y `animation`. La clase `animate-testimonials-scroll` activa esa animación; cada paso dura unos segundos y el ciclo vuelve al inicio usando una copia visual de las tarjetas. Las copias tienen `aria-hidden="true"` para que no se repitan en lectores de pantalla.

El carrusel se pausa al poner el puntero encima o al navegar con el teclado por sus controles. La variante `motion-reduce:animate-none` desactiva el movimiento si el sistema operativo solicita reducir animaciones. En móvil se ve una tarjeta a la vez; en escritorio se mantienen tres visibles.
