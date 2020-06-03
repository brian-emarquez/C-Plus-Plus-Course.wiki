
C++ es un lenguaje de programación diseñado en 1979 por Bjarne Stroustrup. La intención de su creación fue extender al lenguaje de programación C mecanismos que permiten la manipulación de objetos. En ese sentido, desde el punto de vista de los lenguajes orientados a objetos, el C++ es un lenguaje híbrido.

Posteriormente se añadieron facilidades de programación genérica, que se sumaron a los paradigmas de programación estructurada y programación orientada a objetos. Por esto se suele decir que el C++ es un lenguaje de programación multiparadigma.

Actualmente existe un estándar, denominado ISO C++, al que se han adherido la mayoría de los fabricantes de compiladores más modernos. Existen también algunos intérpretes, tales como ROOT.

El nombre "C++" fue propuesto por Rick Mascitti en el año 1983, cuando el lenguaje fue utilizado por primera vez fuera de un laboratorio científico. Antes se había usado el nombre "C con clases". En C++, la expresión "C++" significa "incremento de C" y se refiere a que C++ es una extensión de C.


C ++ development environment

<img src=https://raw.githubusercontent.com/BrianMarquez3/C-Plus-Plus-Course/master/images/demo.PNG>


---

# Indice

- [Características de C++](#caracteristicas)
- [Ejemplo](#Ejemplo)
- [Tipos de datos](#Tipos-de-datos)
  - [Tamaños asociados](#Tamaños-asociados)
  - [Wchar_t](#suggested-software)
  - [La palabra reservada "void"](#suggested-software)
  - [La palabra "NULL"](#suggested-software)
- [Principios](#organization)
- [El concepto de clase](#organization)
  - [Constructores](#pages-and-artboards)
  - [Destructores](#pages-and-artboards)
  - [Funciones miembro](#pages-and-artboards)
  - [Plantillas](#pages-and-artboards)
  - [Herencia](#pages-and-artboards)


## Caracteristicas

  - Su sintaxis es heredada del lenguaje C.
  - Programa orientado a objetos (POO).
  - Permite la agrupación de instrucciones.
  - Lenguaje muy didáctico, con este lenguaje puedes aprender muchos otros lenguajes con gran facilidad.
  - Es portátil y tiene un gran número de compiladores en diferentes plataformas y sistemas operativos.
  - Permite la separación de un programa en módulos que admiten compilación independiente.
  - Es un lenguaje de alto nivel.

### Ejemplo

El siguiente programa lee por teclado un año y calcula y muestra si es bisiesto. Para realizar el cálculo utiliza una función llamada bisiesto.
La función bisiesto recibe el año leído por teclado, comprueba si es o no bisiesto y devuelve 1 si lo es ó 0 si no lo es.

```
#include <iostream>
using namespace std;
int bisiesto(int);   //declaración o prototipo de la función
int main()
{
   int anio;
   cout<<"Introduce a"<<(char)164<<"o: "; //164 ascii de ñ
   cin >> anio;
   if(bisiesto(anio))  //llamada a la función
      cout << "Bisiesto" << endl;
   else
      cout << "No es bisiesto" << endl;
   system("pause"); 
}
int bisiesto(int a)   //definición de la función    
{
    if(a%4==0 and a%100!=0 or a%400==0)
        return 1;
    else
        return 0;
}
```

### Tipos de Datos

| Types                               | Description          |
| ----------------------------------- | -------------------- |
| `char`          | Caracteres.                                      |
| `short`, `int`, `long`, `long long`   | Enteros.                   |
| `float`, `double`, `long double`      | Números en coma flotante.  |
| `bool`                                | Booleanos.                 |
| `void`                                | Vacío.                     |

El modificador `unsigned` se puede aplicar a enteros para obtener números sin signo (por omisión los enteros contienen signo), con lo que se consigue un rango mayor de números naturales.

## Tamaños Asociados
Según la máquina y el compilador que se utilice los tipos primitivos pueden ocupar un determinado tamaño en memoria. La siguiente lista ilustra el número de bits que ocupan los distintos tipos primitivos en la arquitectura [x86](https://es.wikipedia.org/wiki/X86) 

Otras arquitecturas pueden requerir distintos tamaños de tipos de datos primitivos. C++ no dice nada acerca de cuál es el número de bits en un byte, ni del tamaño de estos tipos; más bien, ofrece solamente las siguientes "garantías de tipos"


Tamaños de tipos primitivos bajo i386 (GCC)                         
| Types                                 | number of bits             |
| ------------------------------------- | -------------------------- |
| `char`                                | Caracteres.                |
| `int`                                 | Enteros.                   |
| `float`                               | Números en coma flotante.  |
| `double`                              | Booleanos.                 |
