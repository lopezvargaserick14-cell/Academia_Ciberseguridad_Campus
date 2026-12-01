# Informe de Inteligencia de Amenazas: Caso Fortinet FortiClient EMS (CVE-2026-21643)

**Programa:** AI Cyber Defense Academy — Campuslands × ETHOS IA Consultores  
**Entregable:** Inteligencia de Amenazas — Resultado Final (Clase 12)  
**Elaborado por:** Erick López Vargas  
**Fecha de elaboración:** 1 de diciembre de 2026  
**Clasificación de la información:** TLP:CLEAR (Fuentes abiertas verificadas)  

---

## 1. Requerimientos de Inteligencia (PIR) y Fuentes

Antes de revisar herramientas o buscar alertas sueltas, el proceso de inteligencia parte de definir qué preguntas necesita responder la organización para tomar una decisión:

1. ¿Esta vulnerabilidad afecta a nuestra infraestructura o a nuestro stack tecnológico actual?
2. ¿Existe evidencia real de que los atacantes ya la estén usando en la práctica, o es solo un riesgo teórico?
3. ¿Cómo opera exactamente el atacante y qué señales podemos buscar en nuestros registros?
4. ¿Qué decisión debe tomar la Dirección y qué acción inmediata debe ejecutar el equipo técnico (SOC/TI)?

### Evaluación de Fuentes y Nivel de Confianza

| Fuente consultada | Tipo de fuente | Qué aporta al análisis | Nivel de confianza |
| :--- | :--- | :--- | :--- |
| **Fortinet PSIRT** | Primaria (Fabricante) | Confirmación oficial de la falla (CWE-89), versión exacta afectada (`7.4.4`) y parche (`7.4.5+`). | **Alta** |
| **CISA KEV (Catálogo de Vulnerabilidades Explotadas)** | Primaria (Gubernamental) | Confirma que la falla fue incluida el **13 de abril de 2026** por explotación activa en entornos reales. | **Alta** |
| **NVD / Análisis técnicos (Arctic Wolf, Kudelski, CrowdSec)** | Secundaria corroborada | Puntaje **CVSS 9.8 (Crítico)**, detalle técnico de la petición HTTP (`/api/v1/init_consts`) y telemetría de escaneos activos. | **Alta** |

**Nivel de confianza global del informe:** **Alta**, debido a la coincidencia directa entre el fabricante, la agencia gubernamental CISA y múltiples equipos independientes de investigación.

---

## 2. Cómo Modelamos la Acción del Atacante (Del Dato a la Inteligencia)

Para no quedarnos únicamente con un titular de noticia, aplicamos el ciclo completo de inteligencia y modelamos la secuencia lógica del incidente:

```
[1. Exposición en red]        [2. Petición manipulada]        [3. Acceso a base de datos]      [4. Impacto en la flota]
Servidor FortiClient EMS ──►  Envío de cabecera HTTP     ──►   Ejecución de comandos e     ──►  Riesgo sobre equipos
7.4.4 visible en la red       "Site" hacia la ruta             inyección SQL sin usuario        corporativos administrados
                              /api/v1/init_consts              ni contraseña (T1190)            y credenciales internas
```

**Explicación sencilla de lo que ocurre:**  
FortiClient EMS funciona como la "torre de control" desde donde una empresa configura las reglas de seguridad, el antivirus y el acceso remoto (Zero Trust) de todos sus computadores. El fallo (**CVE-2026-21643**) consiste en que el servidor no limpia adecuadamente un campo de entrada en una petición web. Esto permite que un atacante externo, sin necesidad de tener usuario ni contraseña, envíe una solicitud alterada para engañar a la base de datos del servidor, extraer información sensible (credenciales, inventarios de equipos, certificados) y llegar a ejecutar comandos no autorizados.

---

## 3. Comunicación para Dos Audiencias

Un análisis de inteligencia no termina hasta que se comunica de forma útil según quién debe actuar. A continuación se presentan las dos vistas oficiales del informe.

---

### Audiencia A: Resumen de Riesgo y Decisión (Para Dirección / Gerencia)

**Qué está pasando:**  
Se ha confirmado una vulnerabilidad crítica (**puntaje 9.8 sobre 10**) en la versión **7.4.4** de **Fortinet FortiClient EMS**, el sistema utilizado para administrar y proteger los computadores de las organizaciones. Desde el **13 de abril de 2026**, la agencia estadounidense CISA confirmó que ya existen atacantes explotando activamente esta falla en internet.

