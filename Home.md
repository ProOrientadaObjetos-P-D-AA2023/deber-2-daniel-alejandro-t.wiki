# POO en Python
## Clases
Las clases son estructuras de datos definidas por el usuario, las cuales pueden contener variables y métodos. Las clases son como un molde para crear objetos.

En python al igual que en java se usa palabra reservada `class` para definir una clase.

```python
class Asignatura:
    pass    # Nos permite ejecutar el código sin que nos de error
```

### Atributos de clase
Los atributos de clase son aquellos que son compartidos por todas las instancias de la clase. Se definen dentro de la clase pero fuera de los métodos.

```python
class Asignatura:
    nota_minima = 4.0
    def __init__(self, nombre, nota):
        self.nombre = nombre
        self.nota = nota
```

### Instancias
Una instancia es un objeto creado a partir de una clase. Para crear una instancia se usa el nombre de la clase seguido de paréntesis.

```python
asignatura = Asignatura("Programación", 5.0)
```

## Métodos
Los métodos son funciones que pertenecen a una clase. Se definen dentro de la clase y se accede a ellos a través de una instancia.

```python
class Asignatura:
    nota_minima = 4.0
    def __init__(self, nombre, nota):
        self.nombre = nombre
        self.nota = nota

    def aprobo(self):
        return self.nota >= Asignatura.nota_minima
```

### Acceso a los atributos
Para acceder a los atributos de una clase se usa la notación de punto.

```python
asignatura = Asignatura("Programación", 5.0)
print(asignatura.nombre)
print(asignatura.nota)
```

### Asignación de atributos
Para asignar un valor a un atributo se usa la notación de punto.

```python
asignatura = Asignatura("Programación", 5.0)
asignatura.nota = 4.5
```

### __str__
El método `__str__` nos permite definir la representación de un objeto como una cadena de caracteres. Este método es llamado cuando se usa la función `str` o cuando se imprime un objeto, similar a toString en java.

```python
class Asignatura:
    nota_minima = 4.0
    def __init__(self, nombre, nota):
        self.nombre = nombre
        self.nota = nota

    def aprobo(self):
        return self.nota >= Asignatura.nota_minima

    def __str__(self):
        return f"{self.nombre} con nota {self.nota}"
```

## Herencia
La herencia nos permite crear una clase a partir de otra clase. La clase que hereda se llama subclase y la clase de la cual hereda se llama superclase.

```python
class Asignatura:
    nota_minima = 4.0
    def __init__(self, nombre, nota):
        self.nombre = nombre
        self.nota = nota

    def aprobo(self):
        return self.nota >= Asignatura.nota_minima

    def __str__(self):
        return f"{self.nombre} con nota {self.nota}"

class AsignaturaComputacion(Asignatura):
    def __init__(self, nombre, nota, lenguaje):
        super().__init__(nombre, nota)
        self.lenguaje = lenguaje

    def __str__(self):
        return f"{self.nombre} con nota {self.nota} en {self.lenguaje}"
```

## Objetos
Los objetos son instancias de una clase. En python todo es un objeto, incluso las clases.

```python
# En nuestro archivo main.py
from asignatura import Asignatura, AsignaturaComputacion

asignatura = Asignatura("Programación", 5.0)
asignatura_computacion = AsignaturaComputacion("Programación", 5.0, "Python")

print(asignatura)

print(asignatura_computacion)
```


## Constructores

### Constructor por defecto
El constructor por defecto es el constructor que no recibe parámetros. En python no es necesario definirlo, pero si se define, se hace de la siguiente manera:

```python
class Asignatura:
    def __init__(self):
        pass
```

### Constructor con parámetros

```python
class Asignatura:
    def __init__(self, nombre, nota):
        self.nombre = nombre
        self.nota = nota
```


## Tabla comparativa

| Característica | Java | Python |
| --- | --- | --- |
| Definición de Clase | Se define una clase con la palabra clave `class` y se utiliza `{}` para delimitar el cuerpo de la clase. | Se define una clase con la palabra clave `class` y se utiliza `:` para delimitar el cuerpo de la clase. |
| Constructor | Se utiliza el método `public ClassName()` para el constructor. | Se utiliza el método `def __init__(self)` para el constructor. |
| Herencia | Se utiliza la palabra clave `extends` para heredar de una clase. | Se pone la clase de la que se hereda entre paréntesis en la definición de la clase. |
| Encapsulamiento | Se utilizan modificadores de acceso (public, private, protected) para restringir el acceso a los miembros de la clase. | Todos los miembros de la clase son públicos por defecto. Se utiliza un guión bajo `_` para indicar que un miembro de la clase es privado (pero esto es sólo una convención y no se aplica ninguna restricción). |
| Polimorfismo | Se permite el polimorfismo mediante el uso de la herencia y la interfaz. | Se permite el polimorfismo, pero no se necesita una estructura especial para ello (como una interfaz). |
| Métodos de instancia | No es necesario incluir un parámetro especial para los métodos de instancia. | Es necesario incluir `self` como el primer parámetro de los métodos de instancia. |
| Palabra clave para referirse a la instancia actual | `this` | `self` |


## Biliografía en formato APA
> BeginnersGuide - Python Wiki. (n.d.). https://wiki.python.org/moin/BeginnersGuide

> Python, R. (2023). Object-Oriented Programming (OOP) in Python 3. realpython.com. https://realpython.com/python3-object-oriented-programming/

> Krishna, A. (2022). Object-Oriented Programming in Python. freeCodeCamp.org. https://www.freecodecamp.org/news/object-oriented-programming-in-python/


> Diaz, D. (2023). A Beginner’s Guide to Python Object-Oriented Programming (OOP). Kinsta®. https://kinsta.com/blog/python-object-oriented-programming/

> Python Tutorial. (2022, July 16). Python Object-Oriented Programming (OOP). Python Tutorial - Master Python Programming for Beginners From Scratch. https://www.pythontutorial.net/python-oop/

> freeCodeCamp.org. (2021, October 13). Object Oriented Programming with Python - Full Course for Beginners [Video]. YouTube. https://www.youtube.com/watch?v=Ej_02ICOIgs