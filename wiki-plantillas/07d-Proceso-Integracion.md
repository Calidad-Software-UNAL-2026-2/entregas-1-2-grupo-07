# Paso 7d — Caracterización del proceso: Integración

> Página creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]]. Ejercicio de *tailoring* del Paso 7 · B (proceso 2).

---

## 1. Identificación del proceso

- **Nombre del proceso:** Integración (ISO/IEC/IEEE 12207:2017, **6.4.8 Proceso de integración**)
- **Relacionado con (de la tabla de selección de 07a):** Calidad / Riesgos / Ruta crítica
- **Justificación de la selección:** Es causa raíz de 6/30 de los fallos posibles (20.0%). EventMaster depende de cuatro servicios externos, dos de ellos aún supuestos (RI-06 pagos, RI-08 mapas), y de que la sincronización del padrón sea idempotente (RNF-16). Además, el check-in en MOD-11 habilita la encuesta de MOD-08, una dependencia entre módulos que solo se prueba al integrar. Los problemas de interfaz aparecen tarde y retrasan T3 y T4.

### 1.1 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[07a-Aplicacion-Normativa]] | Identificación y selección de procesos | Origen de la selección de este proceso |
| [[03a-Mapa-Procesos-Caracterizacion]] | Entradas, actividades, salidas y recursos de Integración | Caracterización base que aquí se adapta a la norma |
| [[02e-Requisitos-Interfaz]] | RI-01 a RI-15 | Interfaces que se revisan y gestionan en este proceso |
| [[05a-Intro-Gestion-Riesgos]] e Issues `[RSG-01]` a `[RSG-07]` | Registro de Riesgos del Paso 5 | Riesgos que guían el orden de ensamblaje (`RSG-02`, `RSG-04` y `RSG-05`) |
| [[06b-Presupuesto-Curva-S]] | Cronograma PERT-CPM, hitos y compras planificadas | Ubica los créditos de *sandbox* (semana 8, previo a `ACT-08`) y dispositivos de prueba (semana 14) |
| [[07c-Proceso-Arquitectura-Diseno]] | Arquitectura, ADR y contratos de interfaz | Entrada: define qué se ensambla y con qué contratos |
| [[07e-Proceso-Implementacion]] | Construcción de los módulos | Entrada: entrega los elementos implementados |
| Issues `[RNF-02]`, `[RNF-06]`, `[RNF-08]`, `[RNF-10]`, `[RNF-13]`, `[RNF-15]`, `[RNF-16]` | Requisitos de calidad que dependen de la integración | Características críticas que se chequean al integrar |

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

> **Referencia normativa.** Las cláusulas seleccionadas corresponden a la traducción literal al español del texto oficial de la sección 6.4.8.3 de la ISO/IEC/IEEE 12207:2017; el número indica actividad y tarea.

**Contexto que justifica la adaptación.** El propósito del proceso de integración es combinar los elementos del sistema hasta obtener un producto que satisfaga los requisitos, la arquitectura y el diseño. En EventMaster la integración no es un evento único al final: ocurre en cada incremento y concentra la mayor incertidumbre técnica del proyecto, porque mezcla servicios de terceros que el equipo no controla con un modo sin conexión que debe resincronizarse sin duplicados. Por eso se aplican las tres actividades de la norma completas, y solo se acota la profundidad de los chequeos y de las líneas base, para no duplicar el trabajo de Verificación y Validación ni el de Gestión de la Configuración.