**Por qué importa para el negocio:**  
No se trata de un computador aislado. Quien logre comprometer el servidor central de administración obtiene visibilidad sobre toda la flota de equipos de la empresa, sus certificados y credenciales administrativas. Esto eleva el riesgo de interrupción operativa, robo de información confidencial o preparación de ataques mayores como secuestro de información (*ransomware*).

**Qué no afecta:**  
No están afectadas las versiones **7.2**, **8.0** ni el servicio gestionado en la nube (**FortiClient EMS Cloud**).

**Decisión recomendada para Dirección:**
1. **Aprobar ventana prioritaria de mantenimiento:** Autorizar al área de TI la actualización inmediata a la versión **7.4.5 o superior** en caso de utilizar la rama 7.4.4.
2. **Validar exposición externa:** Solicitar confirmación por escrito de que la consola administrativa de FortiClient EMS no se encuentra abierta directamente a internet sin restricciones de red.
3. **Respaldar verificación de integridad:** Si el servidor estuvo expuesto en la fecha de riesgo, aprobar una revisión rápida de cuentas y credenciales antes de dar el incidente por cerrado.

---

### Audiencia B: Detalle Técnico y Operación (Para el Equipo SOC / TI)

**Ficha técnica del observable y vulnerabilidad:**
* **Identificador:** `CVE-2026-21643` (CWE-89 — Inyección SQL).
* **Severidad:** CVSS v3.1 **9.8 Crítica** (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`).
* **Producto y versión vulnerable:** Fortinet FortiClient EMS **7.4.4** (parcheado a partir de **7.4.5**).
* **Vector de ataque:** Petición HTTP no autenticada dirigida a la ruta `/api/v1/init_consts` mediante manipulación de la cabecera HTTP `Site`.

**Clasificación de comportamiento (MITRE ATT&CK):**
* **Acceso inicial — `T1190` (Exploit Public-Facing Application):** Explotación directa de un servicio web/administrativo expuesto mediante inyección SQL sin autenticación previa.
* **Ejecución — `T1059` (Command and Scripting Interpreter):** Posibilidad de ejecutar comandos no autorizados en el servidor tras la inyección.
* **Acceso a credenciales — `T1552` (Unsecured Credentials):** Extracción de credenciales de administración, certificados e inventario de endpoints desde la base de datos interna.

**Acciones operativas para el SOC y TI:**
1. **Inventario y parcheo:** Verificar la versión exacta de FortiClient EMS desplegada. Si corresponde a `7.4.4`, actualizar de inmediato a `7.4.5` o la versión estable más reciente recomendada por Fortinet.
2. **Caza retrospectiva en registros (WAF / Proxy / Logs HTTP):** Buscar solicitudes anómalas o con caracteres SQL dirigidas al endpoint `/api/v1/init_consts` o con valores inusuales en la cabecera `Site`.
3. **Endurecimiento de red:** Restringir el acceso administrativo del servidor EMS mediante listas de control de acceso (ACL) por IP o detrás de VPN corporativa; evitar la exposición directa a internet.
4. **Respuesta ante indicios de compromiso:** Si se detectan peticiones sospechosas exitosas o cambios no autorizados, no limitarse a aplicar el parche: rotar credenciales administrativas, revisar cuentas creadas en la base de datos y verificar certificados emitidos por el EMS.

---

## 4. Cierre del Ciclo (Feedback)

Una vez ejecutadas las acciones anteriores, el equipo de TI debe confirmar al área de seguridad: (1) versión final instalada, (2) resultado de la búsqueda retrospectiva en logs sobre `/api/v1/init_consts` y (3) confirmación de cierre de exposición externa. Con ello se cierra el ciclo de inteligencia convirtiendo una alerta externa en una decisión defensiva verificada.

---

**Referencias:**
* Fortinet PSIRT Advisory — CVE-2026-21643 (CWE-89).
* CISA Known Exploited Vulnerabilities (KEV) Catalog — Registro incorporado el 13 de abril de 2026.
* Reportes técnicos de telemetría y análisis: Kudelski Security, Arctic Wolf y CrowdSec.
