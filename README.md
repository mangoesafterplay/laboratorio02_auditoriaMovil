# 📱 Auditoría Móvil - Análisis Estático de Aplicaciones Android (APK)

Este repositorio contiene la evidencia del **Laboratorio Nº 02: Auditoría Móvil**, en el cual se realizó un **análisis estático de seguridad (SAST)** y detección de malware en aplicaciones Android utilizando la herramienta **Mobile Audit**, desarrollada en Django y desplegada con Docker.

---

## ✅ **Descripción del Proyecto**
- El objetivo principal fue auditar dos archivos **APK**:
  - **APK 1**: Presentó múltiples vulnerabilidades, permisos críticos y malas prácticas.
  - **APK 2**: Mostró un nivel de seguridad adecuado sin vulnerabilidades reportadas.
- Se utilizó **Mobile Audit** para:
  - Analizar permisos, componentes y actividades.
  - Detectar vulnerabilidades siguiendo **CWE** y **OWASP Mobile Top 10**.
  - Comprobar buenas prácticas de seguridad como SSL Pinning.
  - Identificar posibles cadenas sensibles, URLs y archivos con información crítica.
  - Generar un **reporte PDF** detallado del análisis.

---

## 🛠 **Herramienta Utilizada**
Se utilizó el proyecto **Mobile Audit** disponible en:
[https://github.com/OscarJimenezFlores/CursoAuditoria](https://github.com/OscarJimenezFlores/CursoAuditoria)

Características principales de **Mobile Audit**:
- Análisis estático (SAST) de archivos APK.
- Detección de vulnerabilidades categorizadas por severidad (**Critical, High, Medium, Low**).
- Identificación de **permisos**, **componentes exportados**, **archivos sensibles**, y **malware**.
- Integración con **MalwareDB** y **VirusTotal**.
- Exportación de resultados en **PDF**, **Markdown** y **CSV**.

---

## 🔍 **Resultados del Análisis**
- **APK 1 (Vulnerable):**
  - Total de hallazgos: **10,701**
  - Vulnerabilidades **Críticas**: 10
  - Permisos sensibles: `READ_EXTERNAL_STORAGE`, `USE_BIOMETRIC`, entre otros.
  - URLs sospechosas detectadas mediante **MalwareDB**.
  - Cadenas con posibles credenciales y direcciones IP.
- **APK 2 (Segura):**
  - No se identificaron vulnerabilidades ni hallazgos críticos.

El reporte PDF del primer análisis se encuentra en la carpeta **Reportes/**.

---

## 📜 **Cómo se realizó el análisis**
1. Clonación del proyecto y configuración del entorno con **Docker Compose**.
2. Levantamiento del servicio y creación de un usuario administrador.
3. Subida de los APKs desde la interfaz web de Mobile Audit.
4. Ejecución del análisis y revisión de resultados en el dashboard.
5. Exportación de reportes y documentación de evidencias.

---

## ✅ **Recomendaciones**
- Minimizar los permisos solicitados, aplicando el **principio de mínimo privilegio**.
- Validar componentes exportados y aplicar restricciones de seguridad.
- Implementar buenas prácticas como **ofuscación de código** y almacenamiento seguro de credenciales.
- Ejecutar análisis periódicos antes de publicar aplicaciones en **Google Play**.

---

### **Autor**
- Alumno: **Jesús Eduardo Ágreda Ramírez**