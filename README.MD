# CheckPoint 6 – Teoría y Práctica

## PREGUNTA 1 - PARA QUÉ USAMOS CLASES EN PYTHON?


![Clases en Python: ejemplo con la clase Coche](imagenes/pregunta1-clases-python-coche.jpg)

Las clases en Python nos sirven como un molde para crear objetos...

## DEFINICIÓN BREVE


Una clase en Python es una **plantilla** que nos permite definir qué datos (atributos) y qué comportamientos (métodos) tendrán un grupo de objetos relacionados.


## PARA QUÉ SE USA / POR QUÉ SE USA


- Para **agrupar datos y funciones** relacionadas en una misma estructura.  
- Para **crear muchos objetos (instancias)** del mismo tipo a partir de un mismo “molde”.  
- Para **organizar y reutilizar código**, aplicando conceptos como la herencia y evitando duplicar lógica.


---


## MIS EJEMPLOS Y EXPLICACIÓN


### EJEMPLO CON LA CLASE `Coche`


```python
class Coche:
    def __init__(self, marca, color):
        self.marca = marca
        self.color = color
        self.arrancado = False


    def arrancar(self):
        self.arrancado = True
        print(f"El {self.marca} de color {self.color} está arrancando")



mi_coche = Coche("Toyota", "rojo")
mi_coche.arrancar()
print(mi_coche.arrancado)
```


**En este ejemplo:**


- `class Coche:` define la clase (el molde).  
- En `__init__` guardo los datos que cada coche necesita (`marca`, `color`) y un estado (`arrancado`).  
- El método `arrancar` cambia el estado (`self.arrancado = True`) y muestra un mensaje usando los atributos del objeto.  
- `mi_coche` es un objeto (instancia) de la clase `Coche`. Otro coche, por ejemplo `Coche("BMW", "negro")`, tendría la misma estructura pero otros valores.


**Explicación en mis palabras:**


Varios objetos (instancias) pueden ser de la misma clase: todos tienen los mismos atributos y métodos definidos en la clase, pero cada objeto guarda sus propios valores en esos atributos (por ejemplo, coches de diferentes marcas y colores).


---


### EJEMPLO CON LA CLASE `Humano` Y LA DIFERENCIA ENTRE IMPRIMIR EN `__init__` Y USAR UN MÉTODO


#### IMPRIMIR DENTRO DE `__init__`


```python
class Humano:
    def __init__(self, edad, altura, nombre):
        self.edad = edad
        self.altura = altura
        self.nombre = nombre
        print(self.edad, self.altura, self.nombre)



humano1 = Humano(12, 2, "nabil")
humano1.edad = 14
```


**Aquí:**


- Al crear `humano1`, se imprime `12 2 nabil` automáticamente desde `__init__`.  
- Después cambio `humano1.edad = 14`, pero ya no se vuelve a imprimir nada, porque `__init__` solo se ejecuta una vez, al crear el objeto.


#### VERSIÓN MEJORADA (USO UN MÉTODO)


```python
class Humano:
    def __init__(self, edad, altura, nombre):
        self.edad = edad
        self.altura = altura
        self.nombre = nombre


    def presentarse(self):
        print(self.edad, self.altura, self.nombre)



humano1 = Humano(12, 2, "nabil")
humano1.presentarse()   # 12 2 nabil


humano1.edad = 14
humano1.presentarse()   # 14 2 nabil
```


**Con esta versión:**


- `presentarse` es un método que puedo llamar todas las veces que quiera sobre el mismo objeto.  
- Si cambio la edad u otros atributos, el método usa los valores actuales, así puedo ver el cambio cuando quiera.  
- Esto muestra por qué es mejor tener **métodos que representen acciones** (`presentarse`, `arrancar`, etc.) en lugar de meter `print` sueltos dentro de `__init__`.


---

Además, como parte importante de las clases en Python, suele usarse un método especial llamado __init__, que se encarga de inicializar cada objeto nuevo que creamos.

## ¿QUÉ ES Y PARA QUÉ USAMOS `__init__` EN PYTHON?


### DEFINICIÓN BREVE


- `__init__` es un **método especial** de las clases en Python que se ejecuta **automáticamente** cada vez que creamos un nuevo objeto (instancia) de esa clase.  
- Se usa para **inicializar el objeto**: es decir, para darle sus **valores iniciales** a los atributos.


### POR QUÉ ES ÚTIL


