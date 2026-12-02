# BioStock Manager – API REST (Spring Boot)

API del dashboard de restaurante. Java 17+, Spring Boot 4.1.x, Spring Data JPA, MySQL. Dependencias: Lombok, MySQL Driver, DevTools, Spring Data JPA, Spring Web, Validation.

## Ejecutar (Spring Tools / Eclipse)
1. `File > Import > Maven > Existing Maven Projects` y elige la carpeta `biostock-api`.
2. Espera a que Maven descargue las dependencias (necesita internet la primera vez).
3. Clic derecho en el proyecto > `Run As > Spring Boot App` (clase `BiostockApiApplication`).
4. Debe aparecer `Started BiostockApiApplication` en la consola. La API queda en http://localhost:8080

Por terminal (con Maven instalado): `mvn spring-boot:run`.

## Base de datos (MySQL)
1. Ten MySQL encendido (MySQL Server, XAMPP o Workbench) en el puerto 3306.
2. Abre `src/main/resources/application.properties` y pon TU usuario y contraseña de MySQL
   (`spring.datasource.username` / `spring.datasource.password`).
3. No necesitas crear la base: se crea sola (`biostock`) y las tablas también.
Los datos de ejemplo se cargan solo la primera vez (si la tabla de productos está vacía).
Para empezar de cero: `DROP DATABASE biostock;` y vuelve a ejecutar.

## Frontend
El frontend (HTML + CSS + JS) está en `src/main/resources/static` y lo sirve la misma aplicación.
Con la app corriendo, abre **http://localhost:8080** en el navegador. No necesita Node ni configuración extra.

## Inicio de sesión
Al abrir http://localhost:8080 aparece el login. Usuario de prueba: `admin` / `Biostock2026!`
(también `juan.v`, `maria.c`, `luis.c`, `ana.p`; `victor.d` está inactivo).
- **Crear cuenta:** el primer usuario de una base vacía es administrador. Las demás cuentas quedan inactivas hasta que un
  administrador las active en Administrador > Usuarios.
- **Recuperar contraseña:** no se envían correos; el enlace aparece en la consola del servidor (Eclipse).
- **Roles:** Administrador/Gerente todo; Supervisor todo menos Administrador; Cajero Inicio, Ventas y Domicilios;
  Cocina solo Cocina; Mesero Restaurante y Ventas. El servidor responde 401 sin sesión y 403 sin permiso.

## Probar la API
```bash
# Primero inicia sesión y usa el token en las demás llamadas:
curl -X POST localhost:8080/api/auth/login -H "Content-Type: application/json" -d '{"username":"admin","password":"Biostock2026!"}'
# luego agrega a cada curl:  -H "Authorization: Bearer TU_TOKEN"
curl http://localhost:8080/api/dashboard/summary
curl "http://localhost:8080/api/sales?type=DELIVERY&page=0&size=5"
curl http://localhost:8080/api/kitchen/orders
curl -X PATCH http://localhost:8080/api/sales/9/status -H "Content-Type: application/json" -d '{"status":"READY"}'
curl -X POST http://localhost:8080/api/sales -H "Content-Type: application/json" \
  -d '{"type":"RESTAURANT","tableId":5,"paymentMethod":"CASH","items":[{"productId":1,"quantity":2},{"productId":2,"quantity":1,"note":"Grande"}]}'
curl -X POST http://localhost:8080/api/sales/19/payment -H "Content-Type: application/json" \
  -d '{"method":"CASH","receivedAmount":100000}'
```
Usuarios de demo (contraseña `Biostock2026!`): admin, juan.v, maria.c, luis.c, ana.p, victor.d.
