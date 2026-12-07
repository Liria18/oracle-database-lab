He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E033

## Entrada 1
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
[AVISO] el banco U8 aún no existe: lo crea  caso8 --preparar  (unos 20 s)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte A, A.2 y A.3
- **Propósito (para qué lo necesitaba):** saber si el AVISO de instalar.sh era un error antes de seguir
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el aviso solo dice que el esquema U8 todavía no existe; no es un fallo, lo crea caso8 --preparar con 10 000 cuentas y 200 000 movimientos y deja el undo en UNDOTBS1
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica

## Entrada 2
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
FALLO la carga sigue fallando: ORA-30036
FALLO el undo de la PDB puede crecer (AUTOEXTENSIBLE): hay '0', se esperaba '1'
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** las sentencias de docs/bitacora/lab8/evidencia/incidentes/*_INC-807_arreglo.txt y *_INC-805_arreglo.txt
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-807 e INC-805
- **Propósito (para qué lo necesitaba):** escribir el arreglo después de diagnosticar con t8 locks, t8 bloqueos y t8 undo
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** en INC-807 busco en V$SESSION la sesión de cobro del módulo INC-807, compruebo que está INACTIVE, la termino con KILL SESSION y amplío ESTADO a VARCHAR2(15) con DDL_LOCK_TIMEOUT = 60 para que el ALTER espere en vez de fallar; en INC-805 busco el datafile de UNDO_L8 en DBA_DATA_FILES, lo paso de 10 MB a 200 MB y le pongo AUTOEXTEND hasta 2 GB para que la carga de 200 000 filas quepa en una sola transacción
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/*_INC-807_arreglo.txt, *_INC-805_arreglo.txt y los *_verificar.txt en OK