- Para asegurarnos de que cada objeto nuevo tiene **todos los datos que necesita** desde el principio (por ejemplo, marca y color en un coche, edad y nombre en un humano).  
- Para no tener que asignar los atributos “a mano” después de crear el objeto; todo queda centralizado en un solo sitio (`__init__`).


### EJEMPLO CORTO CON `Coche`


```python
class Coche:
    def __init__(self, marca, color):
        self.marca = marca
        self.color = color
        self.arrancado = False
```


**Aquí:**


- `__init__(self, marca, color)` recibe los datos necesarios para crear el coche.  
- `self.marca`, `self.color` y `self.arrancado` son los atributos que guardan el estado del objeto.  
- Cuando hago `mi_coche = Coche("Toyota", "rojo")`, se llama a `__init__` automáticamente y se guardan esos valores en el nuevo objeto.


---


## RESUMEN EN MIS PALABRAS


- Una **clase** es un **molde** que agrupa datos y funciones relacionados (por ejemplo `Coche` o `Humano`).  
- A partir de ese molde podemos crear muchos **objetos** con la misma estructura pero con valores diferentes.  
- El método especial `__init__` se ejecuta al crear el objeto y sirve para darle sus **valores iniciales**, de forma que todos los objetos nacen “completos”.  
- Los métodos como `arrancar()` o `presentarse()` nos permiten **reutilizar acciones** sobre esos objetos y evitar repetir código, en lugar de imprimir solo una vez dentro de `__init__` lo deja asi

---

## Error común al usar clases

Un error típico cuando empezamos con clases es olvidar poner `self` como primer parámetro en los métodos, o no usar `self` al guardar los atributos.

```python
class Coche:
    def __init__(marca, color):   # ERROR: falta self como primer parámetro
        marca = marca             # ERROR: no se guarda en el objeto
        color = color
```

En este código, los valores `marca` y `color` no se guardan dentro del objeto, solo son variables locales dentro de `__init__`. Por eso, luego no podríamos acceder a `mi_coche.marca`.

La versión correcta sería:

```python
class Coche:
    def __init__(self, marca, color):
        self.marca = marca
        self.color = color
```

Aquí usamos `self` para referirnos al propio objeto, y `self.marca` y `self.color` quedan guardados como atributos del coche.

## PREGUNTA 2 – ¿Qué método se ejecuta automáticamente al crear una instancia de una clase?

![Ejemplo del método __init__ en la clase Humano](imagenes/pregunta2-constructor-humano-init.jpg)

### Definición breve

El método que se ejecuta automáticamente cuando se crea una instancia de una clase en Python se llama `__init__`, y se conoce como el **constructor** (o, más exactamente, el **inicializador** del objeto).  
Su función principal es **inicializar los atributos** del objeto y dejarlo en un estado válido justo después de crearlo.

En el ciclo de vida de un objeto en Python:

- Primero, Python crea el objeto llamando internamente a `__new__` (se encarga de **crear** la instancia en memoria).
- Después, llama automáticamente a `__init__`, que recibe esa instancia como `self` y se encarga de **inicializar** sus atributos con los valores que le pasamos.

En la práctica diaria, casi siempre trabajamos solo con `__init__`.

---

### Ejemplo con mi clase `Humano`

```python
class Humano:
    def __init__(self, edad, altura, nombre):
        self.edad = edad
        self.altura = altura
        self.nombre = nombre

    def presentarse(self):
        print(self.edad, self.altura, self.nombre)


humano1 = Humano(12, 2, "nabil")
humano1.presentarse()
```

---

### ¿Qué ocurre paso a paso?

| Paso | Qué escribo en el código                     | Qué hace Python internamente                                                                 |
|------|----------------------------------------------|----------------------------------------------------------------------------------------------|
| 1    | Defino la clase `Humano` con `__init__`      | Creo el “molde” con los datos que tendrá cada humano: `edad`, `altura`, `nombre`.           |
| 2    | `humano1 = Humano(12, 2, "nabil")`          | Python crea una nueva instancia (con `__new__`) y luego llama automáticamente a `__init__` con esos valores. |
| 3    | Dentro de `__init__`                         | Se guardan los datos en el objeto: `self.edad`, `self.altura`, `self.nombre`.               |
| 4    | `humano1.presentarse()`                      | El método usa los atributos ya inicializados y muestra los valores actuales del objeto.     |

---

### Explicación en mis palabras (metáfora del cartero)

El método `__init__` es como un **cartero** que recibe muchos datos que vienen de distintos sitios y se encarga de poner cada dato en el lugar que le corresponde dentro del objeto, en espacios independientes (por ejemplo `self.edad`, `self.altura`, `self.nombre`).

