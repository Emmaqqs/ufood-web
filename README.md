# UFood

Un pedido en el campus se ve distinto desde cada lado del mostrador. El estudiante quiere saber qué puede pedir y cuándo llegará. Quien atiende necesita separar las solicitudes nuevas de las entregas que ya aceptó.

UFood es un proyecto académico hecho con Vue. Las dos vistas se pueden explorar en un solo navegador.

## Una prueba con dos pestañas

Con Python 3, inicia un servidor desde la raíz del proyecto. Necesitas conexión para cargar las bibliotecas de la interfaz.

```sh
python -m http.server 8080 --bind 127.0.0.1
```

1. Abre el [acceso de demostración](http://127.0.0.1:8080/login.html) con datos ficticios. En la [vista del estudiante](http://127.0.0.1:8080/index.html), elige una oferta y genera un pedido.
2. Abre la [vista de socios](http://127.0.0.1:8080/socios.html) en otra pestaña del mismo navegador. Busca el pedido pendiente, acéptalo y revisa las entregas activas.
3. Marca la entrega como completada y observa cómo se actualiza el resumen de actividad del socio.

## Cómo se comunican las vistas

[El estudiante](index.html) guarda los pedidos en `ufood_orders`. [El socio](socios.html) lee esa colección, asigna el pedido al aceptarlo y registra la entrega. Los productos publicados se guardan en `ufood_products`. Ambas páginas usan `localStorage`, por eso conviene abrirlas en el mismo navegador, con la misma dirección y puerto.

El avance que ve el estudiante está animado con temporizadores. Para comprobar qué pasos realizó el socio, revisa la lista de pedidos. La demo funciona sin servidor de pedidos ni seguimiento GPS.

<details>
<summary>English overview</summary>

Open the student and partner views in two tabs to follow a campus food order from request to delivery. Both views use the same browser storage. The student progress animation runs on a timer, while the partner view records acceptance and completion separately.

</details>