| Actividad / tarea de la norma (6.4.8.3) | Decisión | Justificación |
|---|---|---|
| **a) Preparar la integración** — 6.4.8.3 a) 1) "Definir la estrategia de integración." | **Se aplica** | Con cuatro servicios externos y un modo sin conexión, el orden de ensamblaje no puede improvisarse: en cada incremento se integra primero lo más incierto (MFA y pagos en el Incremento 1; sincronización del padrón QR en el Incremento 3) para descubrir fallos cuando aún hay holgura. |
| a) 2) "Identificar y definir los criterios de integración y los puntos en los que se verificará el funcionamiento correcto y la integridad de las interfaces y de las funciones seleccionadas del sistema software." | **Se aplica** | Fija los criterios objetivos de entrada y salida de cada ensamblaje y los puntos de comprobación por incremento (cierre de interfaces externas, sincronización del padrón y enlace entre `MOD-11` y `MOD-08`). |
| a) 3) "Identificar y planificar los sistemas o servicios habilitantes necesarios para apoyar la integración." | **Se aplica** | La integración necesita un entorno de *staging*, *sandboxes* de los proveedores (pagos, MFA, notificaciones, mapas), un simulador de cortes de red, los dispositivos móviles de prueba y el pipeline de GitHub Actions. Si no se planifican en el cronograma (`06b`), T3 se detiene esperando accesos. |
| a) 4) "Obtener o adquirir acceso a los sistemas o servicios habilitantes que se usarán para apoyar la integración." | **Se aplica** | Las credenciales de *sandbox* y los teléfonos de prueba se gestionan con anticipación (créditos en semana 8 antes de `ACT-08` y dispositivos en semana 14 antes de `ACT-15`) para evitar bloqueos en la ruta crítica. |
| a) 5) "Identificar las restricciones de integración que deben incorporarse en los requisitos, la arquitectura o el diseño del sistema/software." | **Se aplica** | Los límites de los proveedores (por ejemplo, cuántos mensajes por minuto acepta el servicio de notificaciones) deben volver a Arquitectura y Diseño antes de construir, no descubrirse en producción. |
| **b) Realizar la integración: integrar sucesivamente configuraciones de elementos del sistema software hasta sintetizar el sistema completo** — b) 1) "Obtener los elementos del sistema software implementados de acuerdo con los cronogramas acordados." | **Se aplica** | Integración depende de lo que entrega Implementación (tramo T2); recibir los elementos según el cronograma es lo que permite cumplir T3. |
| b) 2) "Integrar los elementos implementados." | **Se aplica** | Es el núcleo del proceso: frontend React con la API, la API con PostgreSQL, la app de validación con el servicio de sincronización y el backend con los servicios externos. |
| b) 3) "Comprobar que las interfaces o funciones del software integradas se ejecutan desde el inicio hasta una terminación esperada dentro de un rango esperado de valores de datos." | **Parcial** | Solo se comprueban las interfaces y las características críticas que dependen del ensamblaje (RNF-02 extremo a extremo, comportamiento base bajo peticiones concurrentes para RNF-06, RNF-08, RNF-10, RNF-13, RNF-15 y RNF-16). La verificación completa de los RNF (incluidas las pruebas de carga a 1 000 usuarios concurrentes de RNF-06) corresponde a Verificación y Validación (tramo T4). |
| **c) Gestionar los resultados de la integración** — c) 1) "Registrar los resultados de la integración y las anomalías encontradas." | **Se aplica** | Cada anomalía se registra como issue enlazado al módulo y al RNF afectado, para que el historial permita reconstruir qué falló y cómo se resolvió. |
| c) 2) "Mantener la trazabilidad de los elementos del sistema software integrados." | **Se aplica** | Saber qué versión de cada elemento entró en cada *build* integrada es indispensable para aislar el origen de una anomalía. |
| c) 3) "Proporcionar los artefactos clave y los elementos de información seleccionados para las líneas base." | **Parcial** | Solo la *build* integrada de cierre de cada incremento entra a línea base (versión candidata que se entrega a Verificación); las *builds* intermedias no. |

---

## 3. Caracterización según CMMI

> **Referencia normativa.** Las citas corresponden a la traducción oficial al español de los enunciados del modelo CMMI para Desarrollo, versión 1.3.