Cuando hago `humano1 = Humano(12, 2, "nabil")`, es como si el cartero recibiera esos tres “paquetes” y los colocara en los buzones correctos del objeto. Así el objeto nace ya ordenado y listo para usar.

Este “cartero” solo trabaja en el momento de la creación del objeto; después, otros métodos son los que usan esos datos ya repartidos.

---

### Comparación rápida con constructores de otros lenguajes

En lenguajes como Java o C++, el constructor suele tener el mismo nombre que la clase (`Persona(...)`).  
En Python, en cambio, el “constructor de usuario” siempre se llama igual: `__init__`, sin importar el nombre de la clase (`Humano`, `Coche`, `Usuario`, etc.).

Esto hace que el patrón sea muy fácil de reconocer:

```python
class Algo:
    def __init__(self, parametros):
        # inicializo atributos aquí
        ...
```

---

### Errores típicos con `__init__` que hay que evitar

| Error común | Qué pasa | Cómo hacerlo bien |
|------------|----------|-------------------|
| Olvidar inicializar un atributo en `__init__` | Más tarde intento usar `self.edad` o `self.nombre` y da error porque nunca se creó ese atributo. | Asegurarme de definir todos los atributos importantes dentro de `__init__`, por ejemplo `self.edad = edad`, `self.nombre = nombre`. |
| No pasar los argumentos correctos al crear la instancia | Escribo algo como `Persona("Luis")` pero el constructor necesita `nombre` y `edad`, y aparece un `TypeError` por argumentos faltantes. | Revisar la firma de `__init__` y pasar todos los parámetros que pide, por ejemplo `Persona("Luis", 30)`. |
| Devolver algo desde `__init__` | Intento poner `return` con un valor dentro de `__init__`, lo cual no tiene sentido y puede confundir. | Recordar que `__init__` siempre debe devolver `None`; su trabajo es inicializar el objeto, no reemplazarlo.|

En resumen, para evitar errores con `__init__` debo:  
1. Inicializar todos los atributos que voy a usar en la clase.  
2. Crear las instancias pasando los mismos argumentos que he definido en el constructor.  
3. No intentar que `__init__` devuelva otro objeto; su misión es solo preparar el que ya se ha creado.


## PREGUNTA 3 – ¿Qué son los verbos en una API?

![Los verbos principales de una API: GET, POST y PUT/DELETE](imagenes/pregunta3-verbos-api-get-post-put-delete.jpg)

En una API, los “verbos” son los **métodos HTTP** que usamos para indicar qué acción queremos realizar sobre los datos del servidor (leer, crear, actualizar o borrar).  
Forman parte del protocolo HTTP y, junto con la URL, le dicen al servidor exactamente qué queremos hacer con un recurso concreto.

### Verbos principales y su uso típico

- **GET**  
  - Sirve para **traer datos** del servidor, sin modificarlos.  
  - Debe ser una operación de **solo lectura**: no debería cambiar el estado del sistema.  
  - Ejemplos: pedir la lista de productos, ver el perfil de un usuario, descargar imágenes o vídeos.

- **POST**  
  - Sirve para **crear recursos nuevos** en el servidor.  
  - Suele enviar datos en el **cuerpo** de la petición (normalmente en JSON).  
  - Ejemplos: registrar un nuevo usuario, añadir un producto, subir una foto o comentario.

- **PUT**  
  - Sirve para **reemplazar o actualizar completamente** un recurso existente.  
  - Normalmente se envían **todos los campos** del recurso, no solo los que cambian.  
  - Ejemplos: actualizar todos los datos de un usuario o reemplazar una configuración entera.

- **PATCH**  
  - Similar a PUT, pero se usa para **actualizar solo una parte** del recurso (actualización parcial).  
  - Ejemplo: cambiar solo el correo de un usuario sin enviar el resto de sus datos.

- **DELETE**  
  - Sirve para **eliminar** un recurso del servidor.  
  - Ejemplos: borrar un usuario, eliminar un producto o quitar una imagen que ya no queremos.

En muchas APIs, PUT y PATCH se parecen, pero la idea general es: PUT = reemplazo completo, PATCH = cambio parcial.

### Error típico usando verbos en una API

Un error común es usar el verbo incorrecto para la operación que queremos hacer:

- Intentar borrar un usuario usando `GET` en lugar de `DELETE`:
  - Petición incorrecta: `GET /usuarios/123/borrar`
  - Lo correcto sería: `DELETE /usuarios/123`

