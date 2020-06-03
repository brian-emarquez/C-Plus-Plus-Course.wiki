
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
  - [Wchar_t](#Wchar_t)
  - [La palabra reservada - void](#La-palabra-reservada-void)
  - [La palabra "NULL"](#La-palabra-NULL)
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

## Wchar_t
Para la versión del estándar que se publicó en 1998, se decidió añadir el tipo de dato wchar_t, que permite el uso de caracteres [UNICODE](https://es.wikipedia.org/wiki/Unicode), a diferencia del tradicional char, que contempla simplemente al código de caracteres ASCII extendido. A su vez, se ha definido para la mayoría de las funciones y clases, tanto de C como de C++, una versión para trabajar con wchar_t, donde usualmente se prefija el carácter w al nombre de la función (en ocasiones el carácter es un infijo). Por ejemplo: 

- `strcpy - wstrcpy`
- `std::string - std::wstring`
- `std::cout - std::wcout`

Cabe resaltar que en C se define `wchar_t` como: 
`typedef unsigned short wchar_t;`

## La palabra reservada void
La palabra reservada void define en C++ el concepto de no existencia o no atribución de un tipo en una variable o declaración. Es decir, una función declarada como void no devolverá ningún valor. Esta palabra reservada también puede usarse para indicar que una función no recibe parámetros, como en la siguiente declaración: 

```int funcion (void);```

Aunque la tendencia actual es la de no colocar la palabra "void".
Además se utiliza para determinar que una función no retorna un valor, como en: 

```void funcion (int parametro);```

Cabe destacar que void no es un tipo. Una función como la declarada anteriormente no puede retornar un valor por medio de return: la palabra clave va sola. No es posible una declaración del tipo:

```void t; //Está mal```

En este sentido, void se comporta de forma ligeramente diferente a como lo hace en C, especialmente en cuanto a su significado en declaraciones y prototipos de funciones.
Sin embargo, la forma especial void * indica que el tipo de datos es un puntero. Por ejemplo: 

```void *memoria;```

Indica que memoria es un puntero a alguna parte, donde se guarda información de algún tipo. El programador es responsable de definir estos "algún", eliminando toda ambigüedad. Una ventaja de la declaración "void *" es que puede representar a la vez varios tipos de datos, dependiendo de la operación de cast escogida. La memoria que hemos apuntado en alguna parte, en el ejemplo anterior, bien podría almacenar un entero, un flotante, una cadena de texto o un programa, o combinaciones de estos. Es responsabilidad del programador recordar qué tipo de datos hay y garantizar el acceso adecuado. 

## La palabra NULL