### 3.1 Objetivo y prácticas genéricas

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2 Institucionalizar un proceso administrado** — "El proceso se institucionaliza como un proceso administrado." | **Se aplica** | La integración en cada incremento debe ser repetible: mismo procedimiento, mismo entorno, mismos criterios, sin depender de quién la ejecute. |
| GP 2.2 Planificar el proceso — "Establecer y mantener el plan para ejecutar el proceso." | **Se aplica** | El plan de integración contiene la estrategia de a) 1), los criterios y puntos de comprobación de a) 2) y el entorno de a) 3). |
| GP 2.3 Proveer recursos — "Proveer los recursos adecuados para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | *Staging*, *sandboxes*, simulador de red, pipeline de CI y dispositivos móviles de prueba (2 Android de gama baja y 1 iPhone). |
| GP 2.4 Asignar responsabilidad — "Asignar la responsabilidad y la autoridad para ejecutar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Un líder de integración con autoridad para rechazar elementos que no cumplan los criterios de entrada. |
| GP 2.6 Administrar la configuración — "Colocar los productos de trabajo seleccionados del proceso bajo los niveles apropiados de control." | **Se aplica** | Contratos de interfaz versionados y *build* integrada de cierre etiquetada (c) 3)). |
| GP 2.7 Identificar e involucrar a los interesados relevantes — "Identificar e involucrar a los interesados relevantes del proceso según lo planificado." | **Se aplica** | El arquitecto (dueño de los contratos), los desarrolladores (dueños de los elementos) y los proveedores externos (dueños de los *sandboxes*). |
| GP 2.8 Monitorear y controlar el proceso — "Monitorear y controlar el proceso frente al plan para ejecutar el proceso y tomar las acciones correctivas apropiadas." | **Se aplica** | A diferencia de Arquitectura y Diseño, la integración está en el tramo más expuesto de la ruta crítica (T3); si no se monitorea contra el plan, un *sandbox* demorado (`RSG-04`) retrasa la entrega sin que nadie lo note. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no se detallan políticas organizacionales en esta entrega), GP 2.5 (la integración usa herramientas que el equipo ya domina), GP 2.9 (la evaluación objetiva de adherencia se aplicó en [[07c-Proceso-Arquitectura-Diseno]]; aquí la cubren los criterios de entrada y salida de PI SP 1.3) y GP 2.10 (el estado de la integración se reporta dentro del seguimiento general del proyecto).

### 3.2 Área de proceso Integración de Producto (PI)

Esta área ensambla el producto a partir de sus componentes, asegura que el producto integrado se comporte correctamente (funcionalidad y atributos de calidad) y lo entrega. Se seleccionan sus tres objetivos específicos, con una práctica excluida.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Prepararse para la integración del producto** — "Se lleva a cabo la preparación para la integración del producto." | **Se aplica** | Equivale a la actividad a) de 6.4.8. |
| SP 1.1 — "Establecer y mantener una estrategia de integración del producto." | **Se aplica** | Estrategia incremental guiada por riesgo (6.4.8.3 a) 1)), que se revisa al inicio de cada incremento. |
| SP 1.2 — "Establecer y mantener el entorno necesario para apoyar la integración de los componentes de producto." | **Se aplica** | *Staging*, *sandboxes* y simulador de cortes de red (6.4.8.3 a) 3) y a) 4)). |
| SP 1.3 — "Establecer y mantener procedimientos y criterios para la integración de los componentes de producto." | **Se aplica** | Criterios de entrada (pruebas unitarias en verde, contrato de interfaz publicado) y de salida (chequeos de b) 3) aprobados, sin anomalías críticas abiertas), alineados con 6.4.8.3 a) 2). |
| **SG 2 Asegurar la compatibilidad de interfaces** — "Las interfaces de los componentes de producto, tanto internas como externas, son compatibles." | **Se aplica** | Es la razón principal por la que este proceso es causa raíz de fallos en EventMaster. |
| SP 2.1 — "Revisar las descripciones de interfaz en cuanto a cobertura y completitud." | **Se aplica** | Revisión de RI-01 a RI-15 y de los contratos de [[07c-Proceso-Arquitectura-Diseno]]; RI-06 y RI-08 siguen marcadas como supuestos. |
| SP 2.2 — "Gestionar las definiciones, diseños y cambios de las interfaces internas y externas de los productos y componentes de producto." | **Se aplica** | Los proveedores externos cambian sus API sin previo aviso (`RSG-04`); todo cambio de contrato se registra y se versiona. |
| **SG 3 Ensamblar los componentes de producto y entregar el producto** — "Los componentes de producto verificados se ensamblan y se entrega el producto integrado, verificado y validado." | **Parcial** | Se aplica el ensamblaje (SP 3.1 a 3.3); la entrega al cliente (SP 3.4) no. |
| SP 3.1 — "Confirmar, antes del ensamblaje, que cada componente de producto requerido para ensamblar el producto ha sido identificado apropiadamente, se comporta de acuerdo con su descripción y que las interfaces de los componentes de producto cumplen con las descripciones de interfaz." | **Se aplica** | Aplica los criterios de entrada de SP 1.3 a cada elemento recibido de Implementación (6.4.8.3 b) 1)). |
| SP 3.2 — "Ensamblar los componentes de producto de acuerdo con la estrategia y los procedimientos de integración del producto." | **Se aplica** | Equivale a 6.4.8.3 b) 2). |
| SP 3.3 — "Evaluar los componentes de producto ensamblados en cuanto a la compatibilidad de interfaces." | **Se aplica** | Equivale a 6.4.8.3 b) 3), con la misma profundidad acotada. |
| SP 3.4 Empaquetar y entregar el producto o componente de producto | **No se aplica** | La *build* integrada no se entrega al cliente sino a Verificación y Validación; el despliegue y la entrega corresponden al proceso de Transición. |