Otro error típico es intentar crear datos con `GET` en lugar de `POST`:

- Petición incorrecta: `GET /usuarios/crear?nombre=Ana`  
- Lo correcto sería una petición `POST` a `/usuarios` enviando los datos en el cuerpo de la petición.

También es fácil olvidar que:

- `GET` debería ser **seguro** y **idempotente** (llamarlo varias veces no cambia nada).  
- `DELETE` y `PUT` intentan ser **idempotentes** (borrar dos veces el mismo recurso no debería romper la API, solo devuelve que ya no existe).

### Resumen y relación con CRUD

Estos verbos HTTP se relacionan con las operaciones CRUD sobre los datos:

- **Create → POST**: crear recursos nuevos.  
- **Read → GET**: leer o consultar recursos.  
- **Update → PUT/PATCH**: actualizar recursos existentes (total o parcialmente).  
- **Delete → DELETE**: eliminar recursos.

Pensarlo así ayuda a elegir el verbo correcto cuando diseñas o consumes una API.

## PREGUNTA 4 – ¿Es MongoDB una base de datos SQL o NoSQL?

![MongoDB SQL vs NoSQL](imagenes/pregunta4-mongodb-sql-vs-nosql.jpg)

### ¿Qué significa que MongoDB sea NoSQL?

MongoDB es una base de datos NoSQL orientada a documentos.  
En lugar de usar tablas con filas y columnas, guarda la información en documentos (parecidos a JSON) agrupados en colecciones. 

Esto le permite trabajar muy bien con:

- Datos que pueden cambiar con el tiempo. 
- Datos que no están siempre bien ordenados o con la misma estructura.  
- Datos estructurados, semiestructurados y no estructurados. 

El “esquema” (la forma de los datos) es flexible: un documento puede tener unos campos y otro documento de la misma colección puede tener campos distintos, sin romper la base de datos. 

### ¿Cómo es diferente de MySQL (SQL)?

MySQL es una base de datos relacional SQL:

- Organiza los datos en tablas con filas y columnas.  
- Las tablas se conectan entre sí con relaciones (claves primarias y foráneas).  
- Necesita un esquema fijo: las columnas están definidas de antemano y todos los registros deben seguir esa estructura. Esto va muy bien cuando los datos son muy ordenados y no cambian mucho con el tiempo. 

MongoDB, en cambio:

- No usa tablas ni relaciones estrictas, sino colecciones y documentos. 
- No exige un esquema rígido, y se adapta mejor cuando la forma de los datos puede crecer o cambiar.

### Errores típicos al usar MongoDB o MySQL

- **Intentar usar MongoDB como si fuera una base de datos relacional:**

  Por ejemplo, querer hacer muchas “joins” complejas entre colecciones como en MySQL. MongoDB está pensado más para agrupar los datos relacionados dentro del mismo documento (embebidos) en lugar de depender de muchas relaciones entre tablas.

- **Diseñar un esquema rígido en MongoDB como si fuera MySQL:**

  Crear colecciones con exactamente los mismos campos siempre y no aprovechar que el esquema puede ser flexible. Si voy a tener siempre la misma estructura fija, quizá MySQL sea más adecuado.

- **Usar MySQL cuando los datos cambian muchísimo de forma:**

  Si los documentos van a tener campos muy diferentes según el caso, o la estructura cambia mucho con el tiempo, forzar todo a tablas y columnas puede hacer el diseño más complicado que con MongoDB.

### Resumen en mis palabras

MongoDB es una base de datos NoSQL pensada para trabajar con datos que no siempre están súper ordenados o que pueden cambiar de estructura con el tiempo, usando documentos tipo JSON dentro de colecciones. 

MySQL es una base de datos SQL relacional, donde todo va en tablas con relaciones bien definidas, y funciona muy bien cuando los datos tienen una estructura más fija y estable. 

## PREGUNTA 5 – ¿Qué es una API?

![Qué es una API](imagenes/pregunta5-que-es-una-api.jpg)

### Definición breve

Una API (Application Programming Interface) es una **interfaz** que conecta aplicaciones entre sí, permitiendo que se comuniquen y compartan datos o funcionalidades usando una lógica común y estandarizada.  
En lugar de volver a escribir todo el código desde cero, usamos la API para integrar partes de una aplicación o funcionalidades completas dentro de otra, sin repetir el trabajo.

