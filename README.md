Exportamos ficheors excel desde origen. 

### 📋 EDA Diagnóstico de los factores asociados a las desvinculaciones de personal
Evaluación de factores relaciones a la desvinculación de personal 🗿🗿 del último ejercicio fiscal.

### 📋 Descripción

El proyecto se desarrolla siguiente la metodología de Análisi, limpieza y exporación de datos con la finalidad de obtener insights valiosos que permitan comprender las motivaciones de los ex-empleados de la empresa para sugerir áreas de control y mejora para ser evaluador por el equipo de recursos humanos 

🗂️ JC_EDA_basicExcel
├── data/ # Datos en csv y excel  de fuente  y libro excel con EDA
├── README.md # Descripción del proyecto

### Requisitos

Microsoft excel 
Power Pivot
extensión Data Analisis excel
cuenta Github

### 📊 Diccionario de Datos

El conjunto de datos final consta de información demográfica, laboral y encuestas de satisfacción de los empleados. 
Con un tamaño de 24 columnas x  4411 registros. 
Tras la limpieza y el cruce de tablas, las columnas principales son:

| Columna | Descripción | Tipo de Dato |
| :--- | :--- | :--- |
| **EmployeeID** | Identificador único de cada empleado *(Clave primaria)* | Numérico |
| **Attrition** | Indica si el empleado abandonó la empresa (Yes/No) - *Variable Objetivo* | Texto |
| **Age** | Edad del empleado | Numérico |
| **BusinessTravel** | Frecuencia de viajes de negocios | Texto |
| **Department / JobRole** | Departamento y Rol del empleado en la empresa | Texto |
| **DistanceFromHome** | Distancia desde el hogar al trabajo (en km) | Numérico |
| **Education / EducationField** | Nivel (1 a 5) y Campo de educación | Numérico / Texto |
| **Gender / MaritalStatus** | Género y Estado Civil del empleado | Texto |
| **MonthlyIncome** | Ingreso mensual (Salario) | Numérico |
| **NumCompaniesWorked** | Número de empresas previas en las que ha trabajado | Numérico |
| **PercentSalaryHike** | Porcentaje de incremento salarial en el último año | Numérico |
| **TotalWorkingYears** | Años totales de experiencia laboral acumulada | Numérico |
| **YearsAtCompany** | Años laborando en la empresa actual | Numérico |
| **YearsSinceLastPromotion** | Años transcurridos desde el último ascenso | Numérico |
| **YearsWithCurrManager** | Años trabajando con el gerente actual | Numérico |
| **EnvironmentSatisfaction** | Satisfacción con el entorno laboral (1=Baja, 4=Muy Alta) | Numérico |
| **JobSatisfaction** | Nivel de satisfacción laboral (1=Baja, 4=Muy Alta) | Numérico |
| **WorkLifeBalance** | Conciliación vida personal/laboral (1=Mala, 4=Muy Buena) | Numérico |

> *Nota: Las variables `EmployeeCount`, `Over18` y `StandardHours` fueron eliminadas durante la fase de limpieza por tener varianza cero (valores constantes para todos los registros).*


#### 1. Columnas eliminadas:

| Columna          | Valores Únicos |
| :---             | :---           |
| `EmployeeID`     | 1              |
| `Over18`         | Y              |
| `StandardHours`  | 8              |


Control de NA en data

Dos columnas cuentan con valores NA:
- NumCompaniesWorked
- Total working years

#### 2. Conversión en Tabla 

Se convierte en tabla la data principal 

#### 3. Importación de datos y Combinar tablas

Se importa la información de las columnas de data_dictionary. Se transforma la data para poder consultarla. 

Se importa datos de la CSV encuestas de satifacción. 

EnvironmentSatisfaction 25
JobSatisfaction 20
WorkLifeBalance 38


#### 4. Tratamiento de Valores Nulos


Se crean dos columnas para poder realizar los filtros de los NA en esas filas y se completa con ceros.	
    NumCompaniesWorkedNA
    TotalWorkingYearsNA

En lugar de eliminar registros y con el objetivo de conservar la integridad de la base de datos, se optó por un enfoque conservador para el tratamiento de los valores nulos (NA). 

Se crearon dos columnas adicionales para dejar identificados los registros que originalmente eran NA, y en las columnas originales se reemplazaron las celdas vacías con el valor numérico **0**. 

Este mismo criterio se aplicó a los datos de las encuestas de satisfacción. Dado que la escala de valoración de las encuestas va del 1 al 4 y no existe una respuesta "0", asignar este valor a los nulos funciona como una nueva categoría ("Sin respuesta"). Esto permite mantener rastreado cualquier comportamiento o patrón en estos registros específicos, sin tener que excluir información válida y valiosa del resto del perfil de los empleados.

Se limpia el campo Employee ID. que será por el cual se combinaran los datos.

#### 5. Combinar data - buscarx
Combinamos datos , de 'fichero encuentas' hacia 'general_data'. 




### 📊 Resultados y Conclusiones

En el conjunto de 4410 empleados del último año fiscal. se observa una tasa de abandono del 16%.

Evaluaremos  posibles causas y perfiles que pueden estar influyendo en la decisión de abandonar la empresa. 

Hallazgo 1: Perfil Demográfico y Económico de la Fuga de Talento
Al evaluar las variables numéricas contra nuestra métrica objetivo (Attrition), identificamos un patrón claro en el perfil del empleado que abandona la empresa:

