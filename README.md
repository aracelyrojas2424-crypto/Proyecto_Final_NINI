# Fuera del aula y del mercado laboral

## Brechas socioeconómicas y territoriales de los jóvenes NINI en el Perú, 2024

**Autor(a):** Ureta Rojas Aracely Shinnae  
**Curso:** Ofimática para Economistas — R Studio  
**Institución:** Universidad Nacional del Centro del Perú  
**Fuente de datos:** Instituto Nacional de Estadística e Informática (INEI), ENAHO 2024.

---

## 1. Descripción del proyecto

Este proyecto desarrolla un Análisis Exploratorio de Datos sobre la población joven de 15 a 29 años que no estudia ni trabaja, conocida como población NINI. El objetivo es identificar diferencias personales, educativas, económicas, digitales y territoriales vinculadas con esta condición.

La variable principal es **`nini`**, que toma el valor de 1 cuando el joven no asiste actualmente a una institución educativa y tampoco se encuentra ocupado, y 0 cuando estudia, trabaja o realiza ambas actividades.

## 2. Pregunta general

**¿Qué características personales, educativas, económicas, digitales y territoriales se relacionan con la condición NINI entre los jóvenes peruanos de 15 a 29 años durante 2024?**

## 3. Fuente oficial

Los datos provienen de la **Encuesta Nacional de Hogares sobre Condiciones de Vida y Pobreza (ENAHO) 2024**, elaborada por el INEI.

Se integran cuatro fuentes:

- Módulo 200: características de los miembros del hogar.
- Módulo 300: educación y uso de internet.
- Módulo 500: condición de actividad laboral.
- Sumaria: pobreza, vulnerabilidad y características económicas del hogar.

Portal oficial de microdatos del INEI:

<https://proyectos.inei.gob.pe/microdatos/>

## 4. Unidad de análisis

La unidad de análisis es la persona joven de 15 a 29 años que es residente habitual del hogar entrevistado por la ENAHO 2024.

## 5. Variables analizadas

| Dimensión | Variable | Descripción |
|---|---|---|
| Dependiente | `nini` | 1: no estudia ni trabaja; 0: estudia o trabaja |
| Demográfica | `sexo` | Hombre o mujer |
| Ciclo de vida | `grupo_edad` | 15–17, 18–24 y 25–29 años |
| Educativa | `nivel_educativo` | Nivel educativo máximo aprobado |
| Territorial | `area` | Urbana o rural |
| Territorial | `region_natural` | Costa, Sierra, Selva o Lima Metropolitana |
| Económica | `condicion_pobreza` | Pobre o no pobre |
| Económica | `vulnerabilidad` | Clasificación socioeconómica ampliada |
| Digital | `usa_internet` | Uso de internet durante el mes anterior |
| Familiar | `estado_civil` | Situación conyugal resumida |
| Familiar | `tamano_hogar` | Número agrupado de miembros del hogar |

## 6. Procesamiento realizado

El flujo de trabajo comprende:

1. Importación de archivos oficiales en formato Stata.
2. Verificación de variables y llaves.
3. Selección de jóvenes de 15 a 29 años.
4. Identificación de residentes habituales.
5. Unión de módulos mediante las llaves `conglome`, `vivienda`, `hogar` y `codperso`.
6. Construcción de la condición NINI.
7. Recodificación de variables analíticas.
8. Diagnóstico de valores faltantes.
9. Estimación ponderada con el factor de expansión de ENAHO.
10. Construcción de tablas y gráficos con `ggplot2`.

## 7. Estructura del repositorio

```text
Proyecto_Final_NINI/
│
├── data/
│   ├── README_DATOS.md
│   ├── enaho01-2024-200.dta
│   ├── enaho01a-2024-300.dta
│   ├── enaho01a-2024-500.dta
│   ├── sumaria-2024.dta
│   └── base_nini_limpia_2024.dta
│
├── figures/
│   ├── collage_graficos.png
│   ├── 01_condicion_actividad.png
│   ├── 02_nini_sexo_edad.png
│   ├── 03_nini_educacion.png
│   ├── 04_nini_pobreza_area.png
│   ├── 05_nini_internet_sexo.png
│   ├── 06_nini_region.png
│   └── grafico_analisis_final.png
│
├── resultados/
│   ├── tablas en CSV
│   └── conclusiones_finales.txt
│
├── scripts/
│   ├── EDA.R
│   └── 04_analisis_final.R
│
├── README.md
├── TEXTO_LINKEDIN_GENERADO.txt
└── Proyecto_Final_NINI.Rproj
```

## 8. Parte 1: análisis exploratorio

El archivo `scripts/EDA.R` genera:

- Estadísticas descriptivas generales.
- Tasa ponderada nacional de jóvenes NINI.
- Cruces con sexo, edad, educación, pobreza, área, internet, región, estado civil y tamaño del hogar.
- Seis gráficos individuales.
- El collage solicitado por el docente.
- Una base limpia para la Parte 2.

### Collage

![Collage del análisis exploratorio](figures/collage_graficos.png)

## 9. Parte 2: pregunta de análisis final

**¿Cómo se combinan el sexo, la condición de pobreza y el área de residencia en la condición NINI de los jóvenes peruanos?**

El archivo `scripts/04_analisis_final.R` estima el porcentaje NINI para cada combinación de:

- Sexo.
- Condición de pobreza.
- Área urbana o rural.

También identifica el grupo con el porcentaje más alto, el grupo con el porcentaje más bajo y la brecha descriptiva entre ambos.

<!-- INICIO_RESULTADOS_AUTOMATICOS -->

Ejecute `scripts/04_analisis_final.R` para insertar aquí los resultados exactos.

<!-- FIN_RESULTADOS_AUTOMATICOS -->

## 10. Limitaciones

- La ENAHO es una encuesta por muestreo; por ello se utilizan factores de expansión y variables del diseño muestral.
- La condición NINI describe una situación observada durante el periodo de referencia de la encuesta.
- Los cruces muestran asociaciones descriptivas, no efectos causales.
- No trabajar puede incluir desempleo e inactividad por razones heterogéneas, como búsqueda de empleo, cuidado no remunerado, enfermedad u otras circunstancias.
- Los valores faltantes dependen de la aplicabilidad y respuesta de cada pregunta.

## 11. Reproducción

1. Descargar los cuatro archivos oficiales de ENAHO 2024.
2. Colocarlos dentro de `data/`.
3. Abrir `Proyecto_Final_NINI.Rproj`.
4. Ejecutar `scripts/EDA.R`.
5. Ejecutar `scripts/04_analisis_final.R`.
6. Revisar `figures/`, `resultados/` y este `README.md`.
7. Subir el repositorio a GitHub.
8. Publicar `figures/grafico_analisis_final.png` en LinkedIn o X.

## 12. Referencias

Instituto Nacional de Estadística e Informática. (2024). *Encuesta Nacional de Hogares sobre Condiciones de Vida y Pobreza 2024*. Sistema de Microdatos del INEI.

Instituto Nacional de Estadística e Informática. (2025). *Perú: indicadores de educación según departamentos*. Información sobre jóvenes de 15 a 29 años que no estudian ni trabajan.
