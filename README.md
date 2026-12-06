# LeadFlow v2 · Automatización de captación de clientes con n8n

Flujo de n8n que recoge las solicitudes del formulario web de una clínica de estética **ficticia**, las registra limpias en Google Sheets, detecta a los contactos que ya habían escrito y avisa al negocio por correo. Si algún paso falla, envía una alerta en lugar de perder el contacto en silencio.

> Proyecto de portfolio. Probado en producción en diciembre de 2026 con datos ficticios. Es una demostración, no una solución lista para un cliente real (ver [Limitaciones](#limitaciones-conocidas)).

![Demo de LeadFlow v2: contacto nuevo y contacto recurrente](capturas/LeadFlow_v2_demo.gif)
## Capturas

**El workflow completo en n8n**
![Lienzo completo del workflow en n8n](capturas/Lienzo%20completo.png)

**Registro limpio en Google Sheets** (ID, fecha, teléfono normalizado y estado)
![Listado de leads en Google Sheets](capturas/Listado%20Google%20Sheets.png)

**Aviso al negocio cuando el contacto ya había escrito antes**
![Aviso de cliente recurrente](capturas/Aviso%20cliente%20recurrente.png)

**Alerta técnica cuando un paso falla** (con enlace a la ejecución)
![Alerta técnica por correo](capturas/Alerta%20t%C3%A9cnica.png)

## Qué problema resuelve

En una pyme, los contactos del formulario web llegan desordenados, se duplican y, cuando algo falla, nadie se entera hasta que el cliente ya se ha ido. LeadFlow v2 garantiza que cada contacto queda registrado o genera una alerta.

## Cómo funciona

```mermaid
flowchart LR
    A[Formulario web] --> B[Preparar registro<br/>ID, fecha y limpieza]
    B --> C[Buscar email<br/>en la hoja]
    C --> D{¿Email ya existe?}
    D -- no --> E[Guardar en la hoja]
    E -- ok --> F[Aviso de nuevo cliente]
    D -- sí --> G[Aviso de lead recurrente<br/>con registro original]
    E -- error --> H[Alertas: contacto no guardado<br/>a la clínica y técnica]
    F -- error --> I[Alerta: aviso nuevo no enviado]
    G -- error --> J[Alerta: aviso recurrente no enviado]
    classDef alerta fill:#fdecec,stroke:#c0392b;
    class H,I,J alerta;
```

- **Preparar registro:** genera un ID legible (`LF-AAAAMMDD-XXXXXX`), toma la fecha del envío, fija el estado en `Nuevo` y el origen en `Formulario web`, quita espacios sobrantes, pasa el email a minúsculas y normaliza el teléfono a 9 dígitos.
- **Detección de duplicados:** busca el email en la hoja. La búsqueda devuelve siempre un resultado (vacío si el email es nuevo) y solo la primera coincidencia, para que un contacto repetido genere un único aviso.
- **Gestión de errores:** cada nodo que puede fallar tiene su salida de error conectada a una alerta específica. La alerta técnica incluye el error y un enlace directo a la ejecución.

**Tecnología:** n8n Cloud · Google Sheets · Gmail.

## Problemas encontrados y cómo se resolvieron

La mayoría de los fallos fueron silenciosos: el flujo terminaba en verde mientras los datos quedaban mal.

| Problema | Causa | Solución |
| --- | --- | --- |
| Columnas que se creaban solas en la hoja | Mapeo automático: cada campo sin columna generaba una nueva | Mapeo manual columna a columna |
| Datos en la columna equivocada | `Estado` y `estado` son campos distintos | Convención única: minúsculas y guion bajo, salvo siglas (`ID`) |
| Columna fantasma `TRUE` | Una fórmula de prueba escrita en la fila de cabeceras | La fila 1 se trata como contrato con n8n |
| Ejecución que no escribía nada (88 ms) | Nodos con datos anclados reutilizaban resultados antiguos | Revisar datos anclados antes de cada prueba |
| Contacto nuevo que no seguía adelante | n8n detiene la rama cuando un nodo devuelve 0 items | *Always Output Data* |
| Dos correos para un mismo contacto | El email aparecía en 2 filas y cada item ejecuta el resto del flujo | *Return only First Matching Row* |
| «'2' is a number but was expecting a string» | Operador de texto aplicado a un número | Operador *Number → exists* sobre `row_number` |
| Riesgo de escribir filas en blanco | Tras la búsqueda, `$json` ya no es el contacto nuevo | Leer de `$('Preparar registro').first()` |
| `+34` se guardaba sin el `+` | Google Sheets lo interpreta como número | Normalizar a 9 dígitos antes de guardar |
| Ejecución fallida marcada como *Succeeded* | La salida de error da el fallo por gestionado | Las alertas son la señal de fallo y se prueban provocándolo |

## Pruebas realizadas

Cada cambio se validó con casos concretos. Al final se repitieron todos en producción, y los fallos se provocaron a propósito para comprobar que las alertas llegaban.

| Caso | Cómo se provocó | Resultado |
| --- | --- | --- |
| Contacto nuevo | Email que no está en la hoja | Fila nueva y correo de nuevo cliente |
| Contacto repetido | Mismo email dos veces | Sin fila nueva; un solo aviso de recurrente |
| Datos sucios | Espacios y mayúsculas | Guardado limpio |
| Teléfono con prefijo | `+34 600 111 222` | Guardado como `600111222` |
| Fallo al guardar | Cabecera de la hoja renombrada temporalmente | Alerta a la clínica y alerta técnica |
| Fallo de los avisos | Referencia a un nodo inexistente | Alerta específica de cada aviso |

## Limitaciones conocidas

- **Validación de entradas:** acepta teléfonos absurdos y no detecta erratas de dominio (`gamil.com`).
- **Protección de datos (RGPD):** el campo `mensaje` puede contener datos de salud, que son categoría especial, y hoy no tiene tratamiento específico.
- **Un solo canal de alerta:** si Gmail falla por completo, las alertas tampoco salen.
- **Supuestos de diseño:** un contacto por ejecución, teléfonos españoles y el email como clave de duplicados.

## Cómo usarlo

1. En n8n, crea un workflow vacío e importa `LeadFlow_v2_Duplicados_publico.json`.
2. Crea una hoja de Google Sheets con estas cabeceras en la fila 1:
   `ID | fecha_entrada | nombre | email | telefono | servicio | mensaje | estado | origen | fecha_seguimiento`
   y formatea la columna `telefono` como texto sin formato.
3. Conecta tus credenciales de Google Sheets y Gmail en cada nodo.
4. Sustituye `ID_DE_LA_HOJA`, `tu-correo@ejemplo.com` y `TU-INSTANCIA` por tus valores.
5. Prueba con la URL de pruebas del formulario antes de publicar.

## Estructura

```
├── README.md
├── LeadFlow_v2_Duplicados_publico.json
└── capturas/
    └── LeadFlow_v2_demo.gif y capturas del workflow, la hoja, los correos y las alertas.
```

## Aprendizajes clave

1. Un flujo en verde no es un flujo correcto: hay que mirar la salida real de cada nodo.
2. Predecir el resultado antes de cada prueba.
3. Diagnosticar desde el historial de ejecuciones antes de cambiar nada.
4. Una alerta que nunca se ha visto dispararse no está probada.
5. Repetir todos los casos tras cada cambio.
6. El modelo de datos va primero: ID, fecha y estado son la base de todo lo demás.
7. Lo que paga un cliente es que el sistema funcione cuando nadie lo mira.

---

**Autor:** Héctor Costa · Graduado en Finanzas y Contabilidad · Automatización de procesos con n8n e IA
