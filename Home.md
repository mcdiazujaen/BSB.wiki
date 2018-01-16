# Buscador semántico biomédico

ENTRADA: 
  Texto en formato plano (un expediente médico, un artículo)

PROCESAMIENTO:
* Reconocimiento de entidades médicas
  * Freeling-Med/Perceptron
  * SNOMED/UMLS/MEDLINE
* Enriquecimiento (para cada entidad, una ficha con información):
  * Bibliografía (de SCIELO/IBECS)
  * Bibliografía (de Google Scholar)
  * Datos del término (de las ontologías médicas)
  * Enlaces de interés (de Google API)
