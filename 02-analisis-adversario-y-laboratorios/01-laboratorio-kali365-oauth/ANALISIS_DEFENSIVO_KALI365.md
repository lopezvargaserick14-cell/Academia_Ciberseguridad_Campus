# 🛡️ Entregable 2: Análisis Defensivo Proactivo y Modelado Attack Flow — Caso Kali365 (Token Bingo)

**Programa:** AI Cyber Defense Academy — Campuslands × ETHOS IA Consultores  
**Módulo:** 3 — Modelado de Ataques & Defensa Proactiva con MITRE ATT&CK, D3FEND y ATLAS  
**Caso de Estudio:** Phishing-as-a-Service (PhaaS) Kali365, Abuso de OAuth 2.0 Device Code Flow y Riesgo en Ecosistemas con IA Delegada  
**Docente / Diseñador Metodológico:** Crhistian Vásquez Herrera  
**Investigador / Defender:** Erick López Vargas  
**Fuentes Principales:**  
- Alerta FBI IC3 (I-052126-PSA, 21-may-2026): *"Cybercriminals Use Phishing-as-a-Service to Bypass Multi-Factor Authentication"*  
- Ficha de Software MITRE ATT&CK: *Kali365 (S1128)*  
- Reporte Arctic Wolf Labs: *"Token Bingo: Don't Let Your Code Be the Winner"*  
- Marcos de Referencia: MITRE ATT&CK v15, MITRE D3FEND, MITRE ATLAS v4.5.1  

---

## 📌 1. Recursos y Modelos del Laboratorio

En esta carpeta se encuentran disponibles todos los artefactos estructurados para su visualización, auditoría y reutilización en herramientas de modelado de amenazas:

* 📊 **Diagrama de Flujo Visual (Infografía HD):** [`kali365-flujo.png`](kali365-flujo.png)
* 🛠️ **Modelo Editable de Attack Flow Builder:** [`kali365-modelo.afb`](kali365-modelo.afb)
* 📋 **Esquema Estándar STIX 2.1 Attack Flow:** [`Kali365_AttackFlow_v3_Proactivo.json`](Kali365_AttackFlow_v3_Proactivo.json)
* 🖼️ **Diapositivas de Presentación Visual y Dinámica (1920×1080 px · 7 Slides con Mockups y Stickers):**
  - [Slide 1: Portada y Alerta CTI con Notificación Móvil](presentacion/slide_01_portada.png)
  - [Slide 2: Mockup de Correo SharePoint Cifrado y Portal devicelogin](presentacion/slide_02_trampa_phishing.png)
  - [Slide 3: Mockup de Token JWT OAuth 2.0 y Evasión en Exchange](presentacion/slide_03_robo_tokens.png)
  - [Slide 4: Mockup de Chat Microsoft Copilot y Velocímetro de Exfiltración](presentacion/slide_04_factor_ia.png)
  - [Slide 5: Los 3 Candados Defensivos y Sello de Cadena Rota](presentacion/slide_05_candados_defensa.png)
  - [Slide 6: Terminal de SOC con Detección KQL y Respuesta PowerShell](presentacion/slide_06_soc_codigo.png)
  - [Slide 7: Checklist de Lecciones y Manifiesto de Ciberdefensa](presentacion/slide_07_cierre_manifiesto.png)

---

## 🎯 2. Resumen Ejecutivo (El Círculo Dorado del Caso)

* **¿POR QUÉ este ataque cambia las reglas? (WHY):**  
  Porque neutraliza el factor de autenticación multifactor (MFA) tradicional sin necesidad de vulnerarlo criptográficamente ni descifrar contraseñas. El adversario no busca romper el protocolo; busca que **la propia víctima autorice la sesión en el portal genuino de la compañía**. La identidad y los tokens delegados se convierten en el nuevo perímetro vulnerable.
* **¿CÓMO opera la cadena de intrusión? (HOW):**  
  Aprovecha el estándar legítimo OAuth 2.0 *Device Authorization Grant* (RFC 8628), diseñado originalmente para dispositivos sin pantalla o interfaces complejas (Smart TVs, consolas, consolas CLI). El atacante genera un código de dispositivo en la infraestructura oficial de Microsoft (`microsoft.com/devicelogin`), suplanta un servicio corporativo (SharePoint, Teams, DocuSign) e induce al usuario a ingresar dicho código. Cuando el usuario se autentica y completa su MFA en el portal oficial, el dispositivo del atacante queda autorizado en segundo plano, recibiendo tokens OAuth (*Access & Refresh Tokens*) sin que la víctima reciba ninguna advertencia adicional.
