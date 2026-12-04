# Categoría de los hallazgos en el reporte HTML

El reporte HTML muestra el archivo y la línea de cada hallazgo. Para registrar una excepción en `.titvoignore.yml`, Titvo también exige la categoría exacta del hallazgo consolidado y distingue mayúsculas de minúsculas. Si el reporte muestra los tres valores juntos, quien revise el hallazgo puede registrar la excepción con los datos del mismo escaneo.

## Cambio propuesto

En [titvo-issue-report-aws](https://github.com/KaribuLab/titvo-issue-report-aws), mostrar un campo **Categoría** junto a **Archivo** y **Línea** en cada hallazgo que incluya ese dato. Usar el valor de `category` del hallazgo consolidado, sin traducirlo ni normalizarlo, y renderizarlo como texto escapado.

Si el evento que recibe el generador todavía no incluye `category`, propagarlo como campo opcional desde el productor del reporte.

## Criterios de aceptación

- Un hallazgo con categoría `Cryptography` muestra exactamente `Cryptography` junto a su archivo y línea.
- Un hallazgo sin categoría conserva su presentación y el reporte se genera correctamente.
- Una prueba del generador cubre ambos casos.

[Política de excepciones de Titvo](https://github.com/KaribuLab/titvo-agent-aws/blob/1d70caa0430df0c4c01feabda8df8757ae963936/docs/accepted-exceptions.md)
