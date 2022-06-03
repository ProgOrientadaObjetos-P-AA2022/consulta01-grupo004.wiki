# Consulta Primer Bimestre
Integrantes: Daniel Flores, Tais Balcázar
### Clases
Una clase puede ser considerada un plano o un objeto constructor para crear objetos.
Para crear una clase se emplea la palabra reservada `class` y posteriormente el nombre 
que se le dará. Por ejemplo: `class Alumno: pass`
la palabra reservada `pass` sirve para rellenar un espacio requerido, como tal no tiene ninguna función.
Como sabemos las clases pueden tener funciones conocidas como _métodos_. En python para indicar que un método pertenece a una clase
se escribe el código indentado cuatro espacios, o un "_Tab_".

    class Alumno:                                           

        def saludar(self):                                      
            print("¡Hola Alumno!")

    class Profesor:

        def saludar(self):
            print("¡Hola Profesor!")
Como buena práctica en Python las clases se nombran sin guiones bajos y poniendo en mayúscula la primera letra de cada palabra).
### Constructores
En Programación Orientada a Objetos (POO), un constructor es una subrutina cuya misión es inicializar un objeto de una clase. En el constructor se asignan los valores iniciales del nuevo objeto.
El constructor en Python siempre toma un parámetro, es decir, un puntero al objeto que llama. El constructor predeterminado es un constructor simple que no acepta ningún argumento. Su definición tiene solo un argumento que es una referencia a la instancia que se está construyendo (Constructores En Python – Acervo Lima, 2021)

_Ejemplo de constructor no parametrizado o predeterminado en Python._

    class Persona:                                           

        def _init_(self):                                      
            print("Función del constructor")

    if __name__ == "__main__"  
            p1 = Persona()

_**Explicación**_

Creamos un constructor no parametrizado para la clase Persona y creamos un objeto de clase Persona en la función main. El constructor fue llamado cuando creamos el objeto con p1 = Persona().

En Python no podemos definir varios constructores para una sola clase, lo que podemos hacer es utilizar un constructor de parámetros predeterminado, el cual asigna automáticamente un valor a sus atributos de clase si no se pasa ningún parámetro al crear el objeto de clase. El constructor de parámetros predeterminado asigna el valor especificado al atributo de clase si se especifica algún valor durante la creación del objeto. El constructor parametrizado toma su primer argumento como una referencia a la instancia que se está construyendo conocida como self y el resto de los argumentos son proporcionados por el programador.

_Ejemplo de constructor parametrizado en Python._


      class Suma: 
        num_uno = 0
        num_dos= 0
        resultado = 0
                                          
        def __init__(self, u, d): 
        self.uno = u 
        self.dos = d 
      
        def display(self): 
        print("El primer número es = " + str(self.uno)) 
        print("El segundo número es = " + str(self.dos)) 
        print("La suma de los números es = " + str(self.resultado)) 
  
        def calcular(self): 
        self.resultado = self.uno + self.dos
     
      obj = Suma(30, 20) 

      obj.calcular() 

      obj.display()




 
### Objetos
Los objetos son una encapsulación de variables y funciones en una sola entidad. Los objetos obtienen sus variables y funciones de las clases.
Se puede crear múltiples objetos diferentes que sean de la misma clase (que tengan las mismas variables y funciones definidas). Sin embargo, cada objeto contiene copias independientes de las variables definidas en la clase.

Los objetos clase soportan dos tipos de operaciones: hacer referencia a atributos e instanciación.

Para hacer referencia a atributos se usa la sintaxis estándar de todas las referencias a atributos en Python: objeto.nombre. Los nombres de atributo válidos son todos los nombres que estaban en el espacio de nombres de la clase cuando ésta se creó.

La instanciación de clases usa la notación de funciones. El objeto de clase es una función sin parámetros que retorna una nueva instancia de la clase

La operación de instanciación («llamar» a un objeto clase) crea un objeto vacío. Muchas clases necesitan crear objetos con instancias en un estado inicial particular. Por lo tanto una clase puede definir un método especial llamado __init__().
                                   
         def __init__(self):
            self.data = []



## Bibliografía
Anónimo. (22 de 01 de 2022). Constructores en Python. Obtenido de Delftstack: https://www.delftstack.com/es/howto/python/python-multiple-constructors/#:~:text=Constructores%20en%20Python,-En%20lenguajes%20de&text=La%20funci%C3%B3n%20constructora%20se%20utiliza,()%20para%20todas%20las%20clases.

J2LOGO. (2020). Programación orientada a objetos (POO) en Python. Obtenido de J2LOGO: https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#:~:text=Python%20es%20un%20lenguaje%20orientado%20a%20objetos,-S%C3%AD%2C%20soy%20un&text=Cuando%20creas%20una%20variable%20y,Y%20as%C3%AD%20podr%C3%ADa%20seguir%20indefinidamente.

Python.org. (3 de 6 de 2022). Clases — documentación de Python - 3.10.4. Obtenido de Python.org: https://docs.python.org/es/3/tutorial/classes.html#class-definition-syntax

Castellano., P. e. (https://programacion.net/articulo/como_funcionan_las_clases_y_objetos_en_python_1505 de 2021). Como funcionan las clases y objetos en Python. Obtenido de Programación en Castellano.

Ecured.cu. (2022). Clase (Programación) . Obtenido de Ecured.cu: https://www.ecured.cu/Clase_(Programaci%C3%B3n)

Python, R. (21 de 12 de 2017). Clases y orientación a objetos. Obtenido de Recursos Python: https://recursospython.com/guias-y-manuales/clases-y-orientacion-a-objetos/

Recursospython.com. (2013). Clases - Tutorial de Python. Obtenido de Recursospython.com: https://tutorial.recursospython.com/clases/

W3schools.com. (2022). Python Classes. Obtenido de W3schools.com: https://www.w3schools.com/python/python_classes.asp