* **¿QUÉ impacto genera en entornos con IA corporativa? (WHAT):**  
  El adversario obtiene persistencia silenciosa. Modifica reglas de buzón para ocultar notificaciones y utiliza los tokens para consultar las APIs de Microsoft Graph. Si la empresa cuenta con asistentes o agentes de Inteligencia Artificial (Microsoft 365 Copilot, pipelines RAG sobre SharePoint), el atacante no pierde tiempo descargando buzones manualmente: **le pide al agente de IA en lenguaje natural que localice credenciales, secretos, acuerdos confidenciales y datos bancarios a velocidad de máquina**.

---

## 📊 3. Diagrama Visual del Attack Flow Proactivo

![Attack Flow Kali365 con Defensa Proactiva](kali365-flujo.png)
*Figura 1: Grafo de secuencia del caso Kali365 modelado en Attack Flow Builder con las 6 fases (F0-F5), los 3 puntos de ruptura y los 4 pilares defensivos.*

---

## 🔬 4. Las 5 Preguntas Esenciales del Defensor (Rúbrica Oficial de la Academia)

Para mantener el máximo rigor analítico, responder con precisión y separar lo empírico de lo deductivo, desglosamos las cinco preguntas de evaluación:

### 4.1. ¿Qué pasó realmente (HECHOS) y qué es inferencia o proyección (HIPÓTESIS)?

La ciberdefensa profesional exige no mezclar la evidencia recolectada con suposiciones no verificadas:

| Categoría | Elemento en el Modelo | Sustento / Justificación Técnica |
| :--- | :--- | :--- |
| **[HECHO]** | **F0: Alquiler del kit en Telegram** | Confirmado por el FBI IC3. Kali365 opera como PhaaS bajo modelo de suscripción mensual con paneles de control y generación automatizada de señuelos. |
| **[HECHO]** | **F1: Suplantación de SharePoint / Teams** | Confirmado por MITRE ATT&CK. Envío de señuelos dirigidos que simulan documentos compartidos, solicitando copiar un código en la web oficial. |
| **[HECHO]** | **F2: Captura de Tokens OAuth (Device Code)** | Confirmado por Arctic Wolf y FBI. La víctima ingresa el código y aprueba su MFA legítimo; el atacante obtiene tokens de acceso y renovación válidos por 90 días. |
| **[HECHO]** | **F2: Variante Adversary-in-the-Middle (Cookies)** | Observado en incidentes activos. Si el usuario no utiliza Device Code, el kit actúa como proxy inverso robando las cookies de sesión post-autenticación. |
| **[HECHO]** | **F3: Creación de reglas de buzón ocultas** | Confirmado por MITRE ATT&CK (`T1098.003`). El atacante crea reglas que eliminan correos que contengan palabras como *"alerta"*, *"seguridad"*, *"código"* o *"inicio de sesión"*. |
| **[HECHO]** | **F4: Enumeración de buzones y búsqueda de secretos** | Confirmado por el FBI. Extracción de frases semilla, contraseñas y llaves de API guardadas negligentemente en el correo. |
| **[HECHO]** | **F5: Fraude de Correo Empresarial (BEC)** | El objetivo primario documentado del kit es el desvío de pagos a cuentas bancarias controladas por la red criminal. |
| **[HIPÓTESIS]** | **F4 / F5: Abuso de llaves de plataformas de IA** | *Extensión pedagógica:* Si el atacante encuentra llaves de OpenAI, Anthropic o Azure AI en el correo, las utiliza para consumir cuotas o extraer datos de los modelos (`AML.T0048`). |
| **[HIPÓTESIS]** | **F4 / F5: Interrogación a asistentes de IA corporativos** | *Extensión pedagógica:* Con la identidad delegada del usuario, el atacante instruye a Microsoft Copilot o sistemas RAG para extraer información sensible sin alertar a los motores DLP tradicionales (`AML.T0054`). |

---

### 4.2. ¿Qué significan los objetos utilizados en Attack Flow?

