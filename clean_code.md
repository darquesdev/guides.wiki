[bad]: (https://github.com/darquesdev/guides/blob/master/img/bad.png) "Mal"
[good]: (https://github.com/darquesdev/guides/blob/master/img/good.png) "Bien"


# Guía de desarrollo Java

#### 0. Análisis estático de código

**Pregunta**: ¿Confirmado que no tienes errores bloqueantes ni críticos en SonarLint? 

* Enchufa el f*** SonarLint y dale amor!

#### 1. [Regla del Boy Scout](#toc_11)

**Pregunta**: ¿Después de tu cambio, el código está mejor o peor que al principio?

*"Deja el campamento más limpio de como lo encontraste"*

#### 2. [Nombres con sentido](#toc_12)

**Pregunta**: ¿Has elegido un nombre que explique...: por qué existe; qué hace (propósito); y cómo es usada?

* Usar nombres con sentido, que revelen la intención, prununciables y buscables
* Para una clase debemos usar sustantivos *(Cell, Product, Client)*
* Para nombrar una función usamos verbos *(isAvailable(), setLastName())*

#### 3. [Funciones](#toc_13)

**Pregunta**: ¿Estás seguro de que no se puede reducir el número de cosas que hace, las líneas que tiene y los argumentos de entrada? 

* Tiene que ser pequeña (como máximo 20 líneas)
* Una función hace una única cosa y tiene que hacerla bien
* Usar nombres descriptivos, no te asustes si llegan a ser gigantes
* Cuantos menos argumentos tenga mejor (0 menor que 1!)
* Usar *"argumentos de salida"* en lugar de devolver algo confuso (void)
* No recibir booleanos como argumentos (crea otra función)
* No deben tener efectos secundarios

#### 4. [Comentarios](#toc_14)

**Pregunta**: ¿Estás seguro de que no puedes puedes expresar esa idea en el código? 

* No comentes un mal código, reescríbelo!
* Explícate con el código. Los comentarios suelen compensar nuestra incapacidad de hacerlo correctamente
* Difícil mantenimiento. Mejor no tener comentarios a comentarios desactualizados
* Evitar comentarios redundantes (autogenerados?), comentados y confusos
* La verdad sólo puede ser encontrada en un lugar: El código :)

#### 5. [Formato](#toc_15)

**Pregunta**: ¿Puede leerse de arriba a abajo y no va a romper el formato del resto del equipo? 

* Funciones dependientes verticalmente cerca
* Variables se declaran tan cerca de su uso como sea posible
* Indentación (Eclipse code formatter)
* Lo imprescindible es que todo el equipo siga las mismas reglas

#### 6. [Objetos y estructuras de datos](#toc_16)

**Pregunta**: ¿Estás utilizando un objeto o una estructura de datos?, ¿has sido consecuente? 

* Podemos elegir si usar objetos o estructuras de datos. No mezclar
* Objetos: esconden sus datos y exponen funciones que permitan manipularlos. Comportamiento en clases hijas
* Las estructuras exponen datos. El comportamiento está en la clase padre
* Ley de Demeter: Nunca hablar con extraños *(ctxt.getOptions().getScratchDir().getAbsolutePath())*

**Nota**: Si siempre usas estructuras de datos con lenguaje procedural tendrías que plantearte por qué programas con un OOP como Java

#### 7. [Procesar errores](#toc_17)

**Pregunta**: ¿Estás seguro de que es una excepción y que sabes qué hacer con ella?, si te has decidido a manejarla, ¿lo has hecho aparte de la lógica y has informado como es debido?

* Las excepciones son cosas que nunca tuvieron que haber pasado, nunca controlar el flujo con ellas
* Usar excepciones en lugar de devolver códigos de error
* Captura excepciones cuando sepas qué hacer con ellas sino deja que se "eleven"
* Opta por *Unchecked Exceptions*. Son menos intrusivas y elige cuáles quieres manejar
* Extrae el manejo de errores a otra función (el manejo de errores ya es una cosa y no queremos violar el SRP)
* Escribir los *try-catch-finally* al principio
* Cada excepción debe contener la información necesaria para determinar cuál fue el error (contexto!)
* Al capturar una excepción o bien relánzala o inclúyela en el log (NUNCA ambas)
* Evitar devolver **Null** *(Optional, emptyList())*. Nunca pasar **Null** como parámetro
* Envolver las excepciones de librerías de terceros *(RegistroElectronico, @firma)*

#### 8. [Límites](#toc_18)

**Pregunta**: ¿Has utilizado tu lenguaje de dominio para ponerte en contacto con un servicio externo?, ¿podrías crear un "doble" del servicio? 

* Crear una Interfaz para relacionarse con un API externa utilizando nuestro lenguaje de dominio
* Crear adaptadores para código que aún no existe


#### 9. [Pruebas de unidad](#toc_19)

**Pregunta**: ¿Puedes demostrar la funcionalidad que "aportas" con un test automático?, ¿has utilizado un test unitario o de integración?

* Se debe dar la misma importancia al código de test que al de producción
* Los tests permiten que el código de producción se pueda modificar sin temor a introducir nuevos errores, asegurando su mantenibilidad
* **FIRST**
  * **Fast**: Se deben ejecutar rápido y muy a menudo
  * **Independent**: Las condiciones de un test no deben depender de un test anterior
  * **Repeteable**: Se deben poder ejecutar en cualquier entorno
  * **Self-Validating**: El propio test debe decir si se cumple o no, no debe hacer falta realizar comprobaciones posteriores al test
  * **Timely**: Los tests se deben escribir en el momento adecuado, que es justo ante de escribir el código de producción, lo que permite escribir código fácilmente testeable

#### 10. [Clases](#toc_20)

**Pregunta**: ¿Estás seguro de que esta clase no podría tener menos responsabilidades y de que has escogido un nombre acorde a tal propósito?, ¿no son muchas líneas?, ¿es fácil probarla?

* Deben ser pequeñas (200 líneas debería ser suficiente)
* Deben tener las mínimas responsabilidades posibles *(SRP)*. "Sólo una razón para cambiar"
* Debería poder probarse con un test unitario: Alta cohesión y débil acoplamiento
* Favorecer el uso de interfaces por delante de clases concretas
* Empaquetar funcionalidades o grupos de cambios relacionados

## 1. Regla del Boy Scout

Como programadores, debemos seguir el lema de los *Boy Scout*, *“deja el campamento más limpio de como te lo encontraste”*. El código siempre puede mejorar. Si podemos, **debemos refactorizar el código para dejarlo todavía más limpio y simple que antes**.

## 2. Nombres con sentido

### Usar nombres que revelen las intenciones

*Mal* ![Mal][bad]

```java
int d; // elapsed time in day
```

*Bien* ![Bien][good]

```java
int elapsedTimeInDays;
int daysSinceCreation;
int daysSinceModification;
int fileAgeInDays;
```

*Mal* ![Mal][bad]

```java
public List<int[]> getThem() {
	List<int[]> list1 = new ArrayList<int[]>();
	for (int[] x : theList)
	if (x[0] == 4)
		list1.add(x);
	return list1;
}
```

*Bien* ![Bien][good]

```java
public List<Cell> getFlaggedCells() {
    List<Cell> flaggedCells = new ArrayList<Cell>();
        for (Cell cell : gameBoard)
            if (cell.isFlagged())
                flaggedCells.add(cell);
        return flaggedCells;
}
```

### Evitar la desinformación

*Mal* ![Mal][bad]

```java
    int a = l;
    if (O == l)
      a = O1;
    else
     l = 01;
```

### Realizar distinciones con sentido

*Mal* ![Mal][bad]

```java
public static void copyChars(char a1[], char a2[]) {
    for (int i = 0; i < a1.length; i++) {
        a2[i] = a1[i];
    }
}
```

*Bien* ![Bien][good]

```java
public static void copyChars(char source[], char destination[]) {
    for (int i = 0; i < source.length; i++) {
        destination[i] = source[i];
    }
}
```
### Usar nombres que se puedan pronunciar

*Mal* ![Mal][bad]

```java
  class DtaRcrd102 {
   private Date genymdhms;
   private Date modymdhms;
   private final String pszqint = "102";
  /* ... */
};
```

*Bien* ![Bien][good]

```java
  class Customer {
   private Date generationTimestamp;
   private Date modificationTimestamp;;
   private final String recordId = "102";
   /* ... */
};
```
### Usar nombres que se puedan buscar

*Mal* ![Mal][bad]

```java
for (int j=0; j<34; j++) {
   s += (t[j]*4)/5;
};
```

*Bien* ![Bien][good]

```java
int realDaysPerIdealDay = 4;
const int WORK_DAYS_PER_WEEK = 5;
int sum = 0;
for (int j=0; j < NUMBER_OF_TASKS; j++) {
    int realTaskDays = taskEstimate[j] * realDaysPerIdealDay;
    int realTaskWeeks = (realdays / WORK_DAYS_PER_WEEK);
    sum += realTaskWeeks;
}
```

### Evitar codificaciones

### Notación húngara

No utilizar nombres redundantes.

*Mal* ![Mal][bad]

```java
PhoneNumber phoneString;
// name not changed when type changed!
```

### Prefijos de miembros

*Mal* ![Mal][bad]

```java
public class Part {
    private String m_dsc; // The textual description
    void setName(String name) {
        m_dsc = name;
    }
}
```

### Interfaces e implementaciones

No utilizar el prefijo **"I"** para las interfaces

### Evitar asignaciones mentales

*Mal* ![Mal][bad]

```java
for (a = 0; a < 10; a++)
    for (b = 0; b < 10; b++)
```

### Nombres de clases

*Mal* ![Mal][bad]

```java
Manager, Processor, Data, Info
```

*Bien* ![Bien][good]

```java
Customer, WikiPage, Account, AddressParser
// a class name should not be a verb
```

### Nombres de métodos

*Bien* ![Bien][good]

```java
postPayment, deletePage, save
// methods should have verb or verb phrase names

string name = employee.getName();
customer.setName("mike");
if (paycheck.isPosted())...

Complex fulcrumPoint = Complex.fromRealNumber(23.0);
// is generally better than
Complex fulcrumPoint = new Complex(23.0);
```
### Una palabra por concepto

*Mal* ![Mal][bad]

```java
fetch, retrieve, get // as equivalent methods
```

### Usar nombres de dominios 

*Bien* ![Bien][good]

```java
AccountVisitor, JobQueue
// people who read your code will be programmers
```

### Añadir contexto con sentido

*Bien* ![Bien][good]

```java
firstName, lastName, street, city, state, zipcode
// a better solution
addrFirstName, addrLastName, addrState
// a better solution
Class Address
```

## 3. Funciones


#### Tamaño reducido

*Bien* ![Bien][good]

```java
// rules of functions:
//   1. should be small
//   2. should be smaller than that
// < 150 characters per line
// < 20 lines
```

#### Hacer una cosa

*Bien* ![Bien][good]

```java
// FUNCTIONS SHOULD DO ONE THING. THEY SHOULD DO IT WELL.
// THEY SHOULD DO IT ONLY.
```

#### Un nivel de abstracción por función

*Bien* ![Bien][good]

```java
// high level of abstraction
getHtml()
// intermediate level of abstraction
String pagePathName = PathParser.render(pagePath);
// remarkably low level
.append("\n")
```

#### Leer código de arriba a abajo: la regla descendente

*Bien* ![Bien][good]

```java
// the Stepdown Rule
```

#### Instrucciones Switch

*Mal* ![Mal][bad]

```java
class Employee...
    int payAmount() {
        switch (getType()) {
            case EmployeeType.ENGINEER:
                return _monthlySalary;
            case EmployeeType.SALESMAN:
                return _monthlySalary + _commission;
            case EmployeeType.MANAGER:
                return _monthlySalary + _bonus;
            default:
                throw new Exception("Incorrect Employee");
        }
}
```

*Bien* ![Bien][good]

```java
class EmployeeType...
    abstract int payAmount(Employee emp);

class Salesman...
    int payAmount(Employee emp) {
        return emp.getMonthlySalary() + emp.getCommission();
    }

class Manager...
    int payAmount(Employee emp) {
        return emp.getMonthlySalary() + emp.getBonus();
    }
```


#### Usar nombres descriptivos

*Bien* ![Bien][good]

```java
testableHtml => includeSetupAndTeardownPages
includeSetupAndTeardownPages, includeSetupPages,
includeSuiteSetupPage, includeSetupPage
// what happened to
includeTeardownPages, includeSuiteTeardownPage,
includeTeardownPage
```

#### Argumentos de funciones

*Bien* ![Bien][good]

```java
// the ideal number of arguments for a function is zero
```

#### Formas monádicas habituales

*Bien* ![Bien][good]

```java
// if a function is going to transform its input argument, the transformation should appear as the return value
StringBuffer transform(StringBuffer in)
// is better than
void transform(StringBuffer out)

// asking a question about that argument
boolean fileExists(“MyFile”)

// operating on that argument, transforming and returning it
InputStream fileOpen(“MyFile”)

// event, use the argument to alter the state of the system
void passwordAttemptFailedNtimes(int attempts)
```

#### Argumentos de indicador

*Mal* ![Mal][bad]

```java
render(true)
```

*Bien* ![Bien][good]

```java
renderForSuite()
renderForSingleTest()
```

#### Funciones diádicas

*Bien* ![Bien][good]

```java
writeField(name)

// is easier to understand than
writeField(outputStream, name)

// perfectly reasonable
Point p = new Point(0,0)

// problematic
assertEquals(expected, actual)
```

#### Triadas

*Bien* ![Bien][good]

```java
assertEquals(message, expected, actual)
```

#### Objeto de argumento

*Bien* ![Bien][good]

```java
Circle makeCircle(double x, double y, double radius);
Circle makeCircle(Point center, double radius);
```

#### Listas de argumentos

Cuantos menos argumentos mejor

#### Verbos y palabras clave

*Bien* ![Bien][good]

```java
write(name)
writeField(name)

assertEquals(expected, actual)
assertExpectedEqualsActual(expected, actual)
```

#### Sin efectos secundarios



*Bien* ![Bien][good]

```java
// do something or answer something, but not both
public boolean set(String attribute, String value);

setAndCheckIfExists

if (attributeExists("username")) {
    setAttribute("username", "unclebob");
    ...
}
```

#### Argumentos de salida

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### Separación de consultas de comando

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### Mejor excepciones que devolver códigos de error

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### Extraer bloques Try/Catch

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### El procesamiento de errores es una cosa

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### El imán de dependencias Error.java

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### No repetirse

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### Programación estructurada

*Bien* ![Bien][good]
*Mal* ![Mal][bad]

#### Cómo crear este tipo de funciones

*Bien* ![Bien][good]
*Mal* ![Mal][bad]


## 4. Comentarios
#### Los comentarios no compensan el código incorrecto
#### Explicarse en el código
#### Comentarios de calidad
#### Comentarios legales
#### Comentarios informativos
#### Explicar la intención
#### Clarificación
#### Advertir de las consecuencias
#### Comentarios TODO
#### Amplificación
#### Javadoc en API públicas
#### Comentarios incorrectos
#### Balbucear
#### Comentarios redundantes
#### Comentarios confusos
#### Comentarios obligatorios
#### Comentarios periódicos
#### Comentarios sobrantes
#### Comentarios sobrantes espeluznantes
#### No usar comentarios si se puede usar una función o una variable
#### Marcadores de posición
#### Comentarios de llave de cierre
#### Asignaciones y menciones
#### Código comentado
#### Comentarios HTML
#### Información no local
#### Demasiada información
#### Conexiones no evidentes
#### Encabezados de función
#### Javadocs en código no público

## 5. Formato
#### La función del formato
#### Formato vertical
#### La metáfora del periódico
#### Apertura vertical entre conceptos
#### Densidad vertical
#### Distancia vertical
#### Declaraciones de variables
#### Variables de instancia
#### Funciones dependientes
#### Afinidad conceptual
#### Orden vertical
#### Formato horizontal
#### Apertura y densidad horizontal
#### Alineación horizontal
#### Sangrado
#### Romper el sangrado
#### Ámbitos ficticios
#### Reglas de equipo

## 6. Objetos y estructuras de datos
#### Abstracción de datos
#### Antisimetría de datos y objetos
#### La ley de Demeter
#### Choque de trenes
#### Híbridos
#### Ocultar la estructura
#### Objetos de transferencia de datos
#### Registro activo

## 7. Procesar errores
#### Usar excepciones en lugar de códigos devueltos
#### Crear primero la instrucción try-catch-finally
#### Usar excepciones sin comprobar
#### Ofrecer contexto junto a las excepciones
#### Definir clases de excepción de acuerdo a las necesidades del invocador
#### Definir el flujo normal
#### No devolver Null
#### No pasar Null

## 8. Límites
#### Utilizar código de terceros
#### Explorar y aprender límites
#### Las pruebas de aprendizaje son algo más que gratuitas
#### Usar código que todavía no existe
#### Límites limpios

## 9. Pruebas de unidad
#### Las tres leyes del DGP
#### Realizar pruebas limpias
#### Las pruebas propician posibilidades
#### Pruebas limpias
#### Lenguaje de pruebas específico del dominio
#### Un estándar dual
#### Una afirmación por prueba
#### Un solo concepto por prueba
#### F.I.R.S.T.

## 10. Clases
#### Organización de clases
#### Encapsulación
#### Las clases deben ser de tamaño reducido
#### El Principio de responsabilidad única
#### Cohesión
#### Mantener resultados consistentes en muchas clases de tamaño reducido
#### Organizar los cambios
#### Aislarnos de los cambios