Una API define **qué se puede pedir** (endpoints), **cómo pedirlo** (métodos HTTP como GET, POST, PUT, DELETE) y **qué formato tendrá la respuesta** (normalmente JSON o XML). Es como un contrato entre dos sistemas que les permite trabajar juntos sin conocer los detalles internos del otro.

### Para qué se usa

- Para que una aplicación pueda **pedir datos o acciones** a otra aplicación sin saber cómo está hecha por dentro (abstracción).
- Para **ahorrar trabajo**, reutilizando código y lógica que ya existen en otro sistema (por ejemplo, usar la API de Google Maps en lugar de crear tu propio sistema de mapas).
- Para **conectar frontend y backend** aunque no estén en la misma carpeta ni en el mismo proyecto, porque la API se encarga de hablar con los dos mundos mediante peticiones y respuestas HTTP.
- Para **integrar servicios externos**: por ejemplo, conectar tu web con pasarelas de pago (Stripe, PayPal), redes sociales (Twitter, Facebook), o sistemas de autenticación (Google OAuth).
- En proyectos sencillos de curso, a veces el código del frontend y del backend está junto y casi no pensamos en APIs. Pero en proyectos reales normalmente están **separados** y se comunican haciendo peticiones a la API y recibiendo respuestas (por ejemplo, en JSON).

### Tipos de APIs más comunes

Aunque hay muchos tipos, estas son las más frecuentes:

- **APIs REST (RESTful)**: usan HTTP y los verbos estándar (GET, POST, PUT, DELETE). Son las más populares hoy en día porque son simples y escalables.
- **APIs SOAP**: usan XML y son más estrictas y formales. Se usan en sistemas bancarios y empresariales donde la seguridad es crítica.
- **APIs GraphQL**: permiten pedir exactamente los datos que necesitas en una sola petición, en lugar de recibir todo el objeto. Útil cuando quieres optimizar el tráfico de red.

En este curso trabajamos principalmente con **APIs REST**.

### Ejemplo en mis palabras: el restaurante

Imaginemos que estamos en un restaurante:

- **La cocina es el backend**: ahí está toda la lógica, las recetas y los ingredientes que el cliente no ve.
- **El camarero es la API**: es el intermediario que lleva los pedidos y trae las respuestas.
- **El cliente es el proyecto (el frontend)**: solo ve la carta y pide lo que necesita.

Cuando el cliente pide una pizza:

1. El cliente (proyecto/frontend) hace una petición al camarero (API).
2. El camarero va a la cocina (backend) y pide la pizza al cocinero.
3. La cocina prepara la pizza usando sus recetas y su organización interna.
4. El camarero trae la pizza al cliente (la respuesta de la API).

El cliente no se entera de cómo se ha hecho la pizza ni de toda la información que hay dentro de la cocina. Solo sabe que puede pedir "pizza", "pasta", etc., y que alguien se lo trae.

Con una API pasa lo mismo:

- El proyecto no necesita ver ni tocar el código del backend.
- Solo tiene que saber **qué puede pedir** (endpoints disponibles) y **cómo hacer la petición** (formato y método HTTP).
- La API devuelve la información en un formato estándar (normalmente JSON), y el frontend la usa como necesita.

### Errores típicos al trabajar con APIs

- **Mezclar demasiado el frontend y el backend sin una API clara**  
  A veces metemos lógica de negocio directamente en el frontend o accedemos a la base de datos desde muchos sitios diferentes. Esto hace el proyecto difícil de mantener. Es mejor tener un backend que expone una API clara, y que el frontend solo hable con esa API.

- **No respetar el contrato de la API**  
  Por ejemplo, suponer que la respuesta siempre tendrá ciertos campos sin mirar la documentación, o cambiar la estructura de la respuesta en el backend sin avisar al frontend. Esto rompe la comunicación entre las dos partes.

- **Usar la API como si fuera "magia" sin entender las peticiones**  
  Hacer peticiones "copiadas y pegadas" sin entender el método HTTP, la URL, los parámetros o el formato de respuesta (por ejemplo, JSON) puede provocar errores difíciles de depurar.

- **No manejar errores de la API**  
  Olvidar comprobar si la petición ha fallado (códigos 4xx o 5xx) y asumir que siempre funcionará. Esto hace que la aplicación se rompa cuando la API devuelve un error.

### Resumen en mis palabras