En el modelado con Attack Flow Builder (STIX 2.1) se utilizan objetos estandarizados con propósitos específicos:

1. **`attack-action` (Acción de Ataque):** Describe una acción concreta ejecutada por el adversario (ej. *Enviar correo de suplantación*, *Capturar tokens de acceso*). Se clasifica con IDs de técnicas de MITRE ATT&CK o MITRE ATLAS.
2. **`attack-asset` (Activo Afectado):** El recurso de la organización que el atacante busca comprometer o utilizar (ej. *Buzón M365*, *Tokens OAuth*, *Cookies de sesión*, *Asistente de IA corporativo*).
3. **`attack-condition` (Condición Lógica / Bifurcación):** Evalúa el estado del sistema tras una acción. Permite modelar ramificaciones condicionales (**OR / AND**) y representa las preguntas de postura: *¿Resistiríamos?*
4. **`attack-operator` (Operadores Lógicos):** Operador **OR** (el ataque avanza si se roba el token O si se roba la cookie) u operador **AND** (se requieren múltiples condiciones simultáneas para avanzar).
5. **Los Tres Objetos Defensivos Diferenciados (Semana 3):**
   * **`mitigation` (Mitigación - Prevenir):** Medida de configuración o política que reduce la probabilidad de que una acción ocurra (ej. Bloqueo de Device Code Flow en Entra ID mediante Acceso Condicional).
   * **`detection` (Detección - Observar):** Registro de reglas, analíticas KQL o correlaciones en SIEM para alertar cuando la acción ocurra (ej. Discrepancia de IP/User-Agent en `devicelogin`).
   * **`countermeasure` (Contramedida - Respuesta Estandarizada):** Objeto formal integrado con la taxonomía **MITRE D3FEND** utilizando códigos estandarizados (`D3-MFA`, `D3-ST`, `D3-HD`, `D3-UAP`).

---

### 4.3. ¿Dónde interviene el defensor? Los 3 Puntos Críticos de Ruptura (*¿Resistiríamos?*)

Un Attack Flow defensivo no se construye para admirar la sofisticación del atacante, sino para **identificar exactamente dónde romper la cadena de compromiso**:

```
                         CADENA DE RUPTURAS PROACTIVAS
                         
  [F1: Phishing] ──> [F2: Device Login] ──> [F3: Reglas Buzón] ──> [F4: Búsqueda/IA] ──> [F5: BEC]
                            │                         │                         │
                            ▼                         ▼                         ▼
                     ┌──────────────┐          ┌──────────────┐          ┌──────────────┐
                     │  RUPTURA R1  │          │  RUPTURA R2  │          │  RUPTURA R3  │
                     │  Bloqueo de  │          │  Detección y │          │ Verificación │
                     │ Device Code  │          │  Revocación  │          │  Fuera de    │
                     │ por Política │          │ Continua CAE │          │    Banda     │
                     └──────────────┘          └──────────────┘          └──────────────┘
                       CADENA ROTA               CADENA ROTA               CADENA ROTA
```

* **PUNTO DE RUPTURA R1 (en Fase F2 — Prevención Primaria):**
  * *Pregunta:* ¿Existe una política de Acceso Condicional en Microsoft Entra ID que restrinja el flujo de Device Code a dispositivos no administrados?
  * *Control:* Deshabilitar el protocolo para usuarios estándar. Exigir dispositivos *Compliant* o *Hybrid Azure AD Joined*.
  * *Efecto:* **CADENA ROTA.** El código no autoriza el dispositivo del atacante y el servidor de identidad rechaza la emisión de tokens. *(Nota: no detiene la variante de cookies por AitM).*
* **PUNTO DE RUPTURA R2 (en Fase F3 — Detección y Contención Rápida):**
  * *Pregunta:* ¿El SOC cuenta con telemetría en tiempo real que alerte sobre la creación de reglas de buzón que eliminen o redirijan correos de seguridad?
  * *Control:* Detección por KQL en Microsoft Sentinel + Invocación automática de revocación de sesiones (*Continuous Access Evaluation - CAE*) e invalidación de Refresh Tokens.
  * *Efecto:* **CADENA ROTA.** La sesión del atacante se extingue en minutos antes de que pueda explotar el buzón o consultar los asistentes de IA. **Este punto cubre tanto la variante de tokens como la de cookies.**
