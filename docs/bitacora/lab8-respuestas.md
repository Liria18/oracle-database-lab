# Laboratorio 8 · Respuestas · E033

Todas las evidencias están en `docs/bitacora/lab8/evidencia/` (`casos/` e `incidentes/`).

## Parte B · C01 · La sesión bloqueadora
1. Bloqueaba la sesión 177 (SERIAL# 54693, ACTION pantalla-ana), en estado INACTIVE desde hacía 14 s (LAST_CALL_ET), y su última sentencia fue el `UPDATE cuenta SET saldo = saldo - 10` de Ana. Esperaban 3 sesiones (63, 64 y 182, las tres transferencias) en `enq: TX - row lock contention`, con BLOCKING_SESSION = 177 y entre 9 y 11 s de espera. En V$LOCK la 177 tenía el TX en X(6) con BLOCK = 1 y las otras tres lo pedían en X(6). La fila era la cuenta 1 (Ana) (`20261207T171552Z_C01_diagnosticar.txt`).
2. Subir el aislamiento no sirve porque el problema no es de lectura: es una transacción abierta que retiene la fila, y en cualquier nivel un escritor espera a otro escritor. Reiniciar la base tampoco, porque deshace el trabajo de todos para arreglar una sola sesión. Lo correcto fue un KILL solo de la 177 (`'177,54693'`): las tres transferencias confirmaron y el saldo quedó en 1015 (1000 + 3 × 5; el −10 de Ana se deshizo). MAX_IDLE_BLOCKER_TIME (26ai, en minutos) termina sola a una sesión INACTIVE que bloquea a otras; puse 5 minutos (`20261207T171555Z_C01_solucionar.txt` y `20261207T171556Z_C01_validar.txt`).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Del grafo de la traza (`20261207T171605Z_C02_diagnosticar.txt`):
   - `TX-00010008-000002EF-CE1992F3-00000000  37  230  X  5457  100  63  X  35297`
   - `TX-00030015-0000034B-CE1992F3-00000000  100  63  X  35297  37  230  X  5457`
   La sesión 230 tenía en X la fila de la primera transferencia (la 201) y esperaba la de la 202; la sesión 63 tenía la 202 y esperaba la 201. Cada una tenía lo que la otra pedía: un ciclo.
2. Oracle deshizo solo la sentencia de la víctima (L1, 201 → 202), que recibió ORA-00060; su transacción seguía abierta y fue el manejador el que hizo ROLLBACK. L2 terminó OK: saldos 1020 / 980, la suma siguió en 2000 pero faltaba una transferencia (`20261207T171603Z_C02_entender.txt`). Con el procedimiento corregido las dos filas se bloquean antes, ordenadas por id (`ORDER BY id_cuenta FOR UPDATE`): las dos sesiones piden primero la 201, así que la segunda espera en cola y nunca hay ciclo. Resultado: 0 ORA-00060 y saldos 1010 / 990 (`20261207T171610Z_C02_validar.txt`).

## Parte B · C03 · La clave ajena sin índice
1. El DELETE de la cuenta 10003 (sesión 162, bajas) esperaba en `enq: TX - row lock contention` a la sesión 210 (cafetería, INACTIVE), con REQUEST = S(4) sobre su TX, y ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, una tabla donde el DELETE no toca ninguna fila. La consulta de FK sin índice mostró FK_MOV_CUENTA (MOVIMIENTO.ID_CUENTA → PK_CUENTA) (`20261207T171621Z_C03_diagnosticar.txt`).
2. Antes del índice el DELETE se quedaba esperando sin terminar mientras la cafetería no confirmara: 3 s en entender y seguía en espera (`20261207T171619Z_C03_entender.txt`). Después del índice terminó en 0,00 s con el INSERT aún abierto (`20261207T171631Z_C03_validar.txt`). El índice se creó en 0,55 s con ONLINE (`20261207T171624Z_C03_solucionar.txt`), para no bloquear el DML de la aplicación mientras se construía.

## Parte B · C04 · La actualización perdida
1. Saldo esperado 1300 y obtenido 1100 en la cuenta 400, sin errores ni esperas (`20261207T171635Z_C04_entender.txt`). La secuencia:
   - I1 lee 1000 · I2 lee 1000 · I3 lee 1000 (sin FOR UPDATE, cada uno espera 1 s de antifraude)
   - I1 escribe 1000 + 100 = 1100 y confirma
   - I2 escribe 1000 + 100 = 1100 y confirma (pisa a I1)
   - I3 escribe 1000 + 100 = 1100 y confirma (pisa a I2)
   ORA_ROWSCN = 11571006 marca el último cambio que «ganó» (`20261207T171635Z_C04_diagnosticar.txt`).
2. `SELECT ... FOR UPDATE` (pesimista): siempre correcto, pero los ingresos a la misma cuenta se serializan; en mi validar tardaron unos 3 s y el saldo quedó en 1300 (`20261207T171640Z_C04_validar.txt`). `UPDATE saldo = saldo + x` (atómico): sin lectura previa ni esperas largas, pero solo vale si no hay que decidir nada con el valor leído. Control optimista con versión: nadie espera, pero si otro cambió la fila el UPDATE afecta a 0 filas y la aplicación tiene que reintentar.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. La tenía la sesión 210, MODULE L8-C09 y ACTION cobros, INACTIVE desde hacía 3 s, con PAGO_PENDIENTE en LOCKED_MODE RX(3). DDL_LOCK_TIMEOUT valía 0, así que el ALTER TABLE no esperó ni un segundo y dio ORA-00054 (`20261207T171647Z_C09_diagnosticar.txt` y `20261207T171646Z_C09_entender.txt`).
2. Con SKIP LOCKED el segundo cobrador cogió los pagos 3, 4, 5 y 6, saltándose el 1 y el 2 que estaban reservados. El ALTER TABLE con DDL_LOCK_TIMEOUT = 60 esperó 5,06 s, hasta que terminó el cobro, y amplió ESTADO a VARCHAR2(12) (`20261207T171654Z_C09_solucionar.txt`). NOWAIT falla al instante si la fila está ocupada; WAIT n espera como máximo n segundos y después falla; SKIP LOCKED no falla ni espera: devuelve solo las filas libres.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Antes del arreglo el pago fallaba por la comisión (ORA-02290) y los saldos se quedaban en 1000 / 1000 / 0 (`20261207T171517Z_C13_entender.txt`). Después: 501 = 900, 502 = 1100, 503 = 0 y una comisión pendiente (id 7, COMISION, 2 €) (`20261207T171534Z_C13_validar.txt` y `_C13_observar.txt`). ROLLBACK TO SAVEPOINT deshace solo lo posterior al savepoint y deja lo anterior; la transacción sigue abierta porque no hay COMMIT ni ROLLBACK completo: tras el ROLLBACK TO, 501 seguía en 900 y DBMS_TRANSACTION daba la transacción 4.4.1432 activa (`20261207T171532Z_C13_diagnosticar.txt`).
2. S2 (sesión 63) ya estaba en cola esperando la transacción de S1 (177), no la fila; ROLLBACK TO suelta el bloqueo de la 502, pero quien ya esperaba sigue esperando a que la transacción termine. S3 llegó después y tomó la 502 con NOWAIT al instante. La tabla CUENTA estaba en TM RX(3) por el UPDATE de S1: SHARE (4) choca con RX y dio ORA-00054; ROW SHARE (2) convive con RX y se obtuvo (`20261207T171532Z_C13_diagnosticar.txt`).

## Parte B · C14 · Lectura consistente del cuadre
1. READ COMMITTED: DIFERENCIA = 500 (`20261207T171659Z_C14_entender.txt`). SERIALIZABLE: DIFERENCIA = 0 (`20261207T171703Z_C14_diagnosticar.txt`). READ ONLY: DIFERENCIA = 0 y el ingreso quedó confirmado (cuenta 1 = 1500) (`20261207T171707Z_C14_validar.txt`). Cada SELECT es consistente consigo mismo, pero en READ COMMITTED cada sentencia ve lo confirmado al empezar ella; la segunda suma ya vio el ingreso. SERIALIZABLE y READ ONLY dan una sola foto para toda la transacción.
2. ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction (`20261207T171703Z_C14_diagnosticar.txt`). El precio de alargarla es que toda la foto se reconstruye con undo: cuanto más dure, más undo de otros necesita, y si se reutiliza antes de terminar el informe falla con ORA-01555, como en C05.

## Parte C · C05 · ORA-01555
1. Undo UNDO_L8 de 10 MB, AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900 s (`20261207T171751Z_C05_provocar.txt`). El informe falló a los 20,4 s (Elapsed 20,13 s) tras leer 1 fila, mientras los lotes terminaban en 1,14 s (`20261207T171812Z_C05_entender.txt`). En V$UNDOSTAT, franja 17:11–17:18: UNDOBLKS 7766, SSOLDERRCNT 1 (el ORA-01555) y MAXQUERYLEN 0, porque la consulta falló y no llegó a registrarse como terminada. Casi todo el undo estaba UNEXPIRED (9 MB) y el alert log registró el ORA-01555 sobre `_SYSSMU12_3650867861$` (`20261207T171812Z_C05_diagnosticar.txt`). Con 200 MB autoextensibles y retención de 1800 s: INFORME OK con 200 000 filas (`20261207T171835Z_C05_validar.txt`).
2. Lo sufre el lector (el informe) y lo provocan los escritores (los lotes), que confirmaban cada 1000 filas y dejaban su undo reutilizable en un tablespace sin sitio. RETENTION GUARANTEE no es gratis porque prohíbe reutilizar undo UNEXPIRED: protege al lector, pero si no hay espacio el que falla es el escritor con ORA-30036.

## Parte C · C06 · ORA-30036
1. La carga necesitó 5651 bloques de undo (USED_UBLK), 44,1 MB (`20261207T171843Z_C06_validar.txt`). Cuando falló, el undo era UNDO_L8 de 10 MB fijo, con 8,4 MB UNEXPIRED y 0,6 MB EXPIRED, y V$UNDOSTAT contó 1 error en NOSPACEERRCNT (`20261207T171839Z_C06_diagnosticar.txt`). Falló en 0,82 s con ORA-30036 sobre UNDO_L8 (`20261207T171839Z_C06_entender.txt`).
2. Partirla en lotes con COMMIT rompe la atomicidad: si falla a mitad, quedan filas cambiadas y otras no, y hay que programar cómo reanudar. Además, cada COMMIT libera undo antes y traslada el riesgo a los lectores (ORA-01555). Lo aceptaría solo si la carga es reanudable (marca de hasta dónde llegó) y nadie necesita ver el cambio entero de golpe.

## Parte C · C12 · Recuperación de la instancia
1. Tras la caída y el STARTUP, la cuenta 1 tenía 1111 (confirmada antes del ABORT) y la cuenta 2 tenía 1000 (su 2222 no estaba confirmado y se deshizo) (`20261207T171859Z_C12_validar.txt`). La 1 sobrevive porque su redo se escribió en el COMMIT; la 2 se rehízo y después se deshizo con el undo. Líneas del alert log (`20261207T171858Z_C12_solucionar.txt`):
   - `17:18:53 Started redo application at`
   - `17:18:54 Completed redo application of 101.23MB`
   - `17:18:54 Completed crash recovery at`
2. El roll forward aplica todo el redo en línea, también lo no confirmado, hasta dejar los ficheros como estaban en el momento de la caída. Después se abre la base y el rollback usa el undo para deshacer lo que no tenía COMMIT (la cuenta 2). No hubo que restaurar nada porque ningún fichero se perdió: SHUTDOWN ABORT solo mata la instancia, y la recuperación de la instancia es automática con STARTUP (`20261207T171851Z_C12_diagnosticar.txt`: Shutting down Oracle instance (abort), 0 procesos PMON).

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado: 12575271, con 20 movimientos de la cuenta 77 (`20261207T171903Z_C15_provocar.txt`). Después del DELETE confirmado: 0. Con AS OF SCN 12575271: 20, y se recuperaron 20 filas con INSERT ... SELECT ... AS OF SCN (`20261207T171905Z_C15_diagnosticar.txt` y `20261207T171906Z_C15_solucionar.txt`). Habría podido recuperarlas mientras su undo existiera: unos 15 minutos con UNDO_RETENTION = 900 y NOGUARANTEE, o menos si el espacio se hubiera necesitado; después, ORA-01555.
2. Redo de cargar 20 000 filas en la tabla temporal: 124 776 bytes con TEMP_UNDO_ENABLED = FALSE y 280 bytes con TRUE. Al cambiar UNDO_TABLESPACE a UNDO_L8B, los 10 segmentos de UNDOTBS1 pasaron a OFFLINE y los 10 de UNDO_L8B a ONLINE (`20261207T171905Z_C15_diagnosticar.txt`).

## Parte D · Incidente 1 · INC-807
- **Síntoma (con números):** el script de mantenimiento /tmp/t8/mantenimiento_807.sql tenía que ampliar PAGO_PENDIENTE.ESTADO a VARCHAR2(15) y fallaba con ORA-00054. La verificación inicial daba ESTADO = 10 y 1 sesión con PAGO_PENDIENTE bloqueada (`20261207T172617Z_INC-807_verificar.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado C (ORA-00054): `t8 locks PAGO_PENDIENTE` y `t8 bloqueos`, y V$SESSION. La sesión 62 (MODULE INC-807, ACTION cobro) tenía la tabla en RX y estaba INACTIVE desde hacía 12 s, con la transacción abierta y sin hacer nada (`20261207T172627Z_INC-807_arreglo.txt`).
- **Causa raíz:** un proceso de cobro abandonado dejó una fila de PAGO_PENDIENTE bloqueada, y el script de mantenimiento lanza el DDL con DDL_LOCK_TIMEOUT = 0, así que falla al instante en vez de esperar.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM KILL SESSION '62,21113' IMMEDIATE`, solo sobre la sesión de cobro INACTIVE; `ALTER SESSION SET ddl_lock_timeout = 60`; `ALTER TABLE u8.pago_pendiente MODIFY (estado VARCHAR2(15))`. Corté la sesión porque estaba abandonada (esperar no iba a servir), y el timeout hace que el DDL espere a transacciones cortas en vez de fallar. El ALTER TABLE dejó INVALID el procedimiento L8_PAGAR, que depende de PAGO_PENDIENTE; lo recompilé con `DBMS_UTILITY.COMPILE_SCHEMA('U8', compile_all => FALSE)` y quedaron 0 inválidos (`*_INC-807_recompilar.txt`).
- **Verificación (archivo de evidencia con todo OK):** `20261207T172629Z_INC-807_verificar.txt`: ESTADO = 15 y 0 sesiones con PAGO_PENDIENTE bloqueada.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** el script de mantenimiento con `DDL_LOCK_TIMEOUT` (por ejemplo, 60 s) y MAX_IDLE_BLOCKER_TIME para cortar bloqueadores inactivos. El precio es que el mantenimiento puede tardar hasta ese minuto, y que un usuario que deja una transacción abierta pierde su trabajo al cortarlo.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** la carga masiva (`UPDATE movimiento SET relleno = REVERSE(relleno)` de 200 000 filas en una transacción) fallaba con ORA-30036 y el undo no podía crecer (AUTOEXTENSIBLE = 0) (`20261207T172813Z_INC-805_verificar.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado F (el escritor): `t8 undo` mostró la PDB usando UNDO_L8 de 10 MB, AUT = NO, con 8,4 MB UNEXPIRED y 0,6 MB EXPIRED; DBA_DATA_FILES dio el fichero `/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf` de 10 MB (`20261207T172819Z_INC-805_arreglo.txt`). En C06 medí que esta carga necesita unos 44,1 MB de undo (5651 bloques).
- **Causa raíz:** el undo de la PDB se cambió a un tablespace de 10 MB sin autoextensión, más pequeño que la transacción más grande de la aplicación.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' RESIZE 200M` y `... AUTOEXTEND ON NEXT 50M MAXSIZE 2G`. Amplié el undo en vez de partir la carga para mantener su atomicidad: o se aplica entera o no se aplica nada.
- **Verificación (archivo de evidencia con todo OK):** `20261207T172823Z_INC-805_verificar.txt`: la carga cabe y el undo es AUTOEXTENSIBLE (200 MB, máximo 2048 MB).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** dimensionar el undo con la transacción más grande medida en pruebas (V$TRANSACTION.USED_UBLK) y con margen, y no cambiar UNDO_TABLESPACE sin revisión. Además, el fichero se creó en `dbs/`, fuera del volumen de datos: hay que crearlo en `/opt/oracle/oradata` para que lo cubra la copia. El precio es más disco reservado para undo.

## Parte E · Reflexión
1. El que más se parece a algo real es C01: una pantalla que abre una transacción y el usuario se va sin confirmar, y detrás todo se queda colgado sin un solo error. Antes habría pensado en reiniciar; ahora haría los cinco pasos (quién espera, a quién, qué recurso, qué fila y desde cuándo), cortaría solo la sesión abandonada con SID y SERIAL#, y cambiaría la aplicación para no tener transacciones abiertas mientras el usuario piensa.
2. No he hecho casos sin ★.
