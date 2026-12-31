# Proyecto Clase 8 · Distribuidora Solmar

Análisis de calidad de datos y desempeño comercial de **Distribuidora Solmar** (rol: Ana, Ventas) correspondiente al periodo **julio–septiembre de 2026**, apoyado en IA y verificado manualmente.

## Contenido del repositorio
- `Proyecto_Clase8_Solmar_Ana.docx`: Documento final con auditoría de la tabla, gráfica por región, resumen para dirección, separación de datos vs. suposiciones, verificación manual y anexo con la consulta a Gemini.
- `AIF_C08_Proyecto_Material_Ventas_v1.xlsx`: Base de ventas analizada (opcional si decides incluirla).

## Hallazgos principales
- **Totales mensuales (sin el monto atípico `V-3151` por confirmar):** Julio **$707,500**, Agosto **$686,000**, Septiembre **$675,800**.
- **Qué esconde el total:** Aunque el volumen general parece estable, la región **Norte cayó −82%** (de $257,600 en julio a $46,500 en septiembre), mientras el resto de las regiones creció 40%.
- **Calidad de la tabla:** Se identificaron duplicados (`V-3160`), inconsistencias de formato (`norte` → `Norte` en `V-3106`), registros fuera de periodo (`V-3099`), montos vacíos (`V-3127`), salto de folio (`V-3100`), ventas `Sin asignar` en Norte y un valor atípico extremo (`V-3151` por $301,000) dejado por confirmar sin modificar el monto.

## Estructura del documento
1. **Calidad de la tabla:** Problemas detectados, decisión y acción aplicada.
2. **Gráfica:** Evolución de ventas por región (eje en cero, Norte resaltado).
3. **Párrafo para la dirección:** Hallazgo clave, acción inmediata y criterio de éxito a 30 días.
4. **Dato y suposición:** Contraste entre evidencia directa de la tabla e hipótesis por validar.
5. **Mi revisión:** Verificación de totales contra la tabla original y comparación con la respuesta de Gemini.
6. **Anexo:** Prompt enviado y análisis completo generado por Gemini.
