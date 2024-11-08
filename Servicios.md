# Documentación de la API:
La API "Document Generation API" de Adobe será utilizada para la creación de los boletines.

---

## Endpoint 1:

- **URI**: (ubicación de donde tendremos la api)
- **Métodos**: POST
- **Descripción**: Este endpoint permite generar documentos (en formato PDF o Word) a partir de una plantilla que contiene etiquetas de marcador de posición. Los datos dinámicos proporcionados en formato JSON reemplazarán las etiquetas en la plantilla, generando un documento final.

### Parámetros de Entrada
| Parámetro |  Tipo  | Obligatorio | Descripción               |
|-----------|--------|-------------|---------------------------|
| Template  | String |Sí           |La ubicación del archivo de la plantilla, que puede ser un ID o una URL. El archivo debe ser de tipo Word (docx) u otro formato compatible.|
| Data      | Object |Sí           |Objeto JSON que contiene los datos dinámicos que se insertarán en la plantilla. El objeto debe coincidir con los tags definidos en la plantilla.|
| Locale    | String |No           |Idioma en el que se desea la creación del documento.|
| FileFormat| String |No           |Formato en el que se desea que se genere el archivo, puede ser docx o pdf.|

### Respuesta
- **Código 200**: Success. Devuelve URL para hacer descarga del boletín.
- **Código 404**: Error. Detailed error message here.


```json
{
    "status": "success",
    "documentUrl": "https://adobe.io/document_id/download"
}


