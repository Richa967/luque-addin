# Luque Charts para Excel y PowerPoint (Fase 6)

Complemento de panel lateral: toma una selección de Excel (o datos pegados) y **inserta el gráfico IBCS como imagen vectorial (SVG)** en la hoja o diapositiva.
Incluye cascada, columnas con varianza, apilado, small multiples, tabla, línea/área con proyección rayada, tarjetas (compacta/detallada),
comentarios con dato clave "▲ +9,7 % vs Plan" (flecha verde o roja según elijas favorable/desfavorable) y "Copiar datos".

## Instalar (Windows, una sola vez)
1. Instala Node.js LTS (nodejs.org).
2. Doble clic en `iniciar.bat` (deja la ventana abierta; acepta instalar el certificado local).
3. Crea una carpeta compartida, p. ej. `C:\LuqueAddin`, copia `manifest.xml` ahí y compártela (clic derecho > Propiedades > Compartir).
4. Excel/PowerPoint > Archivo > Opciones > Centro de confianza > Configuración > Catálogos de complementos de confianza: agrega `\\TU-PC\LuqueAddin`, marca "Mostrar en el menú".
5. Reinicia Office > Insertar > Mis complementos > CARPETA COMPARTIDA > Luque Charts.

## Uso
Excel: selecciona el rango con encabezados > "Usar selección de Excel" > ajusta tipo/comentarios > "Insertar en el documento".
PowerPoint: pega la tabla (desde Excel) > "Usar datos pegados" > "Insertar".
Pendiente para distribución: cambiar `localhost:3000` y la URL de soporte del manifest por tu dominio HTTPS.
