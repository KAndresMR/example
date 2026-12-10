# Example - Angular + Web Service Jakarta EE

Proyecto académico (UPS) que integra un frontend en Angular con un backend REST en Jakarta EE (EJB, JPA, JAX-RS y JSF) desplegable en WildFly con base de datos PostgreSQL.

## Tecnologías

- Frontend: Angular 18 (`^18.0.0`), Angular SSR (`^18.0.2`), Express `^4.18.2`, TypeScript `~5.4.2`
- Backend: Jakarta EE (EJB, JPA/Hibernate, JAX-RS, JSF), WildFly BOM `32.0.1.Final`, Java 11, Maven (`war`)
- Base de datos: PostgreSQL (datasource JTA `java:jboss/datasources/ejemploDS`)

## Estructura

- `src/app/`: aplicación Angular con `UserService` conectado a `http://localhost:8080/ejemplo/api/usuarios`.
- `server.ts`: servidor Express para renderizado SSR del frontend.
- `ejemplo/src/main/java/ec/edu/ups/ejemplo/`:
  - `model/Usuario.java` y `dao/UsuarioDao.java`: entidad JPA (`Users`) y acceso a datos.
  - `bussiness/GestionUsuario.java`: lógica de negocio EJB.
  - `services/`: endpoints REST (`/api/usuarios`), `CORSFilter`, `PathBase` y `Respuesta`.
- `ejemplo/src/main/resources/META-INF/persistence.xml`: unidad de persistencia JPA.

## Cómo ejecutarlo

Backend (requiere WildFly y datasource `java:jboss/datasources/ejemploDS` configurado):

```bash
cd ejemplo
mvn clean package
```

Desplegar el archivo `.war` generado en WildFly.

Frontend:

```bash
npm install
npm start
```

Disponible en `http://localhost:4200/`.

## Estado / notas

Práctica académica sin mantenimiento. El repositorio contiene la carpeta `ejemplo/Users/andresmorocho/eclipse-workspace/ejemplo/target/` versionada en Git, la cual debería ignorarse.
