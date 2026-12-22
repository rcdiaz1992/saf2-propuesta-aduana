# Propuesta SAF 2.0 · Aduana Nacional

Presentación en dos partes: el sistema y la aplicación. La arquitectura queda en piezas cortas: Angular, NestJS, Oracle, Carbone y la app.

## Presentación principal

Abra `SAF2-Propuesta-Aduana.html` en el navegador. Use **Anterior**, **Siguiente** o las flechas del teclado. Los enlaces están en la última diapositiva. Desde cada pantalla se puede volver al inicio de la presentación.

## Sistema

- `pantallas/saf-real.html`: pantallas capturadas en el sistema actual
- `pantallas/mesa.html`: mesa web con registro, transferencias, firmas y reporte por usuario
- `pantallas/migracion.html`: plan de migración de la información actual
- `pantallas/tablas.html`: qué tablas cambian en la nueva versión

## Aplicación

- `pantallas/app.html`: ingreso con usuario y clave. Después se busca, se arman actas, se traspasa, se reporta y se firma. Cada pantalla pide un token

Las pantallas del sistema actual son capturas del SAF vigente. El registro nuevo separa identidad, compra, custodia y confirmación. En la aplicación, cada pantalla pide un token para confirmar. La custodia cambia cuando el acta queda firmada.
