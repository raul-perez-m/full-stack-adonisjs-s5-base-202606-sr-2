# Auditoria del proyecto

## READMEs

**Estado: Parcial o pobre**

Falta un readme para el frontend donde haya una explicación general del proyecto.

El README principal aunque tiene los pasos a seguir para arrancar la aplicación, no cubre los casos en los que falla. Por ejemplo, en mi caso he tenido problemas al inicializar la base de datos con el comando npm run migration:run, error que seguramente haya pasado mas veces y no este documentado.

El README del backend esta incompleto, faltan algunos comandos del package.json y la información sobre el proyecto es incompleta, se podrían mejorar la parte de las convenciones.

No existe README de frontend.


## Descripción de la arquitectura general

**Estado: Inexistente**

No existe ningún documento de arquitectura general, que explique de alguna forma que componentes forman parte del sistema y sus relaciones.


## Documentación de la API o de los endpoints

**Estado: Inexistente**

No existe documentación explicita de la API como podría ser un Swagger. Lo que hace la integración bastante difícil.

## Docstrings y comentarios significativos en código (TSDoc/JSDoc)

**Estado: Parcial o pobre**

Los endpoints tienen algunos JSDoc pero son bastante incompletos, aportando solo una pequeña descripción de lo que hace el endpoint, pero no que recibe, que devuelve, etc.

## Decisiones técnicas registradas.

**Estado: Inexistente**

No existe ningún ADR, ni ningún otro documento donde se definan las decisiones de arquitectura.


## Guía operacional.

**Estado: Inexistente**

No existe ninguna guía operacional, no existen instrucciones de como desplegar el producto o algún tipo de documentación para troubleshooting. En este caso esto se puede deber a que todavía no se ha desplegado esta aplicación.

## Convenciones de código del proyecto

**Estado: Parcial**

En este caso el CLAUDE.md esta bastante bien estructurado, incluyendo la mayoría de información necesaria.Pero le falta información sobre como nombrar las cosas en el backend y toda la información sobre estructura, patrones y nombres para el frontend. 


## Especificación OpenSpec y su trazabilidad con el código

**Estado: Parcial** 

La especificación esta incompleta, hay un endpoint que se nombra en la spec que existe un endpoint `GET /api/v1/users/active`, pero en el código no esta implementado.

# Cierre

## Top 3 carencias que más duelen:
1. Tener la spec desactualizada, es importante que los cambios se hagan y se mantengan con las specs.
2. La falta de la guia operacional, para tener una idea centralizada de como operar el proyecto, desplegarlo y solucionar errores comunes.
3. La falta de un documento donde describa la arquitectura general de la aplicación.


## Top 3 cosas que ya están bien:
1. El Readme del backend
2. Archivo CLAUDE.md, aunque necesitaría actualizarse, se podría vivir con el asi.
3. El readme general.



## Exploración de tres formatos de documentación

- **Diagrama C4**: Sirve para ver de un vistazo los distintos niveles de zoom del sistema (Context → Container → Component → Code) y las relaciones entre ellos. 
- **ADR**: Sirven para ver de un vistazo las decisiones técnicas tomadas y de un vistazo, el contexto en el que se tomaron y que alternativas se descartan.
- **OpenAPI**: Sirve para ver de un vistazo todos los contratos de una API, en un formato legible para otros sistemas.