Para mí, una API es como un **"camarero digital"** que conecta aplicaciones. Permite que un proyecto hable con otro usando una lógica común y estandarizada, sin mezclar todo el código en la misma carpeta y sin tener que reescribir todo desde cero.  
Gracias a las APIs podemos reutilizar servicios ya hechos (mapas, pagos, autenticación) y construir aplicaciones más rápido y de forma más profesional.

## PREGUNTA 6 – ¿Qué es Postman ?

![Qué es Postman](imagenes/pregunta6-que-es-postman.jpg)

### Definición breve

Postman es una herramienta API client muy conocida que sirve para probar APIs sin tener que escribir todo el código de una aplicación. Permite crear y enviar peticiones (GET, POST, PUT, DELETE, etc.) a una API y ver fácilmente la respuesta del servidor. 

### Para qué se usa

En mis palabras, Postman sirve para:

- Probar servicios de API que ya existen o que estamos creando nosotros, enviando solicitudes y viendo si responden como esperamos.   
- Ahorrar tiempo, porque no hace falta programar un frontend o escribir código con fetch, axios o curl solo para probar un endpoint; simplemente configuro la petición en Postman y la mando.  
- Testear APIs externas y locales:
  - APIs públicas (por ejemplo, una API online que devuelve posts o usuarios).   
  - APIs que están en mi propia máquina, en localhost, mientras las estoy desarrollando (por ejemplo una API hecha con Flask o Rails).

Además, Postman muestra las respuestas (sobre todo JSON) de forma ordenada y fácil de leer, mucho más cómodo que ver el JSON crudo en el navegador o en la terminal con curl. 

### Ejemplo en mis palabras

Si estoy haciendo una API de usuarios, con Postman puedo:

- Enviar una petición `GET` a `http://localhost:5000/usuarios` para traer la lista de usuarios.  
- Enviar un `POST` con un cuerpo JSON para crear un usuario nuevo.  
- Usar `PUT` para actualizar un usuario existente.  
- Usar `DELETE` para borrar un usuario.

Todo eso lo hago desde la interfaz de Postman, sin tener todavía una página web hecha, y viendo al momento qué responde la API. 

### Errores típicos al usar Postman

- **No guardar las peticiones y probar siempre “a mano”:**  
  Ir escribiendo la URL, el cuerpo y los headers cada vez desde cero hace perder tiempo y es fácil equivocarse. Es mejor guardar las peticiones en una colección y reutilizarlas.

- **Confundir entorno local con entorno remoto:**  
  Probar en `http://localhost:5000` pensando que estás tocando la API de producción, o al revés, cambiar datos reales creyendo que estás solo en pruebas. Hay que fijarse bien en la URL y, si se usan entornos en Postman, elegir el correcto.

- **No revisar bien el método HTTP o el body:**  
  Enviar un `GET` cuando querías hacer un `POST`, o mandar un JSON mal formado (por ejemplo, sin comillas o con comas de más). Esto provoca errores 4xx y hace pensar que “la API no funciona” cuando en realidad la petición está mal hecha.

### Resumen en mis palabras

Para mí, Postman es una herramienta que me permite jugar con una API directamente: crear peticiones, probar endpoints externos o en localhost y ver las respuestas de forma clara, sin escribir código extra ni usar la terminal. 

# PREGUNTA 7 – ¿Qué es el polimorfismo?

![¿Qué es el polimorfismo?](imagenes/pregunta7-que-es-el-polimorfismo.jpg)

### Definición breve

El polimorfismo es la capacidad de que un mismo método definido en una clase base se comporte de forma distinta según la subclase que lo implemente.

En el ejemplo de la imagen:

- Clase base: `Vehiculo` con el método `arrancar()`.
- Subclases: `CocheElectrico`, `CocheGasolina`, `CocheHibrido`, cada una con su propia versión de `arrancar()`.

Todas responden al mismo mensaje `arrancar()`, pero lo hacen de manera diferente:

- El coche eléctrico arranca con un **motor silencioso**.
- El coche de gasolina arranca con **ruido de motor de combustión**.
- El coche híbrido arranca **combinando motor eléctrico y de combustión**.

### ¿Para qué se usa el polimorfismo?

- Para escribir código más **genérico**, que trabaje con distintos tipos de vehículos sin preocuparse de la clase exacta, solo sabiendo que todos tienen `arrancar()`.
- Para aprovechar la **herencia**: `Vehiculo` define la interfaz (el método `arrancar()`), y cada subclase (`CocheElectrico`, `CocheGasolina`, `CocheHibrido`) define su comportamiento concreto.
- Para hacer el código más fácil de **extender**: si mañana creas `MotoElectrica`, solo implementas su propio `arrancar()` y cualquier función que trabaje con `Vehiculo` seguirá funcionando sin cambios.