#### Factor Edad #:
 La media de edad de los empleados que rotan es de 33.6 años, significativamente menor (casi 4 años de diferencia) que la de los empleados que permanecen en la compañía (37.5 años). 

 El 11% de los abandonos de la empresa están liderados en por un 4% entre los 18 y 27 años , y un 7% de 27 a 37.
 
 Esto sugiere un reto importante en la fidelización del talento joven o en etapas medias de su carrera.

 Podría deberse a un comportamiento social, o tmabien influenciado por un factor salarial.

 Tambien se descarta que sea un % por ciclo de vida laboral, ya que en el grupo de 58 a 67 años solo tenemos al 1,97% de empleados , de los cuales 0,34% del total global son los que han abandonado la compañía. 


#### Factor Viajes #:

Proporcionalidad directa: Existe una tendencia clara donde, a mayor exigencia de desplazamiento, mayor es la fuga de talento.

Los datos: Los empleados que no viajan (Non-Travel) presentan una base de rotación muy baja y estable del 8.00%. Esta cifra casi se duplica en los que viajan raramente (14.96%) y se dispara a niveles críticos en los empleados que viajan frecuentemente (Travel_Frequently), alcanzando un 24.91%.

Interpretación de negocio: Prácticamente 1 de cada 4 empleados sometidos a viajes constantes decide abandonar la empresa. Esto se puede deber a  un fuerte desgaste físico/mental (burnout) o una incompatibilidad con la conciliación laboral y familiar (Work-Life Balance), convirtiendo los viajes frecuentes en uno de los principales focos rojos de retención para la compañía.

Influye la edad ?  - Si,   principalmente en el rango sensible de 28 a 37 años. Sin embargo tambien afecta a los rangos de edades entre 48-67 donde los viajes afecta directamente al abandono. 

#### Área de trabajo

Observamos mayor rotación, sobre el 30% , entre el personal  de recursos humanos vs otros departamentos que rondan el 15%  con respecto a su área. 

#### Distancia al trabajo

La distancia al trabajo llega a ser de 29km. Asi mismo, nO se observa diferencias en las agrupaciones entre 5 , 10, 15 y más kilómetros, guardando siempre una relación 16% de abandonos en trodos ellos. 
Una observación curiosa es que las personas que se encuentran a más de 20km tienen una tasa mucho menor ( entre 11 y 12% de abandono). 

#### Promociones

Entre las personas que han abandonado la empresa, suelen haber tenido promociones hace 1 o 2 años , cayendo notablemente los % de abandono a partir del tercer año, existiendo un pico a los 7 años de haber sido promocionado. 

#### Nivel de estudios. y Education field

No parece haber relación entre el nivel de estudios y una mayor tasa de abandono que ronda en la mayoría de áreas el 16%.

Sin embargo el area de estudios que tiene más impacto ( del 40% ) en el área de recursos humanos sobre el total de personal, que es un equipo reducido en la empresa representando el 4%.

#### Job Role & Job level.

El nivel de trabajo no muestra diferencias en las tasas de abandono, sin embargo el Job Role tiene una tasa alta en el caso de los Research Directors , seguido del research Scientist. 

Estos principalmente se concentran en los que tienen entre 28 y 37 años.
del total abandonos de este grupo los que llevan entre 1 y 3 años suman  el 42% de su grupo y el otro 40% entre los que llevan 4 y 5 años en la empresa. 

Sería conveniente revisar un programa de fidelización del empleado considerando qeu estas áreas suelen tener una curva de aprendizaje larga que implica tiempo de capacitación. 

#### Marital state

El estado marital de los trabajadores tiene una relación directa con la tasa de abandono, siendo el 50% de este grupo y representando un total del 30% de los trabajadores.

Este grupoo muestra una salida de la empresa constante incluso hasta los 10 años de antiguedad en la empresa. 
Se deberia evaluar el tiempo que este grupo de personas dedica al trabajo, ya que por disponibilidad, muchas veces son trabajadores que realizan horas extras, llegando a saturarse en algun momento pese a tener muchos años trabajando. 


#### Salario y Aumentos. 

El 70% de la plantilla  se encuentra ganando salarios por debajo de 70K. 

Asi destacan dos rangos entre 20 y 30K  con el 24% de los abandonos y 40-50k con 15%. 
En este grupo la edad principal es del tramo de 28 a 37. Siendo estos usualmente perfiles de profesionales que suele tener entre 1 y 2 años de experiencias en el tramo de 20a 30k y 7 a 5 a 10 años de experiencia en 40 y 50k. 

Se debería corroborar si esta fuga de personas con experiencia se debe a un gap entre el salario del mercado, ya que este grupon ha recibido incrementos salariales entre el 11 y el 14% principalmente, siendo incluso promocionados hace menos de 1 año. 


### Environment, job satisfaction and life balance.

El grupo que ha abandonado la empresa expresa un grado de satisfacción general del 56% , con 10 puntos por debajo de la media del resto de empleados. 


### Conclusiones 

Basados en el analisis de este conjunto de datos, vemos que los principales factores que influyen en la salida de personal de la empresa estan vinculados fuertemente a factores de movilización  y  edad , enfocada principalmente en el rango de 28 a 37 que coincide  socialmente con  el inicio de una etapa de madurez profesional. Se recomienda revisar ambos apartados  para evaluar los puntos de control par avitar la perdida de talento 'maduro' en conocimientos de la organización. 