---

## 4. Narrativa de implementación consolidada

> **Caso de aplicación.** Continúa el caso de [[07c-Proceso-Arquitectura-Diseno]]: la consultora ya tiene la arquitectura en línea base (ADR-01 validación local con sincronización idempotente, ADR-02 banners diferidos) y el proceso de Implementación ([[07e-Proceso-Implementacion]]) está construyendo los módulos de cada incremento. En este proceso el **desarrollador backend** actúa como **líder de integración**, con el arquitecto, el desarrollador frontend y móvil, el responsable de calidad y el director del proyecto. Entre paréntesis se indica la cláusula que respalda cada decisión.

### 4.1 Institucionalización: un proceso repetible en cada incremento

Como EventMaster se integra en cada incremento y no una sola vez al final, la consultora necesitaba que la integración fuera la misma cada vez, sin depender de quién la ejecutara (**GG 2 Institucionalizar un proceso administrado**). El líder de integración escribió en la wiki el plan de integración: estrategia, entorno y criterios de entrada y salida (**GP 2.2**). El director del proyecto aprobó como recursos un entorno de *staging*, el pipeline de GitHub Actions, dos teléfonos Android de gama baja y un iPhone de prueba (presupuestados en la semana 14) y los créditos de *sandbox* en la semana 8 (**GP 2.3**). Al líder de integración se le dio autoridad para rechazar cualquier elemento que no cumpliera los criterios de entrada (**GP 2.4**). Se identificó a los interesados que debían participar: el arquitecto como dueño de los contratos de interfaz, los desarrolladores como dueños de los elementos y los proveedores externos como dueños de los *sandboxes* (**GP 2.7**).

### 4.2 Preparación: estrategia guiada por riesgo, entorno y restricciones

En la preparación del producto integrado (**PI SG 1 Prepararse para la integración del producto**), el líder de integración definió la estrategia (**6.4.8.3 a) 1)**; **PI SP 1.1 Establecer y mantener una estrategia de integración del producto**): en cada incremento se integra primero lo más incierto, alineado con el Registro de Riesgos (`05a`). En el **Incremento 1** (núcleo y registro) se integró primero el backend con el proveedor MFA (`MOD-01`) y luego el flujo de registro con pagos y notificaciones (`MOD-03`, `MOD-07`, atacando `RSG-04`); en el **Incremento 3** (acreditación y evaluación) se priorizó la app de validación QR con el servicio de sincronización (`MOD-11`, atacando `RSG-02`) y su enlace con las encuestas posteriores al *check-in* (`MOD-08`); y en el **Incremento 4** (patrocinadores y consolidación) se integraron las vistas del evento con los banners diferidos (`MOD-10`). Así, si una integración crítica fallaba, se detectaba al inicio del tramo T3 y no al cierre del incremento.

