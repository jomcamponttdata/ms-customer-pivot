# ms-customer

Gestion de clientes: alta, consulta, actualizacion y perfiles VIP / PYME.

## Stack y persistencia

- **Stack:** WebFlux + RxJava 3 + R2DBC + OpenAPI generado
- **Persistencia:** PostgreSQL customer_db (tabla customers).
- **Puerto:** 8081
- **Contrato OpenAPI:** ver `src/main/resources/openapi/`

## Endpoints principales

- `POST /api/v1/customers`
- `GET /api/v1/customers`
- `GET /api/v1/customers/{id}`
- `PUT /api/v1/customers/{id}`
- `DELETE /api/v1/customers/{id}`

## Configuracion

Variables de entorno: `CUSTOMER_SERVICE_PORT, CUSTOMER_DB_PASSWORD, CUSTOMER_R2DBC_URL, CONFIG_SERVER_URL, EUREKA_SERVER_URL, KAFKA_BOOTSTRAP_SERVERS`.
Los valores por defecto de desarrollo estan en `application.yml`; la configuracion centralizada
en `config-server/src/main/resources/config/` del repositorio de infraestructura.

Trazabilidad con X-Correlation-ID. Contrato OpenAPI en src/main/resources/openapi/ms-customer.openapi.yml.

## Arranque

```powershell
.\mvnw.cmd -B -ntp clean package
.\mvnw.cmd -jar target/ms-customer-0.0.1-SNAPSHOT.jar
```

## Calidad

```powershell
.\mvnw.cmd -B -ntp checkstyle:check
.\mvnw.cmd -B -ntp verify
```

CI/CD: ver `CI-CD.md`. Instrucciones completas de la plataforma: `InstruccionesParteIII.md` en la raiz.
