# UD01 · Práctica de Recuperación RA1

## Centros Deportivos Alborán

| | |
|---|---|
| **Ciclo formativo** | 1º Desarrollo de Aplicaciones Web (DAW) |
| **Módulo profesional** | 0484 · Bases de Datos |
| **Unidad didáctica** | UD1 · Conceptos básicos · Sistemas de almacenamiento y SGBD |
| **Resultado de aprendizaje** | RA1. Reconoce los elementos de las bases de datos, analizando sus funciones y valorando la utilidad de los sistemas gestores. |
| **Criterios de evaluación** | RA1.a · RA1.b · RA1.c · RA1.d · RA1.e · RA1.f · RA1.g |
| **Instrumento** | RA1_REC01 (Prueba de recuperación) |
| **Modalidad** | Individual |
| **Duración** | 90 minutos |
| **Calificación** | Sobre 10 puntos |

---

## 1. Instrucciones

1. Dispones de **90 minutos** para completar la prueba.
2. Puedes consultar los materiales didácticos y apuntes oficiales de la unidad disponibles en el aula.
3. **No se puntúan las definiciones teóricas genéricas copiadas.** Responde con tus propias palabras y **aplicando siempre la justificación al caso concreto** de Centros Deportivos Alborán, apoyándote en los datos específicos del enunciado (socios, pistas, cuotas, incidencias).
4. Las respuestas deben ser **claras, breves y fundamentadas**.
5. Para la entrega de esta práctica, crea un repositorio en Github con el siguiente nombre: 1DAW-BBDD-XXX-UD01-REC-P01, donde XXX son las siglas de tu nombre y apellido. Responde en este mismo documento, respetando la numeración, y entrégalo con el nombre `Apellido1_Apellido2_Nombre_RA1`.

---

## 2. Descripción del caso

**Centros Deportivos Alborán** gestiona dos complejos deportivos, uno en **Algeciras** y otro en **La Línea de la Concepción**, con una masa social conjunta de unos 1.200 socios y seis entrenadores e instructores especializados. Cada sede almacena y gestiona su información de forma aislada mediante **sistemas de ficheros** en el ordenador de recepción: la sede de Algeciras utiliza ficheros de texto estructurado y La Línea utiliza hojas de cálculo con columnas en distinto orden.

A continuación se muestran extractos de los ficheros de ambas sedes:

**Fichero `SOCIOS` · Sede Algeciras**

| Nº_SOCIO | DNI | NOMBRE | TELÉFONO | DIRECCIÓN | CUENTA_IBAN |
|---|---|---|---|---|---|
| ALG-201 | 31222333C | Laura Benítez | 644111222 | C/ Sevilla, 12 | ES40 **** 1234 |
| ALG-202 | 31444555D | Marcos Rivas | 644333444 | Av. Fuerzas Armadas, 8 | ES88 **** 5678 |

**Fichero `SOCIOS` · Sede La Línea**

| Nº_SOCIO | DNI | NOMBRE | TELÉFONO | DIRECCIÓN | CUENTA_IBAN |
|---|---|---|---|---|---|
| LIN-080 | 31222333C | Laura Benítez | 677888999 | C/ Sevilla, 12 | ES40 **** 1234 |

**Fichero `RESERVAS` · Sede Algeciras**

| Nº_SOCIO | NOMBRE_SOCIO | PISTA | DEPORTE | FECHA Y HORA | MONITOR | TIPO_SESION | TARIFA |
|---|---|---|---|---|---|---|---|
| ALG-201 | Laura Benítez | Pista Azul | Pádel | 14/11 18:00 | Carlos Vera | Entrenamiento | 20 € |
| ALG-201 | Laura Benítez | Sala 1 | Fitness | 14/11 19:30 | Elena Gil | Clase dirigida | 12 € |
| ALG-202 | Marcos Rivas | Pista Azul | Pádel | 15/11 10:00 | Carlos Vera | Entrenamiento | 15 € |
| ALG-201 | Laura Benítez | Pista Azul | Pádel | 18/11 18:00 | Elena Gil | Clase dirigida | 12 € |
| ALG-999 | — | Pista Roja | Tenis | 16/11 11:00 | Elena Gil | Alquiler libre | 15 € |

### Incidencias detectadas en la gestión

