# Gestoría DataSync - Normalizador de Datos Vibe

Una Single Page Application (SPA) moderna, diseñada sin frameworks de JavaScript complejos, especializada en el procesamiento y normalización de textos desestructurados (emails crudos) para convertirlos a Contratos JSON estrictos, preparados para consumo por APIs REST y automatizaciones.

## 🎯 Caso de Uso

Las gestorías a menudo reciben notificaciones por correo electrónico de los clientes solicitando trámites, enviando documentos, o haciendo consultas. El texto es variable, está desordenado y no sigue un formato procesable por máquinas.

Esta herramienta toma ese texto raw y, aplicando lógicas heurísticas implementadas en Vanilla JavaScript, extrae los componentes para amoldarse a un contrato de negocio estricto, manejando alertas de seguridad sobre información sensible y rutinas de recuperación para aquellos datos de carácter crítico que se hayan omitido.

## ⚙️ Características

- **Diseño "Vibe" Profesional**: Construido con Tailwind CSS. Sistema de layout dividido con acentos en colores corporativos que inspiran confianza, resaltador de alertas de estado y animaciones fluidas (CSS puro).
- **Procesamiento de NLP Simplificado**: Analiza text-area inputs en busca de variables y tokens.
- **Flujos de Recuperación Integrados**: Si el validador determina que campos requeridos de forma estricta (como el `nombre_cliente` o `tipo_tramite`) no están presentes en el texto, interrumpe el renderizado e invoca un Modal/Overlay con formulario para su resolución humana.
- **Alertas Avanzadas**: Reconoce menciones orientadas a riesgo mediante Expresiones Regulares (ej. presencias de las palabras `"Hacienda"`, `"Deuda"` o un importe fiscal superior a `10.000€`) disparando el flag *Revisión Humana Requerida*.
- **Contrato JSON**: Genera en visor un modelo JSON parseado con *syntax highlighting*, inyectando de forma asíncrona sus atributos de Traza UUID y Timestamps bajo norma `ISO 8601`.
- **Logs Operativos**: Auditoría en tiempo real en la propia UI sobre los algoritmos que determinaron o denegaron un estado.

## 🚀 Tecnologías

- **HTML5:** Marcado semántico.
- **Tailwind CSS (CDN):** Framework de estilos utility-first para diseño responsivo y "vibe".
- **Vanilla JavaScript:** Control del DOM y algoritmos de extracción (ES6+).
- **Lucide Icons:** Para la iconografía vectorial. 

## 📦 Estructura del Contrato JSON resultante

El JSON originado por el aplicativo se rige a este esquema:

```json
{
  "tipo_tramite": "alta_autonomo | baja_autonomo | cambio_domicilio | certificado | consulta",
  "email_contacto": "john@doe.com",
  "nombre_cliente": "John Doe",
  "prioridad": "alta | media | baja",
  "attachments": ["documentos_adjunto.pdf"],
  "metadata": {
    "trace_id": "8a7c29be-e4...",
    "timestamp": "2024-11-28T18:00:00.000Z"
  }
}
```

## 🛠️ Instalación y Uso

Dado su carácter de *Single Page Application* ejecutada 100% Client-Side, no se requieren dependencias de compilación ni servidores intermedios de desarrollo como Node.js. 

1. Clona el repositorio.
2. Abre el fichero `index.html` en tu navegador moderno de preferencia (Edge, Chrome, Safari o Firefox).
3. Prueba ingresando texto de ejemplo desordenado en el *Textarea* de la izquierda y haz clic en "Normalizar Datos".