En paralelo definió los criterios y puntos de comprobación de cada ensamblaje (**a) 2)**; **PI SP 1.3 Establecer y mantener procedimientos y criterios para la integración**): un elemento entra a integración solo si sus pruebas unitarias están en verde y su contrato de interfaz está publicado; sale solo si pasa los chequeos de interfaz y de características críticas, sin anomalías críticas abiertas. Luego identificó y planificó los sistemas habilitantes (**a) 3)**): *staging* con una copia anonimizada de la base de datos, *sandboxes* de los cuatro proveedores y un simulador que corta y restablece la red del teléfono a intervalos aleatorios para reproducir el wifi de un recinto lleno. Con la antelación prevista en el cronograma (antes de la semana 8, `ACT-08`) gestionó las credenciales de *sandbox*, porque la pasarela de pagos tardaba hasta una semana en aprobarlas (**a) 4)**), y dejó montado el entorno de integración (**PI SP 1.2 Establecer y mantener el entorno necesario para apoyar la integración**).

Al leer la documentación de los *sandboxes* encontró una restricción: el plan contratado del servicio de notificaciones aceptaba un número limitado de mensajes por minuto, insuficiente para confirmar las inscripciones de un evento masivo en su hora pico. La reportó al arquitecto antes de que se construyera el módulo (**a) 5)**). El arquitecto ajustó el diseño con una cola de envío de confirmaciones, para que el registro respondiera en 500 ms (RNF-02) aunque la notificación saliera segundos después.

### 4.3 Revisar y gestionar las interfaces

Antes de ensamblar, el líder de integración y el arquitecto se aseguraron de que las interfaces fueran compatibles (**PI SG 2 Asegurar la compatibilidad de interfaces**). Revisaron una por una las descripciones de RI-01 a RI-15 y los contratos de la arquitectura (**PI SP 2.1 Revisar las descripciones de interfaz en cuanto a cobertura y completitud**). La revisión mostró dos huecos: la pasarela de pagos (RI-06) y el servicio de mapas (RI-08) seguían marcados como supuestos, así que se confirmó con el cliente qué proveedores usar antes de integrarlos. El contrato de sincronización tampoco decía qué responder cuando llega un pase ya usado, así que se definió una respuesta explícita de "duplicado". A partir de ahí, todo cambio de contrato se registró y versionó (**PI SP 2.2 Gestionar las definiciones, diseños y cambios de las interfaces**). Así pasó cuando, a mitad del proyecto, el proveedor MFA anunció una nueva versión de su API (`RSG-04`) y se planificó la migración sobre el adaptador en vez de descubrirla con un error en producción.

### 4.4 Ensamblar y comprobar

Con las interfaces aseguradas empezó el ensamblaje (**PI SG 3 Ensamblar los componentes de producto y entregar el producto**, sin la entrega al cliente). Implementación fue entregando los elementos de cada incremento según el cronograma acordado (**6.4.8.3 b) 1)**). Antes de ensamblar cada uno, el líder de integración aplicó los criterios de entrada: confirmó que fuera la versión correcta, que se comportara según su descripción y que su interfaz respetara el contrato (**PI SP 3.1 Confirmar, antes del ensamblaje, que cada componente…**). Una primera versión de la app de validación fue rechazada porque enviaba los lotes de sincronización sin la clave de idempotencia que exigía el contrato. Con los elementos aceptados ensambló el sistema en el orden de la estrategia (**6.4.8.3 b) 2)**; **PI SP 3.2 Ensamblar los componentes de producto de acuerdo con la estrategia**).