| Nº | Incidencia |
|---|---|
| **I1** | Laura Benítez comunicó un cambio de número de teléfono en la recepción de La Línea. La sede de Algeciras intentó contactarla urgentemente para avisar de la cancelación de su clase de fitness y no pudo localizarla al tener registrado el número antiguo. |
| **I2** | El recepcionista presencial de Algeciras y una auxiliar mediante llamada telefónica reservaron **en el mismo instante** la Pista Azul para el día 17/11 a las 19:00 a dos socios diferentes. |
| **I3** | La dirección deportiva solicitó un informe unificado de socios que no han renovado su abono en ambas sedes. El informático de la empresa necesita **escribir un programa nuevo desde cero** y convertir los ficheros previamente para poder cruzar los datos. |
| **I4** | Un monitor en prácticas accede al ordenador de recepción para consultar el horario de clases y **puede visualizar las cuentas bancarias (IBAN)** de todos los socios. |
| **I5** | En el fichero `RESERVAS` aparece registrada una reserva asignada al socio **ALG-999**, pero dicho identificador no existe en el fichero `SOCIOS`. |
| **I6** | La misma sesión de entrenamiento de pádel con el monitor Carlos Vera en la Pista Azul figura con dos tarifas distintas en fechas próximas (20 € y 15 €), sin justificación de tarifa especial. |

### Plan de modernización

La empresa deportiva ha planificado las siguientes actuaciones:
1. **Sustituir el almacenamiento en ficheros por un Sistema Gestor de Bases de Datos Relacional (SGBD).**
2. **Abrir un tercer centro deportivo en Tarifa** e integrar la gestión de los tres centros.
3. Desarrollar un **portal web y app móvil** para que los socios reserven pistas y clases online.
4. Explotar el histórico de reservas para planificar los horarios de mayor demanda.

En el proyecto intervienen:
- **La directora de operaciones** (define los requerimientos de información de la empresa).
- **Un administrador de bases de datos (DBA)** contratado para diseñar e implantar el SGBD.
- **Un equipo de desarrollo web** que programa las aplicaciones y consultas.
- **El personal de recepción y monitores** (usuarios que gestionan reservas y asistencias).
- **Los socios deportistas** (usuarios finales que reservan desde la web).

---

## 3. Actividades

### Actividad 1. Análisis del sistema de ficheros · RA1.a (1,8 puntos)

**1.1.** (1,5 p) Completa la siguiente tabla. Identifica el problema intrínseco de los sistemas de almacenamiento basados en ficheros que causa cada incidencia y cita los **datos concretos** del enunciado que evidencian su presencia.

| Incidencia | Problema de los sistemas de ficheros | Datos del caso que lo demuestran |
|---|---|---|
| I1 | Redundancia e inconsistencia |Laura informa de un cambio de teléfono que no ha sido efectuado |
| I2 |Concurrencia |Diferentes personas de diferentes centros han resevado a una misma hora el mismo producto a dos clientes diferentes|
| I3 |Acceso difícil + aislamiento|Una consulta no prevista ha generado un error fatal y el informático ha tenido que rehacer el programa desde cero |
| I4 |Seguridad|Un personal no cualificado ve datos no correspondientes a su posición en el ordenador de recpción|
| I5 |Integridad |Se ha creado una reserva que no se debería haber creado debido debido a inexistencia |
| I6 | Redundancia e inconsistencia|Una misma sesión de entrenamiento sale con preccios diferentes de forma incongruente |

**1.2.** (0,3 p) Observa el fichero `RESERVAS`. ¿Por qué el campo `PISTA` no puede emplearse como identificador único de las pistas deportivas si se creara una tabla propia de instalaciones? Propón una clave primaria adecuada para el fichero/tabla `PISTAS` y justifica tu respuesta.

No debe de poderse emplear debido a que se repiten datos de forma que se pueden confundir y sobreescribir datos, sugiero realizar un campo llamado ID PISTA. Nos ayudaría a regular de forma más clara la psita que se va a usar en cada sesión.

---

### Actividad 2. Utilidad y justificación de un SGBD · RA1.d (1,3 puntos)

**2.1.** (0,5 p) Explica detalladamente cómo evitaría un SGBD las incidencias **I2**, **I4** e **I5**, nombrando en cada caso la **ventaja o mecanismo técnico** del SGBD que lo hace posible.



**2.2.** (0,5 p) Señala **dos inconvenientes o costes reales** que supondrá para Centros Deportivos Alborán la implantación de un SGBD relacional, y justifica razonadamente si aun así recomiendas su implantación.