Un ejemplo de código podría ser:

```python
for vehiculo in vehiculos:
    vehiculo.arrancar()
```

Aunque `vehiculos` contenga eléctricos, gasolina e híbridos, el bucle no necesita saber cuál es cuál; solo llama a `arrancar()` y cada objeto hace lo suyo.

### Errores típicos al usar polimorfismo

- **Depender del tipo concreto en lugar de la interfaz común**  
  Usar muchos `if isinstance(vehiculo, CocheElectrico): ... elif isinstance(vehiculo, CocheGasolina): ...` en vez de confiar en que todos tienen `arrancar()`. Esto rompe la ventaja del polimorfismo.

- **Olvidar implementar el método en alguna subclase**  
  Crear una subclase de `Vehiculo` que no implementa `arrancar()`. Si la metes en la lista `vehiculos` y llamas a `vehiculo.arrancar()`, dará error.

- **Meter toda la lógica en la clase base**  
  Hacer que `Vehiculo.arrancar()` tenga un montón de `if` internos para decidir si es eléctrico, gasolina o híbrido en vez de dejar que cada subclase tenga su propio `arrancar()`. Esto hace el código más difícil de mantener.

### Resumen en mis palabras

Para mí, el polimorfismo es poder escribir algo genérico como `vehiculo.arrancar()` y que funcione correctamente tanto para un coche eléctrico como para uno de gasolina o uno híbrido, sin que el código que llama al método tenga que saber qué tipo concreto de vehículo es.

## PREGUNTA 8 - ¿Qué es un método dunder?

![Qué es un método dunder](imagenes/pregunta8-que-es-un-metodo-dunder.jpg)

### DEFINICIÓN BREVE

En mis palabras, un método dunder es un método especial de Python cuyo nombre empieza y termina con doble guion bajo, como `__init__`, `__str__`, `__len__` o `__repr__`.  
Es como un contrato entre mi clase y Python: si yo defino uno de estos métodos con ese nombre exacto, Python sabe cuándo llamarlo automáticamente (por ejemplo, al crear un objeto, al hacer `len(obj)`, al hacer `print(obj)`, etc.).

### SINTAXIS BÁSICA

Un método dunder se define dentro de una clase igual que cualquier método normal, pero usando el nombre especial con doble guion bajo:

```python
class Ejemplo:
    def __nombre_dunder__(self, otros_parametros):
        # lógica del método
        ...
```

Por ejemplo, `__init__` y `__str__` siguen este patrón:

```python
class Coche:
    def __init__(self, marca):
        self.marca = marca

    def __str__(self):
        return f"Coche de marca {self.marca}"
```

### ¿PARA QUÉ SE USA UN MÉTODO DUNDER?

- Para conectar mi clase con operaciones del lenguaje sin que yo tenga que llamar al método directamente.  
  - `__init__` se llama al crear la instancia.  
  - `__len__` se llama cuando uso `len(obj)`.  
  - `__str__` o `__repr__` se llaman cuando hago `print(obj)` o `repr(obj)`.  
- Para que mis clases se comporten de forma más “natural” en Python, como si fueran tipos integrados (listas, cadenas, etc.), pero con mi propia lógica.

### EJEMPLO EN MIS PALABRAS

```python
class Coche:
    def __init__(self, marca):
        self.marca = marca

    def __str__(self):
        return f"Coche de marca {self.marca}"

c = Coche("Toyota")

print(c)  # Python llama automáticamente a c.__str__()
```

Cuando hago `c = Coche("Toyota")`, Python llama automáticamente a `c.__init__("Toyota")` para inicializar el objeto.  
Cuando hago `print(c)`, Python llama automáticamente a `c.__str__()` y muestra el texto `"Coche de marca Toyota"`.  

Yo podría llamar a `c.__str__()` directamente, pero lo normal es usar `print(c)` y dejar que Python se encargue. Ahí es donde se nota que es un método dunder “especial”.


### Errores típicos al usar métodos dunder

- **Escribir mal el nombre del método dunder:**  
  Por ejemplo, usar `__innit__` o `__str` sin los dos guiones bajos al final. Si el nombre no es exactamente el correcto, Python no lo reconoce como método especial y no lo llamará automáticamente.