Después de cada ensamblaje hizo los chequeos acordados (**6.4.8.3 b) 3)**, parcial; **PI SP 3.3 Evaluar los componentes de producto ensamblados en cuanto a la compatibilidad de interfaces**), limitados a lo que depende de la integración:

- **RNF-16, el caso decisivo (Incremento 3):** dos teléfonos sin conexión validaron el mismo pase en puertas distintas; al restablecer la red, el servidor aceptó la primera validación, respondió "duplicado" a la segunda y dejó el pase bloqueado. El chequeo pasó, y además se midió la ventana de riesgo residual de `RSG-02` que el ADR-01 había anticipado.
- **RNF-15 (Incremento 3):** con el simulador cortando la red cada pocos minutos durante una hora, la app siguió validando sin interrupción y habilitó la encuesta de `MOD-08` tras sincronizar el *check-in*.
- **RNF-08 (Incremento 1):** el inicio de sesión con segundo factor funcionó contra el *sandbox* del proveedor MFA.
- **RNF-02 y RNF-10 (Incremento 1):** el registro completo (formulario, pago, confirmación en cola) respondió dentro de los 500 ms medidos extremo a extremo, y las inscripciones de prueba terminaron con éxito incluso cuando se simularon fallos transitorios de la pasarela.
- **RNF-13 (Incremento 4):** con los banners servidos desde un *sandbox* lento a propósito, la vista del evento siguió cargando primero el contenido principal.

Las pruebas formales de carga y escalabilidad (RNF-06), seguridad y usabilidad no se hicieron aquí: quedaron para Verificación y Validación (tramo T4).

### 4.5 Registrar, rastrear y controlar

Cada anomalía se registró como issue enlazado al módulo y al RNF afectado (**6.4.8.3 c) 1)**). Por ejemplo, durante la primera prueba del flujo de registro la pasarela de pagos devolvió tiempos de espera; se registró, se resolvió ajustando el tiempo límite y los reintentos del adaptador, y quedó en el historial. El líder de integración mantuvo la trazabilidad de qué versión de cada elemento entró en cada *build* (**c) 2)**), lo que permitió saber en minutos que una regresión del registro venía de un cambio en el frontend y no del backend.

Como T3 está en la ruta crítica, el director del proyecto revisaba cada semana el avance de la integración contra el plan (**GP 2.8**). Cuando el *sandbox* de mapas (RI-08) se demoró (`RSG-04`), la acción correctiva fue integrar temporalmente con un simulador local (*mock*) del servicio y reordenar la estrategia, para que la demora no se trasladara a T4 ni afectara `RSG-05`. Al cerrar cada incremento, solo la *build* integrada final se etiquetó como versión candidata y entró a línea base (**c) 3)**, parcial); los contratos de interfaz quedaron versionados con ella (**GP 2.6**). Esa *build*, y no una entrega al cliente, es lo que pasa a Verificación y Validación (**PI SP 3.4**, no seleccionada, porque la entrega corresponde a Transición).

### 4.6 Resultado e hilo consolidado del Paso 7

Al terminar el tramo T3 de cada incremento, la consultora tenía el sistema ensamblado en *staging*, con sus interfaces revisadas y bajo control de cambios, y con las características críticas que dependen del ensamblaje comprobadas: sincronización idempotente, operación sin conexión, MFA, registro extremo a extremo y banners diferidos. Cada anomalía y cada versión quedó registrada, y la *build* candidata quedó en línea base.

Leídos en conjunto, los procesos seleccionados en [[07a-Aplicacion-Normativa]] forman una sola cadena. Arquitectura y Diseño toma las decisiones que hacen alcanzables los RNF y fija los contratos ([[07c-Proceso-Arquitectura-Diseno]]). Implementación construye los elementos de acuerdo con esos contratos ([[07e-Proceso-Implementacion]]). Integración comprueba que los elementos y los servicios externos funcionen juntos antes de que Verificación y Validación confirme el producto completo. Cada uno ataca una porción de los 30 fallos posibles identificados en el Pareto, y juntos cubren el **73.3%** (6/30 atribuibles a este proceso dentro del total).