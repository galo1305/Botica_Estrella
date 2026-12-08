# Botica Estrella | Catálogo farmacéutico web

Proyecto académico de comercio electrónico que presenta un catálogo de productos farmacéuticos, búsqueda, filtros y vistas de detalle y carrito. No es una farmacia operativa.

## Stack técnico
Java 21 · Spring Boot 4.0.6 · Spring MVC · Thymeleaf · Spring Data JPA · MySQL · HTML/CSS/JavaScript · Maven.

## Funcionalidades presentes en el repositorio
- Catálogo de productos consultados mediante un servicio y repositorio JPA.
- Detalle individual de producto mediante rutas MVC.
- Filtros de búsqueda, categoría, precio, formato y marca en JavaScript.
- Vista de carrito y simulación visual del seguimiento de un pedido.

## Arquitectura
```text
Navegador → ProductosController → ProductosService → ProductosRepository → MySQL
                    ↓
              Vistas Thymeleaf
```
El backend se encuentra en `src/main/java/com/botica/`; las vistas en `src/main/resources/templates/` y los filtros JavaScript en `src/main/resources/static/js/filtroProducto.js`.

## Ejecución local
Requisitos: JDK 21, MySQL y acceso a las dependencias de Maven.
1. Clona el repositorio y prepara una base de datos local de desarrollo.
2. Define `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD` mediante variables de entorno. Prepara los datos de demostración necesarios para poblar el catálogo.
3. Ejecuta `./mvnw.cmd spring-boot:run` en Windows o `./mvnw spring-boot:run` en Linux/macOS.
4. Abre http://localhost:8080.

## Validación
- Verificar carga del catálogo y detalle de productos.
- Comprobar filtros individuales y combinados.
- Revisar navegación y seguimiento simulado.
- Ejecutar `./mvnw.cmd test` o `./mvnw test`; el proyecto incluye una clase de pruebas de contexto.

El README describe la estructura actual con backend Spring Boot. Las integraciones o funcionalidades de versiones anteriores que no se han comprobado en el código actual no se presentan como operativas. No se han ejecutado aquí las pruebas ni se ha certificado un despliegue.

## Autor
Gonzalo Correa Arenas · [GitHub](https://github.com/galo1305)
