# Input con Placeholder Flotante en Bootstrap 5

Bootstrap 5 incluye una clase especial llamada `form-floating` que permite crear inputs con un placeholder que se convierte en etiqueta flotante.

## Ejemplo básico

```html
<!-- Enlaza Bootstrap (CDN) -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

<div class="container mt-4">
  <div class="form-floating mb-3">
    <input 
      type="text" 
      class="form-control" 
      id="nombreInput" 
      placeholder="Nombre completo">
    <label for="nombreInput">Nombre completo</label>
  </div>
</div>
```

## Explicación
- 🔹 El div.form-floating es el contenedor que activa el comportamiento flotante.
- 🔹 El input debe tener un atributo placeholder, aunque su valor no se muestra (es requerido para que funcione).
- 🔹 La etiqueta <label> flota automáticamente sobre el input cuando se enfoca o tiene contenido.

## Otros ejemplos

### Input tipo email
```html
<div class="form-floating mb-3">
  <input 
    type="email" 
    class="form-control" 
    id="emailInput" 
    placeholder="name@example.com">
  <label for="emailInput">Correo electrónico</label>
</div>

```

### Input con textarea
```html
<div class="form-floating">
  <textarea 
    class="form-control" 
    placeholder="Escribe tu mensaje aquí" 
    id="mensajeInput" 
    style="height: 100px"></textarea>
  <label for="mensajeInput">Mensaje</label>
</div>
```


### Select 

```html
<div class="form-floating">
  <select class="form-select" id="paisSelect" aria-label="Selecciona tu país">
    <option selected>Selecciona un país</option>
    <option value="mx">México</option>
    <option value="ar">Argentina</option>
    <option value="co">Colombia</option>
    <option value="es">España</option>
  </select>
  <label for="paisSelect">País</label>
</div>
```
