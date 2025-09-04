# 🐍 Guía para Empezar en Programación con Python

¡Bienvenido al mundo de la programación con Python! Esta guía te llevará desde cero hasta tener una base sólida en uno de los lenguajes de programación más populares y versátiles del mundo.

## 📋 Tabla de Contenidos

- [¿Por qué Python?](#-por-qué-python)
- [Instalación](#-instalación)
- [Tu primer programa](#-tu-primer-programa)
- [Conceptos básicos](#-conceptos-básicos)
- [Estructuras de datos](#-estructuras-de-datos)
- [Control de flujo](#-control-de-flujo)
- [Funciones](#-funciones)
- [Programación orientada a objetos](#-programación-orientada-a-objetos)
- [Manejo de archivos](#-manejo-de-archivos)
- [Bibliotecas útiles](#-bibliotecas-útiles)
- [Proyectos para practicar](#-proyectos-para-practicar)
- [Recursos adicionales](#-recursos-adicionales)

## 🤔 ¿Por qué Python?

Python es ideal para principiantes porque:

- **Sintaxis simple**: Código fácil de leer y escribir
- **Versatilidad**: Desarrollo web, ciencia de datos, IA, automatización
- **Gran comunidad**: Mucha documentación y ayuda disponible
- **Bibliotecas abundantes**: Miles de paquetes para cualquier tarea
- **Multiplataforma**: Funciona en Windows, Mac y Linux

## 🚀 Instalación

### Opción 1: Python.org (Recomendado para principiantes)

1. Ve a [python.org/downloads](https://python.org/downloads)
2. Descarga la versión más reciente (Python 3.11+)
3. Ejecuta el instalador
4. **¡Importante!** Marca la casilla "Add Python to PATH"

### Opción 2: Anaconda (Para ciencia de datos)

1. Descarga [Anaconda](https://www.anaconda.com/download)
2. Incluye Python + muchas bibliotecas científicas
3. Viene con Jupyter Notebook

### Verificar instalación

Abre la terminal/cmd y ejecuta:

```bash
python --version
```

Deberías ver algo como: `Python 3.11.0`

## 👋 Tu primer programa

Crea un archivo llamado `hola_mundo.py`:

```python
# Mi primer programa en Python
print("¡Hola, mundo!")
print("Bienvenido a Python")

# Esto es un comentario
nombre = input("¿Cuál es tu nombre? ")
print(f"¡Hola, {nombre}! Es un placer conocerte.")
```

Para ejecutarlo:

```bash
python hola_mundo.py
```

## 📚 Conceptos básicos

### Variables y tipos de datos

```python
# Números
edad = 25                    # int (entero)
altura = 1.75               # float (decimal)

# Texto
nombre = "Ana"              # str (string/cadena)
apellido = 'González'       # También con comillas simples

# Booleanos
es_estudiante = True        # bool (verdadero/falso)
tiene_trabajo = False

# Python determina el tipo automáticamente
print(type(edad))           # <class 'int'>
print(type(nombre))         # <class 'str'>
```

### Operaciones básicas

```python
# Operaciones matemáticas
suma = 10 + 5               # 15
resta = 10 - 5              # 5
multiplicacion = 10 * 5     # 50
division = 10 / 3           # 3.333...
division_entera = 10 // 3   # 3
resto = 10 % 3              # 1
potencia = 10 ** 2          # 100

# Operaciones con strings
nombre_completo = nombre + " " + apellido  # Concatenación
repetir = "Hola " * 3       # "Hola Hola Hola "
```

### Entrada y salida

```python
# Mostrar información
print("Hola mundo")
print("Mi edad es:", edad)
print(f"Me llamo {nombre} y tengo {edad} años")  # f-strings

# Obtener información del usuario
nombre = input("¿Cómo te llamas? ")
edad = int(input("¿Cuántos años tienes? "))  # Convertir a número
```

## 📦 Estructuras de datos

### Listas

```python
# Crear listas
frutas = ["manzana", "banana", "naranja"]
numeros = [1, 2, 3, 4, 5]
mixta = ["texto", 42, True, 3.14]

# Acceder a elementos
print(frutas[0])        # "manzana" (primer elemento)
print(frutas[-1])       # "naranja" (último elemento)

# Modificar listas
frutas.append("uva")            # Agregar al final
frutas.insert(1, "pera")        # Insertar en posición
frutas.remove("banana")         # Eliminar elemento
ultimo = frutas.pop()           # Eliminar y obtener último

# Operaciones útiles
print(len(frutas))              # Longitud
print("manzana" in frutas)      # ¿Está en la lista?
```

### Diccionarios

```python
# Crear diccionarios (clave: valor)
persona = {
    "nombre": "Carlos",
    "edad": 30,
    "ciudad": "Madrid",
    "estudiante": False
}

# Acceder a valores
print(persona["nombre"])        # "Carlos"
print(persona.get("edad"))      # 30

# Modificar diccionarios
persona["edad"] = 31            # Cambiar valor
persona["trabajo"] = "Programador"  # Agregar nueva clave

# Obtener todas las claves/valores
print(persona.keys())           # dict_keys(['nombre', 'edad', ...])
print(persona.values())         # dict_values(['Carlos', 31, ...])
```

### Tuplas (inmutables)

```python
coordenadas = (10, 20)
colores = ("rojo", "verde", "azul")

# No se pueden modificar después de crear
x, y = coordenadas  # Desempaquetado
print(f"X: {x}, Y: {y}")
```

## 🔄 Control de flujo

### Condicionales

```python
edad = int(input("¿Cuántos años tienes? "))

if edad >= 18:
    print("Eres mayor de edad")
elif edad >= 13:
    print("Eres adolescente")
else:
    print("Eres menor de edad")

# Operadores de comparación: ==, !=, <, >, <=, >=
# Operadores lógicos: and, or, not
```

### Bucles

```python
# Bucle for (para iterar)
frutas = ["manzana", "banana", "naranja"]

for fruta in frutas:
    print(f"Me gusta la {fruta}")

# Bucle con rango
for i in range(5):          # 0, 1, 2, 3, 4
    print(f"Número: {i}")

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(f"Número: {i}")

# Bucle while (mientras se cumpla condición)
contador = 0
while contador < 5:
    print(f"Contador: {contador}")
    contador += 1  # Incrementar

# Control de bucles
for i in range(10):
    if i == 3:
        continue  # Saltar esta iteración
    if i == 7:
        break     # Salir del bucle
    print(i)
```

## 🔧 Funciones

```python
# Definir funciones
def saludar():
    print("¡Hola!")

def saludar_persona(nombre):
    print(f"¡Hola, {nombre}!")

def sumar(a, b):
    resultado = a + b
    return resultado  # Devolver valor

# Usar funciones
saludar()                           # ¡Hola!
saludar_persona("Ana")              # ¡Hola, Ana!
total = sumar(5, 3)                 # total = 8

# Funciones con parámetros por defecto
def presentarse(nombre, edad=25):
    print(f"Soy {nombre} y tengo {edad} años")

presentarse("Luis")                 # Usa edad=25
presentarse("María", 30)            # Usa edad=30

# Funciones con argumentos variables
def sumar_todos(*numeros):
    return sum(numeros)

print(sumar_todos(1, 2, 3, 4))      # 10
```

## 🏗️ Programación orientada a objetos

```python
# Definir una clase
class Persona:
    def __init__(self, nombre, edad):  # Constructor
        self.nombre = nombre           # Atributo
        self.edad = edad
    
    def saludar(self):                 # Método
        return f"Hola, soy {self.nombre}"
    
    def cumplir_anos(self):
        self.edad += 1
        print(f"¡Feliz cumpleaños! Ahora tengo {self.edad} años")

# Crear objetos (instancias)
persona1 = Persona("Ana", 25)
persona2 = Persona("Carlos", 30)

# Usar objetos
print(persona1.saludar())           # "Hola, soy Ana"
persona1.cumplir_anos()             # "¡Feliz cumpleaños! Ahora tengo 26 años"

# Herencia
class Estudiante(Persona):
    def __init__(self, nombre, edad, carrera):
        super().__init__(nombre, edad)  # Llamar constructor padre
        self.carrera = carrera
    
    def estudiar(self):
        return f"{self.nombre} está estudiando {self.carrera}"

estudiante = Estudiante("Luis", 20, "Ingeniería")
print(estudiante.saludar())         # Hereda método de Persona
print(estudiante.estudiar())        # Método propio
```

## 📁 Manejo de archivos

```python
# Escribir archivo
with open("mi_archivo.txt", "w", encoding="utf-8") as archivo:
    archivo.write("¡Hola mundo!\n")
    archivo.write("Esta es la segunda línea.\n")

# Leer archivo completo
with open("mi_archivo.txt", "r", encoding="utf-8") as archivo:
    contenido = archivo.read()
    print(contenido)

# Leer línea por línea
with open("mi_archivo.txt", "r", encoding="utf-8") as archivo:
    for linea in archivo:
        print(linea.strip())  # strip() elimina saltos de línea

# Agregar al archivo
with open("mi_archivo.txt", "a", encoding="utf-8") as archivo:
    archivo.write("Nueva línea agregada.\n")

# Manejar errores
try:
    with open("archivo_inexistente.txt", "r") as archivo:
        contenido = archivo.read()
except FileNotFoundError:
    print("El archivo no existe")
```

## 📚 Bibliotecas útiles

### Bibliotecas incorporadas

```python
# datetime - Para fechas y horas
from datetime import datetime, date

ahora = datetime.now()
hoy = date.today()
print(f"Ahora: {ahora}")
print(f"Hoy: {hoy}")

# random - Para números aleatorios
import random

numero_aleatorio = random.randint(1, 10)
fruta_aleatoria = random.choice(["manzana", "banana", "naranja"])

# math - Operaciones matemáticas
import math

print(math.sqrt(16))        # Raíz cuadrada: 4.0
print(math.pi)              # Pi: 3.141592653589793

# os - Interacción con el sistema operativo
import os

print(os.getcwd())          # Directorio actual
```

### Bibliotecas externas (instalar con pip)

```bash
# Instalar bibliotecas
pip install requests pandas matplotlib
```

```python
# requests - Para hacer peticiones HTTP
import requests

respuesta = requests.get("https://api.github.com/users/octocat")
datos = respuesta.json()
print(datos["name"])

# pandas - Para análisis de datos
import pandas as pd

datos = {"nombre": ["Ana", "Luis", "María"], "edad": [25, 30, 28]}
df = pd.DataFrame(datos)
print(df)

# matplotlib - Para gráficos
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [1, 4, 9, 16, 25]
plt.plot(x, y)
plt.title("Mi primer gráfico")
plt.show()
```

## 💡 Proyectos para practicar

### 1. Calculadora básica

```python
def calculadora():
    print("=== CALCULADORA ===")
    
    while True:
        try:
            num1 = float(input("Primer número: "))
            operacion = input("Operación (+, -, *, /): ")
            num2 = float(input("Segundo número: "))
            
            if operacion == "+":
                resultado = num1 + num2
            elif operacion == "-":
                resultado = num1 - num2
            elif operacion == "*":
                resultado = num1 * num2
            elif operacion == "/":
                if num2 != 0:
                    resultado = num1 / num2
                else:
                    print("Error: No se puede dividir por cero")
                    continue
            else:
                print("Operación no válida")
                continue
            
            print(f"Resultado: {resultado}")
            
            if input("¿Otra operación? (s/n): ").lower() != 's':
                break
                
        except ValueError:
            print("Error: Ingresa números válidos")

calculadora()
```

### 2. Juego de adivinanza

```python
import random

def juego_adivinanza():
    numero_secreto = random.randint(1, 100)
    intentos = 0
    max_intentos = 7
    
    print("=== JUEGO DE ADIVINANZA ===")
    print("Adivina el número entre 1 y 100")
    print(f"Tienes {max_intentos} intentos")
    
    while intentos < max_intentos:
        try:
            intento = int(input(f"Intento {intentos + 1}: "))
            intentos += 1
            
            if intento == numero_secreto:
                print(f"¡Felicidades! Adivinaste en {intentos} intentos")
                break
            elif intento < numero_secreto:
                print("El número es mayor")
            else:
                print("El número es menor")
                
            if intentos == max_intentos:
                print(f"Se acabaron los intentos. El número era {numero_secreto}")
                
        except ValueError:
            print("Por favor, ingresa un número válido")

juego_adivinanza()
```

### 3. Lista de tareas

```python
class ListaTareas:
    def __init__(self):
        self.tareas = []
    
    def agregar_tarea(self, tarea):
        self.tareas.append({"tarea": tarea, "completada": False})
        print(f"Tarea '{tarea}' agregada")
    
    def completar_tarea(self, indice):
        if 0 <= indice < len(self.tareas):
            self.tareas[indice]["completada"] = True
            print(f"Tarea completada: {self.tareas[indice]['tarea']}")
        else:
            print("Índice de tarea no válido")
    
    def mostrar_tareas(self):
        if not self.tareas:
            print("No hay tareas")
            return
        
        print("\n=== MIS TAREAS ===")
        for i, tarea in enumerate(self.tareas):
            estado = "✓" if tarea["completada"] else "✗"
            print(f"{i}. [{estado}] {tarea['tarea']}")
    
    def eliminar_tarea(self, indice):
        if 0 <= indice < len(self.tareas):
            tarea_eliminada = self.tareas.pop(indice)
            print(f"Tarea eliminada: {tarea_eliminada['tarea']}")
        else:
            print("Índice de tarea no válido")

# Uso del programa
def main():
    lista = ListaTareas()
    
    while True:
        print("\n1. Agregar tarea")
        print("2. Completar tarea")
        print("3. Mostrar tareas")
        print("4. Eliminar tarea")
        print("5. Salir")
        
        opcion = input("Elige una opción: ")
        
        if opcion == "1":
            tarea = input("Nueva tarea: ")
            lista.agregar_tarea(tarea)
        elif opcion == "2":
            lista.mostrar_tareas()
            try:
                indice = int(input("Número de tarea a completar: "))
                lista.completar_tarea(indice)
            except ValueError:
                print("Ingresa un número válido")
        elif opcion == "3":
            lista.mostrar_tareas()
        elif opcion == "4":
            lista.mostrar_tareas()
            try:
                indice = int(input("Número de tarea a eliminar: "))
                lista.eliminar_tarea(indice)
            except ValueError:
                print("Ingresa un número válido")
        elif opcion == "5":
            print("¡Hasta luego!")
            break
        else:
            print("Opción no válida")

if __name__ == "__main__":
    main()
```

## 📖 Recursos adicionales

### Documentación oficial
- [Python.org](https://docs.python.org/es/3/) - Documentación oficial en español

### Cursos online gratuitos
- [Codecademy Python](https://www.codecademy.com/learn/learn-python-3)
- [freeCodeCamp Python](https://www.freecodecamp.org/learn/scientific-computing-with-python/)
- [Python.org Tutorial](https://docs.python.org/es/3/tutorial/)

### Libros recomendados
- "Python Crash Course" - Eric Matthes
- "Automate the Boring Stuff with Python" - Al Sweigart (gratis online)
- "Learn Python the Hard Way" - Zed Shaw

### Plataformas de práctica
- [HackerRank](https://www.hackerrank.com/domains/python)
- [LeetCode](https://leetcode.com/)
- [Codewars](https://www.codewars.com/)
- [Python.org Exercises](https://wiki.python.org/moin/BeginnersGuide/Programmers)

### IDEs recomendados
- **Visual Studio Code** (gratuito, muy popular)
- **PyCharm Community** (gratuito)
- **IDLE** (viene con Python)
- **Jupyter Notebook** (para ciencia de datos)

### Comunidades
- [Stack Overflow](https://stackoverflow.com/questions/tagged/python)
- [Reddit r/Python](https://www.reddit.com/r/Python/)
- [Python Discord](https://discord.gg/python)

## 🎯 Próximos pasos

1. **Practica diariamente**: Aunque sean 15-30 minutos
2. **Construye proyectos**: Aplica lo que aprendes
3. **Lee código de otros**: Explora repositorios en GitHub
4. **Únete a comunidades**: Haz preguntas y ayuda a otros
5. **Especialízate**: Elige un área (web, datos, IA, etc.)

### Rutas de especialización

- **Desarrollo Web**: Django, Flask, FastAPI
- **Ciencia de Datos**: Pandas, NumPy, Matplotlib, Seaborn
- **Inteligencia Artificial**: TensorFlow, PyTorch, Scikit-learn
- **Automatización**: Selenium, BeautifulSoup, Requests
- **Desarrollo de Juegos**: Pygame, Panda3D

## 🤝 Contribuir

¿Encontraste un error o tienes una sugerencia? 
- Abre un issue
- Envía un pull request
- Comparte esta guía con otros

---

**¡Feliz programación! 🐍✨**

> "La mejor manera de aprender a programar es programando" - Unknown

*Última actualización: Septiembre 2024*
