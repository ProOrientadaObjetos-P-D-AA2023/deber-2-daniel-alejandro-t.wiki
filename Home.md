# POO en Python
## Clases
Las clases son estructuras de datos definidas por el usuario, las cuales pueden contener variables y métodos. Las clases son como un molde para crear objetos.

En python al igual que en java se usa palabra reservada `class` para definir una clase.

```python
class Asignatura:
    pass    # Nos permite ejecutar el código sin que nos de error
```

### constructor
Usamos ___init___ para inicializar los atributos de la clase y self para hacer referencia a los atributos de la clase.


```python
class Asignatura:
    def __init__(self, nombre, nota):
        self.nombre = nombre
        self.nota = nota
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


## Constructores


## Tabla comparativa