- **Abusar de los métodos dunder directamente:**  
  Llamar siempre a `obj.__str__()` o `obj.__len__()` en vez de usar `print(obj)` o `len(obj)`. Funciona, pero hace el código menos legible; lo normal es usar las funciones del lenguaje y dejar que ellas llamen al método dunder.

- **Definir dunders que no necesitas:**  
  Crear muchos métodos especiales solo “porque sí” puede complicar la clase. Es mejor añadirlos cuando realmente quieres cambiar cómo se comporta tu objeto en una operación concreta (por ejemplo, al imprimirlo o compararlo).


### RESUMEN EN MIS PALABRAS

Para mí, un método dunder es un método con nombre especial (doble guion bajo al principio y al final) que Python reconoce y llama automáticamente en ciertas situaciones, para que mis clases puedan integrarse bien con el lenguaje sin que yo tenga que llamar siempre a esos métodos a mano.


## PREGUNTA 9 – ¿QUÉ ES UN DECORADOR DE PYTHON?

![Qué es un decorador de Python](imagenes/pregunta9-que-es-un-decorador-python.jpg)

### Definición breve

En mis palabras, un decorador en Python es una función que recibe otra función, la envuelve y devuelve una nueva versión con comportamiento extra, sin tocar el código original de la función decorada.  
Es como ponerle una “capa extra” a una función: por fuera hace más cosas (por ejemplo, imprimir mensajes, comprobar permisos, medir tiempo), pero por dentro la función original sigue igual.

###¿Para qué se usa un decorador?

En mis palabras, un decorador se usa cuando quiero añadir comportamiento extra a una función (o método) sin tener que modificar su código por dentro. Es muy útil para cosas “repetidas” que quiero aplicar en muchos sitios.

Algunos usos típicos son:

- Control de acceso: comprobar si el usuario tiene permiso antes de ejecutar una función (por ejemplo, una vista de una página web).  
- Logging: guardar en un registro qué función se ha llamado, con qué datos de entrada y qué devolvió, para poder depurar más fácil.  
- Memoización: guardar el resultado de una función para no volver a calcularlo si se llama otra vez con los mismos argumentos.  
- Validación de entradas: comprobar que los datos que recibe una función son válidos antes de que la función haga su trabajo.

En mis palabras, los decoradores también me ayudan a escribir un código más profesional y organizado. Son una herramienta útil porque me permiten reutilizar lógica común (como validaciones o logs) sin repetir código, lo que hace que programar sea más cómodo y la experiencia como desarrollador sea mejor.

### Sintaxis básica

En Python, un decorador se define como una función que recibe otra función y devuelve una nueva función “envuelta”.  
Para aplicarlo, se usa la sintaxis con `@nombre_del_decorador` justo encima de la función que quiero decorar.

```python
def mi_decorador(funcion):
    def funcion_interna():
        print("Antes de ejecutar la función")
        funcion()
        print("Después de ejecutar la función")
    return funcion_interna

@mi_decorador
def saludar():
    print("Hola, mundo")

saludar()
```

En este ejemplo:

- `mi_decorador` es la función decoradora.  
- `saludar` es la función original que solo imprime `"Hola, mundo"`.  
- La línea `@mi_decorador` le dice a Python que pase `saludar` por el decorador.  
- Cuando llamo a `saludar()`, en realidad se ejecuta `funcion_interna()`, que imprime un mensaje antes, llama a la función original y luego imprime otro mensaje después.

La función `saludar` no se ha modificado por dentro, pero gracias al decorador ahora hace más cosas al ejecutarse.

### Error común con decoradores (ejemplo)

Un error muy común es olvidar pasar los argumentos de la función original dentro del decorador. Por ejemplo, este código falla:

```python
def mi_decorador(funcion):
    def funcion_interna():
        print("Antes de ejecutar la función")
        funcion()  # Aquí no paso argumentos
        print("Después de ejecutar la función")
    return funcion_interna

@mi_decorador
def saludar(nombre):
    print(f"Hola, {nombre}")

saludar("Nabil")  # TypeError
```

La función `saludar(nombre)` necesita un parámetro, pero `funcion_interna()` llama a `funcion()` sin pasárselo, y eso produce un `TypeError`.

La forma correcta es definir el decorador usando `*args` y `**kwargs` para aceptar cualquier argumento:

```python
def mi_decorador(funcion):
    def funcion_interna(*args, **kwargs):
        print("Antes de ejecutar la función")
        funcion(*args, **kwargs)
        print("Después de ejecutar la función")
    return funcion_interna
```

De esta forma, el decorador funciona tanto si la función decorada tiene parámetros como si no.