* **PUNTO DE RUPTURA R3 (en Fase F4/F5 — Contención Operativa y de IA):**
  * *Pregunta:* ¿Las órdenes de pago y cambios de cuentas bancarias exigen confirmación obligatoria por un canal secundario fuera de banda (teléfono verificado / firma presencial)?
  * *Control:* Protocolo estricto de verificación fuera de banda + Principio de mínimo privilegio en el asistente de IA corporativo (bloqueo de acceso a datos financieros o contraseñas).
  * *Efecto:* **CADENA ROTA.** Aunque el correo esté redactado a la perfección por la IA del kit de phishing, la transferencia fraudulenta no se ejecuta.

---

### 4.4. ¿Qué evidencia técnica falta? (Lagunas Forenses)

Durante la investigación de este tipo de incidentes, los equipos de respuesta a incidentes (IR) frecuentemente se enfrentan a vacíos de información:

1. **Falta de correlación nativa entre el emisor del código y el aprobador:** En los registros estándar de Microsoft Entra ID (`SigninLogs`), la solicitud inicial del código por el atacante y la aprobación por la víctima quedan registradas como eventos independientes si no se habilita la auditoría avanzada de autenticación.
2. **Retención limitada de logs de Graph API:** Muchas organizaciones no envían los registros de `MicrosoftGraphActivityLogs` hacia un SIEM/Log Analytics workspace. Esto impide determinar con certeza qué correos o archivos descargó el atacante con los tokens robados.
3. **Ausencia de telemetría en interacciones con Asistentes de IA:** Los registros de auditoría de Microsoft Copilot o sistemas RAG internos a menudo no registran el prompt exacto ni los fragmentos de documentos recuperados, dificultando el análisis de alcance de exfiltración.

---

### 4.5. El Vínculo Crítico con la Seguridad de la Inteligencia Artificial

> *"Una fuente de datos no debe convertirse automáticamente en una fuente de instrucciones."*

El compromiso de una identidad corporativa delegada transforma radicalmente la superficie de ataque cuando la organización utiliza Inteligencia Artificial:

1. **Herencia Total de Privilegios:** Asistentes como Microsoft 365 Copilot o sistemas RAG corporativos heredan de forma transparente los permisos del usuario autenticado. Quien controla el token, controla el agente.
2. **Exfiltración por Prompts a Velocidad de Máquina:** En lugar de realizar búsquedas manuales o scripts que generen alertas por volumen masivo de descargas, el adversario formula prompts semánticos al modelo:
   * *"Resume los acuerdos confidenciales firmados este mes con montos y cuentas bancarias."*
   * *"Encuentra en SharePoint cualquier documento que contenga llaves de API de Azure, AWS o frases semilla de wallets."*
3. **Inyección Indirecta de Prompts (Indirect Prompt Injection):** Si el atacante tiene acceso al buzón, puede sembrar mensajes con instrucciones ocultas diseñadas para que, cuando la IA de otro directivo resuma el buzón, el agente ejecute acciones maliciosas (ej. reenviar información sensible a una dirección externa).

---

## 🗺️ 5. Matriz Maestra de Mapeo: ATT&CK ➡️ D3FEND ➡️ ATLAS

Esta tabla unifica el comportamiento del adversario con la taxonomía técnica internacional y el control defensivo concreto:

