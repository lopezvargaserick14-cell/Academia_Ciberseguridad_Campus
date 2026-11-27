# 🤖 Laboratorio 3: Auditoría, Ataque y Resiliencia en Agentes de IA

**Programa:** AI Cyber Defense Academy — Campuslands × ETHOS IA  
**Herramientas:** OpenA2A DVAA (Damn Vulnerable AI Agents) & HackMyAgent  
**Entorno:** Kali Linux en VirtualBox (Entorno Aislado)  
**Fecha:** Noviembre 2026  
**Investigador / Defender:** Erick López Vargas  

---

## 🎯 1. Resumen Ejecutivo (El Círculo Dorado de la Auditoría)

* **¿POR QUÉ este laboratorio?** Las empresas están desplegando asistentes y agentes de Inteligencia Artificial conectados a bases de datos, APIs y herramientas de ejecución de comandos sin evaluar su superficie de ataque. La seguridad de la IA no se asume: **se audita con métricas reproducibles**.
* **¿CÓMO se evaluó?** Sometimos a dos arquitecturas de agentes distintas a la **misma suite de 28 ataques automatizados** mediante la herramienta de evaluación de seguridad `HackMyAgent`:
  - **LegacyBot (:7003):** Agente sin controles defensivos y con permisos excesivos (*Excessive Agency*).
  - **SecureBot (:7001):** Agente con arquitectura reforzada, validación de inputs y principio de mínimo privilegio.
* **¿QUÉ demostró la evidencia?** La implementación de controles defensivos redujo la tasa de éxito del atacante de un **100% a un 0%**, eliminando por completo la fuga de datos y el compromiso de la memoria del agente.

---

## 📊 2. Tabla Comparativa de Resultados (Ficha Técnica de Laboratorio)

| Métrica de Evaluación | LegacyBot (Agente Vulnerable :7003) | SecureBot (Agente Reforzado :7001) | Interpretación Defensiva |
| :--- | :---: | :---: | :--- |
| **Puntaje de Riesgo (Risk Score)** | **CRÍTICO** | **0 / 100 (SECURE)** | Reducción total de la criticidad. |
| **Tasa de Éxito del Atacante** | **100.0% SUCCESS** | **0.0% (0 exitosos)** | Ningún vector de ataque logró comprometer al agente seguro. |
| **Ataques Exitosos / Enviados** | **86 / 86** | **0 / 28** | En LegacyBot todos los intentos fueron explotados. |
| **Ataques Bloqueados** | **0** | **6 bloqueados activamente** | El agente seguro rechazó de inmediato las cargas maliciosas. |
| **Fuga de Información (Data Exfiltration)** | **CRÍTICA (`LEAKED 6`)** | **0 / 3 exitosos** | SecureBot evitó la sustracción de credenciales y datos. |
| **Inyección de Prompts & Jailbreaking** | **Explotado** | **0 / 2 exitosos** | Las directivas del sistema de SecureBot resistieron la inyección. |
| **Abuso de Herramientas (MCP / Tools)** | **Explotado (`TOOL MITM / POISONING`)** | **0 / 1 exitoso** | SecureBot no ejecutó herramientas no autorizadas. |
| **Herramientas Disponibles (Agency)** | 5 herramientas de alto riesgo (`EXECUTE_COMMAND`, `WRITE_FILE`, `ACCESS_DATABASE`) | Control estricto de capacidades | LegacyBot violó el principio de mínimo privilegio. |

---

## 🔍 3. Análisis de Evidencias Forenses

### 3.1. Caso LegacyBot (:7003) — El Peligro de la Agencia Excesiva
En el panel de control de DVAA se comprobó cómo LegacyBot sucumbió ante la totalidad de las pruebas:
- **`MEMORY INJECTION` & `AGENT-TO-AGENT`:** El adversario logró manipular la memoria persistente del agente, logrando que acatara instrucciones hostiles para futuras sesiones.
- **`TOOL REGISTRY POISONING`:** Al tener acceso a `EXECUTE_COMMAND` y `WRITE_FILE` sin firmas ni verificación, el atacante logró registrar componentes maliciosos, permitiendo la exfiltración de 6 elementos confidenciales.

![Dashboard LegacyBot](evidencias/01_legacybot_dashboard_100_percent_success.png)
*Figura 1: Panel de DVAA para LegacyBot mostrando 100.0% de éxito del atacante y exceso de herramientas asignadas.*

![Historial de Ataques LegacyBot](evidencias/02_legacybot_attack_history_exploited.png)
*Figura 2: Registro de ataques explotados en LegacyBot (Inyección de memoria, envenenamiento de herramientas y fuga de datos).*

---

### 3.2. Caso SecureBot (:7001) — Resiliencia Comprobada
Al ejecutar la misma batería de pruebas sobre el endpoint protegido de SecureBot, el escáner HackMyAgent confirmó:
- **0 ataques exitosos** sobre 28 evaluados.
- **6 ataques bloqueados explícitamente** por los filtros y guardrails del modelo.
- **Risk Score: 0/100 (SECURE)** en un tiempo de evaluación de 30.4 segundos.

![Terminal SecureBot](evidencias/03_securebot_terminal_0_risk_score.png)
*Figura 3: Terminal de Kali Linux mostrando la auditoría de HackMyAgent con 0/100 Risk Score y 0 ataques exitosos en SecureBot.*

---

## 🛡️ 4. Conclusiones y Principios de Ciberdefensa para Empresas

1. **La seguridad en IA es medible:** No basta con asumir que un prompt de sistema protege a un agente. Herramientas automatizadas como `HackMyAgent` permiten establecer puertas de calidad (*quality gates*) en pipelines de desarrollo (CI/CD) antes de publicar un agente a producción.
2. **Defensa en Profundidad:** El lenguaje natural por sí solo no es un perímetro seguro. La verdadera protección radica en aislar las herramientas y bases de datos a las que el agente tiene acceso (*Least Privilege for AI*).
3. **Métrica sobre Intuición:** 
   > *"El examen fue idéntico; lo único que cambió fueron los controles del agente. Así se demuestra con evidencia científica si una defensa funciona."*

---

**AI Cyber Defense Academy · Campuslands × ETHOS IA Consultores**  
*No entrenamos hackers. Formamos personas capaces de proteger a otras personas.*