Serían un cambio brusco y se necesitaría implantar un cambio grande de Hardware lo que con llevaría gran gasto inicial y se necesitaría tiempo para la instalación y pasado de datos a a la nueva base de datos. A la larga acabaría siendo útil ya que se darían menos errores como algunos de los fallos dados.

**2.3.** (0,3 p) Un entrenador personal que trabaja de forma autónoma con solo 15 clientes en un pequeño estudio privado gestiona sus sesiones en una libreta y una hoja de cálculo simple. ¿Le recomendarías implantar un SGBD relacional cliente-servidor corporativo? Justifica tu respuesta en función del volumen de datos y usuarios simultáneos.

---

### Actividad 3. Elementos del SGBD, tipos de usuarios y arquitectura ANSI/SPARC · RA1.e (1,4 puntos)

**3.1.** (0,8 p) Para cada una de las siguientes situaciones del centro deportivo, indica qué **elemento/componente o lenguaje del SGBD** actúa (DDL, DML, DCL, Diccionario de Datos/Catálogo, Gestor de Concurrencia/Transacciones) y qué **tipo de usuario** interviene (Administrador de Datos / DA, Administrador de Base de Datos / DBA, Desarrollador/Programador, Usuario final):

1. Un programador escribe una sentencia SQL que recupera los socios inscritos en pádel para mostrarlos en la app móvil.

2. El DBA define mediante sentencias la estructura de la tabla `SOCIOS` y sus tipos de datos.

3. El recepcionista introduce los datos de un nuevo socio que se da de alta en el mostrador.

4. Dos usuarios intentan reservar la última plaza de spinning al mismo milisegundo y el sistema asegura que solo una reserva sea aceptada.

5. El DBA otorga permisos de solo lectura sobre las reservas al monitor de sala, impidiendo que vea los datos bancarios.

6. La directora de operaciones decide qué entidades de negocio deben almacenarse antes de que se instale el software.


**3.2.** (0,6 p) De acuerdo con la arquitectura ANSI/SPARC en tres niveles (interno, conceptual y externo):
- Clasifica los siguientes cambios en su nivel correspondiente:
  - *Cambio A:* Se añade un nuevo índice sobre el campo `DNI` para acelerar las búsquedas de socios sin modificar las aplicaciones.
 
  Sería un cambio INTERNO, es físico y no afectaría a nadie ya que se usa para mejorar la velociad del sistema.

  - *Cambio B:* Se crea una vista personalizada para recepción donde no aparece el campo `CUENTA_IBAN`.
  Sería de nivel EXTERNO no es dependiente y solo afecta al personal que maneja el ordenador de recepción.


- Para cada cambio, indica qué tipo de **independencia de datos** se está demostrando (física o lógica) y justifica brevemente tu elección.

---

### Actividad 4. Modelos de datos y diseño lógico · RA1.b (2,0 puntos)

**4.1.** (0,6 p) En los primeros sistemas de bases de datos se empleaba el **modelo jerárquico**:
- Dibuja o esquematiza mediante texto un árbol jerárquico que organice la relación entre `SOCIOS` y `RESERVAS` del caso Alborán.

```mermadid
flowchart TD
A(INICIO)--> B[/socios/]
B --> C(recepcioniosta)
c --> D(Receocionista)
D --> E(Reserva cita)
D --> F(Comunica a entrenador)
E --> G(FIN)
F --> G(FIN)
```

- Explica qué tipo de relación (1:1, 1:N o N:M) puede representar de forma natural un árbol jerárquico estricto.

1:1 Socio/cuenta Un socio es asignado a una sola cuenta para la base de datos.
1:N Socio/Reservas Un solo socio puede apuntarse a más de una reserva de clase.
N:M Entrenadores/Clases Más de un entrenador puede dar diferentes clases, por ejemplo pueden haber diferentes entrenadores para una misma clase o doferentes clases.


**4.2.** (0,6 p) Supongamos que queremos modelar la relación entre `SOCIOS` y `MONITORES`: un socio puede entrenar con varios monitores a lo largo del mes, y un monitor entrena a muchos socios:
- ¿Qué limitación conceptual presenta el modelo jerárquico estricto para representar esta relación sin duplicar registros?
Se puede dar que se apunten para las mismas clases durante el mes y se repitan tanto monitores como alumnos de forma periódica.

- ¿Qué modelo histórico posterior superó esta limitación permitiendo que un registro hijo tuviera más de un padre?
Es el modelo de RED, el cuál fue elque nos permitió poder entrelazar un hijo a diferentes padres.