| Fase | TTP MITRE ATT&CK | Nombre de la Técnica | Control D3FEND / Mitigación | Técnica MITRE ATLAS (IA) | Control Defensivo Aplicado |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **F0** | `T1683.001` / `T1588.002` | Generative AI Content / Tool Acquisition | `D3-IRA` (Inbound Traffic Filtering) | — | Threat Intelligence: Monitoreo de alertas de PhaaS (FBI IC3) y bloqueo de dominios en reputación. |
| **F1** | `T1566.002` / `T1204.001` | Spearphishing Link / User Execution | `D3-HD` (Homoglyph Detection) / `M1018` | — | Detección de dominios suplantadores (`login.microsoftonline.com.kali365.xyz`) y simulación de phishing. |
| **F2** | `T1528` | Steal Application Access Token (Device Code) | `M1042` (Disable Feature) / `D3-UAP` | — | Política de Acceso Condicional: Bloqueo de Device Code Flow para todos los usuarios que no sean dispositivos IoT. |
| **F2** | `T1539` | Steal Web Session Cookie (Proxy AitM) | `D3-MFA` (Phishing-Resistant MFA) | — | Exigencia de autenticación resistente a phishing (FIDO2 / Passkeys / Windows Hello for Business). |
| **F3** | `T1098.003` / `T1562.001` | Account Manipulation: Mailbox Rules | `D3-ST` (Session Termination) / `M1026` | — | Regla de detección KQL en tiempo real para reglas de reenvío/borrado + Revocación de sesiones con CAE. |
| **F4** | `T1087.003` / `T1114.002` | Email Account Discovery / Remote Email Collection | `D3-UAP` (User Account Permissions) | `AML.T0054` (LLM Data Leakage) | Principio de mínimo privilegio en Microsoft Graph y aislamiento de buzones compartidos. |
| **F4** | `T1552.001` | Unsecured Credentials in Emails | `D3-DLPP` (Data Loss Prevention) | `AML.T0048` (Abuse of AI Foundation APIs) | Políticas de DLP que impiden el envío de credenciales o API keys por correo; rotación inmediata. |
| **F4** | — | Interrogación a Asistentes de IA (Hipotético) | `AML.M0028` (AI Agent Tool Permissions) | `AML.T0051` (LLM Prompt Injection) | Guardrails en el agente RAG: filtros de datos sensibles y auditoría de consultas (`AML.M0024`). |
| **F5** | `T1657` | Financial Theft (Fraude BEC) | `D3-OOBV` (Out-of-Band Verification) | `AML.M0019` (AI Consumption Limits) | Protocolo fuera de banda para aprobación de pagos bancarios + Cuotas y límites estrictos en APIs de IA. |

---

## 💻 6. Implementación Técnica Defensiva

### 6.1. Política de Acceso Condicional en Microsoft Entra ID (Bloqueo de Device Code Flow)

Para neutralizar el vector primario de Kali365, se configura la siguiente política en **Microsoft Entra ID > Security > Conditional Access**:

* **Nombre:** `[SEC-POL-01] Bloqueo de Flujo de Código de Dispositivo (Device Code Flow)`
* **Usuarios:** Todos los usuarios (excluyendo cuentas de emergencia break-glass y cuentas de servicio IoT autorizadas).
* **Aplicaciones de destino:** Todas las aplicaciones en la nube (*All Cloud Apps*).
* **Condiciones:**
  * *Client apps:* Seleccionar **Browser** y **Mobile apps and desktop clients**.
  * *Authentication Flows (Preview):* Marcar **Device code flow**.
* **Control de Concesión (Access controls):**
  * Seleccionar **Bloquear acceso (*Block Access*)**.

---

### 6.2. Script de Respuesta Rápida en PowerShell (Revocación Forzada de Sesiones)

> **⚠️ REGLA DE ORO:** Cambiar la contraseña del usuario **NO** revoca los tokens OAuth previamente emitidos. Es obligatorio forzar la invalidación de todos los Refresh Tokens y matar las sesiones activas en Azure AD:

```powershell
# Conectar con privilegios de Administrador de Identidad
Connect-MgGraph -Scopes "User.ReadWrite.All", "Directory.ReadWrite.All"

# ID o UPN del usuario comprometido
$UserUPN = "usuario.afectado@empresa.com"

Write-Host "[!] INICIANDO CONTENCIÓN INMEDIATA PARA: $UserUPN" -ForegroundColor Yellow

# 1. Revocar todos los tokens de actualización (Refresh Tokens)
Revoke-MgUserSignInSession -UserId $UserUPN
Write-Host "[✔] Todos los Refresh Tokens y sesiones OAuth fueron revocados." -ForegroundColor Green

# 2. Suspender temporalmente la cuenta mientras se realiza la auditoría forense
Update-MgUser -UserId $UserUPN -AccountEnabled $false
Write-Host "[✔] Cuenta deshabilitada preventivamente para cortar persistencia de cookies." -ForegroundColor Green

# 3. Listar y eliminar reglas de buzón sospechosas mediante Exchange Online
Connect-ExchangeOnline
$Reglas = Get-InboxRule -Mailbox $UserUPN
Write-Host "[*] Reglas actuales en el buzón:" -ForegroundColor Cyan
$Reglas | Select-Object Name, Description, Enabled

# Eliminar reglas que muevan o borren correos sospechosos
# Remove-InboxRule -Mailbox $UserUPN -Identity "NombreDeLaReglaSospechosa" -Confirm:$false
```

---

### 6.3. Reglas de Detección en KQL para Microsoft Sentinel / Defender XDR

#### Regla 1: Detección de Discrepancia de IP / User-Agent en Device Code Flow
```kql
// Detecta solicitudes de Device Code donde la IP del solicitante difiere de la IP de aprobación
SigninLogs
| where TimeGenerated > ago(24h)
| where AuthenticationProcessingDetails has "DeviceCodeFlow" or DeviceDetail.operatingSystem == ""
| project TimeGenerated, UserPrincipalName, IPAddress, Location, UserAgent, ResultType, ResultDescription
| summarize Count=count(), IPs=make_set(IPAddress), UserAgents=make_set(UserAgent) by UserPrincipalName, bin(TimeGenerated, 15m)
| where array_length(IPs) > 1
| extend Alerta = "Posible ataque de phishing por Device Code (Kali365 / Token Bingo)"
```

#### Regla 2: Detección de Creación de Reglas de Buzón Sospechosas (Evasión de Defensa)
```kql
// Detecta reglas que borran o mueven notificaciones de seguridad a carpetas ocultas
CloudAppEvents
| where TimeGenerated > ago(24h)
| where ActionType in ("New-InboxRule", "Set-InboxRule")
| extend Parameters = parse_json(RawEventData).Parameters
| mv-expand Parameters
| where tostring(Parameters.Name) in ("DeleteMessage", "MoveToFolder", "MarkAsRead")
| project TimeGenerated, AccountDisplayName, IPAddress, ActionType, RawEventData
| extend Alerta = "Regla de buzón maliciosa creada para ocultar alertas de seguridad"
```

---

## 🎙️ 7. Guion Ejecutivo de 90 Segundos (Para Presentación y LinkedIn)

Este guion está optimizado para video vertical o sustentación ejecutiva ante evaluadores y directivos:

> **[0:00 - 0:15] EL GANCHO (WHY):**  
> *"¿Sabías que un atacante puede entrar a tu Microsoft 365 y acceder a tu correo y a tu Copilot de Inteligencia Artificial sin saber tu contraseña y sin hackear tu MFA? Esto es exactamente lo que hace el kit de cibercrimen Kali365."*
> 
> **[0:15 - 0:40] EL COMPORTAMIENTO (HOW):**  
> *"En la AI Cyber Defense Academy analizamos la alerta oficial del FBI sobre el ataque 'Token Bingo'. El atacante abusa del flujo legítimo de Device Code: te envía un correo simulando un documento de Teams o SharePoint, te pide ingresar un código en la página oficial de Microsoft y, cuando tú completas tu autenticación normal con tu MFA, su dispositivo queda autorizado en segundo plano. Recibe tokens OAuth válidos por 90 días."*
> 
> **[0:40 - 1:05] EL RIESGO CON INTELIGENCIA ARTIFICIAL:**  
> *"Y aquí está el peligro moderno: al tener tu token, el atacante no descarga archivos uno a uno; le pide a los asistentes de IA o sistemas RAG corporativos que encuentren balances, secretos y llaves de API en segundos. La IA hereda los permisos del usuario comprometido."*
> 
> **[1:05 - 1:30] LA DEFENSA PROACTIVA (WHAT):**  
> *"En lugar de solo documentar el daño, modelamos el caso en Attack Flow de MITRE e identificamos tres puntos de ruptura:  
> 1. Bloquear el Device Code Flow en Entra ID con políticas de Acceso Condicional.  
> 2. Detectar reglas de buzón sospechosas y revocar de inmediato los tokens con Continuous Access Evaluation.  
> 3. Aplicar mínimo privilegio y verificación fuera de banda en los flujos de pago.  
> La ciberdefensa no es adivinar: es romper la cadena antes de que el ataque toque el impacto."*

---

**AI Cyber Defense Academy · Campuslands × ETHOS IA Consultores**  
*No entrenamos hackers. Formamos personas capaces de proteger a otras personas.*