**4.3.** (0,8 p) Diseña el esquema de tablas del **modelo relacional** para el caso Alborán que resuelva las deficiencias de los ficheros actuales. Debes definir al menos las tablas `SOCIOS`, `MONITORES` y `RESERVAS`, indicando para cada tabla:

```mermadid
flowchart TD

A(inicio)--> B
B -->


```

- Nombre de la tabla y lista de atributos.
- Clave primaria (PK) subrayada.
- Claves foráneas (FK) señaladas explícitamente indicando a qué tabla referencian.
- Asegura que el diseño permita identificar unívocamente a cada socio y vincularlo sin ambigüedad con sus reservas y monitores.

---

### Actividad 5. Clasificación de SGBD · RA1.f (1,0 punto)

Completa la siguiente tabla clasificando las opciones tecnológicas propuestas y responde a la pregunta de justificación:

| Software / Sistema | Según el modelo de datos | Según el número de usuarios | Según la ubicación | Tipo de licencia |
|---|---|---|---|---|
| **PostgreSQL** | Relacional|multiusuario |centralizada|Código abierto | 
| **SQLite** |Relacional |Monousuario |Local |Dominio |
| **MongoDB** |No Relacional |Multiusuario |Distribuida |SSPL |
| **Ficheros de recepción de Alborán** |No estructurado |Monousuario |Local |depende del software ofimático |

*Pregunta:* ¿Constituyen los ficheros actuales de Algeciras y La Línea una base de datos distribuida? Justifica técnicamente por qué sí o por qué no basándote en el concepto de integración y gestión unificada.

No debido a que al estar separados y no estar centralizados no comparten datos de clientes de forma estandar.

---

### Actividad 6. Ubicación de la información, tolerancia a fallos y arquitectura web · RA1.c y RA1.g (2,5 puntos)

**6.1.** (0,7 p · RA1.c) Centros Deportivos Alborán contempla dos opciones para organizar los datos de sus tres sedes (Algeciras, La Línea y Tarifa):
- **Opción A (Centralizada):** Un único servidor de base de datos ubicado en Algeciras al que se conectan las tres sedes por Internet.
- **Opción B (Distribuida):** Un servidor de base de datos en cada sede, comunicados entre sí y gestionados por un SGBD distribuido.

Indica para la empresa una **ventaja clave** y un **inconveniente clave** de cada opción.

**6.2.** (0,6 p · RA1.c) Para la nueva aplicación web de reservas de Alborán se adoptará una arquitectura cliente-servidor en tres capas:
1. Asigna cada una de las siguientes funciones a su capa correspondiente (Capa de Presentación, Capa de Lógica de Negocio / Aplicación, Capa de Datos):
   - Mostrar el calendario de reservas en el navegador web del socio.
   Capa de presentación.
   - Almacenar y garantizar la consistencia de las tablas `SOCIOS` y `RESERVAS`.
   Capa lógica 
   - Comprobar las reglas del club: verificar si el socio está al corriente de pago antes de autorizar la reserva.
   Capa de Datos
2. ¿Por qué la regla de negocio (comprobar el abono del socio) no debe ejecutarse exclusivamente en el navegador web del cliente? Justifica tu respuesta en términos de seguridad.
Esto no se debe realizar debido a que el cliente aunque sea socio no es una persona de dentro de la empresa para poderle confiar cierta información. Si se pudiera acceder desde el navegador sería mucho más fácil entrar a la base de datos de la empresa y por lo tanto hacerse con información comprometida de los clientes o la empresa.

**6.3.** (1,2 p · RA1.g) Imagina que durante una tormenta se produce una **caída total de la conexión a Internet** en la sede de La Línea mientras ambas sedes están abiertas al público:

- Explica qué ocurrirá con la operativa de recepción en La Línea con la **Opción A (Centralizada)**.
No se podría comunicar con el centro de Algeciras, ni tampoco se podrá reservar ni consultar reservas en tiempo real.

- Explica qué ocurrirá con la operativa de recepción en La Línea con la **Opción B (Distribuida)**.
Todavía podra realizar operaciones dentro de lo posible por la tormenta aunque no podra consultar nada que no tenga ya en su base de datos al no poderse comunicar con la otra sede.

- ¿Qué propiedad o utilidad de las bases de datos distribuidas ilustra este escenario?
Su propia autonomia en el modelo relacional ya que puede seguir funcionando a pesar de la falta de consultas externas. Aunque al ser centralizado la comunicación de los datos es mucho más rapida y cómoda a pesar de los falles en casos de tormenta eléctrica.