# Los 4 tipos de polimorfismo en POO y C#
Código utilizado para el video publicado en youtube, que expone los 4 tipos de polimorfismo en POO y C#, son los siguientes:

1) **Sobrecarga** (overloading)

2) **Coerción** (data type conversion)

3) **Paramétrico** (generics)

4) **Herencia** (Inheritance)

## 1. Polimorfismo por sobrecarga
Podemos observar dos formas del método “Sumar” según las respectivas firmas que posee, una recibe dos enteros y retorna su suma algebraica, la otra recibe dos strings y retorna su concatenación. Por este motivo si invocamos al método como sigue: Sumar(1, 3);  retorna un 4 pero si lo invocamos como: Sumar("Llora ", "la calecita"); retorna “Llora la calecita”.
Para conseguir un polimorfismo por sobrecarga (overloading) los métodos deben llamarse igual y diferir en su firma en la cantidad o tipos de parámetro.
```csharp
﻿namespace PolimorfismoPorSobrecarga
{
    internal class Program
    {
        static void Main(string[] args)
        {
            int suma = Sumar(1, 3);  //4
            string conactena = Sumar("Llora ", "la calecita"); //Llora la calecita          
        }

        public static int Sumar(int a, int b)
        { return a + b; }

        public static string Sumar(string a, string b)
        { return string.Concat(a, b); }
    }
}
```

## 2. Polimorfismo por coerción
La coerción es forzar al tipo del parámetro de un método a aceptar otro tipo distinto. Podemos observar cómo se pasa un “int” a un método llamado “MitadDe” que define un “double” en su firma, sin que esto arroje error alguno. Esto evidencia las dos formas que puede tomar el método, funcionando correctamente tanto para un “int” como para un “double”.EL valor es convertido implícitamente, ya que el conjunto de los “int” es un sub conjunto de los “double”. Aunque podemos hacerlo, no es necesario realizar una sobrecarga del método “MitadDe” para definir otro con una firma que reciba un “int”.
```csharp
﻿namespace PolimorfismoPorCoercion
{
    internal class Program
    {
        static void Main(string[] args)
        {
            int a = 1;
            double b = 2.2;

            double mitad = MitadDe(a); //0.5
            mitad = MitadDe(b); //1.1
        }

        static double MitadDe(double dato)
        {
            return dato / 2;
        }
    }
}
```

## 3. Polimorfismo por parámetro
Podemos observar como las instancias de una misma clase, en este caso la clase “List”, toma dos formas, la primera una lista de enteros (“ints”) y la segunda una de cadena de caracteres (“strings”). La primera nos permite implementar la “tablaDelDos” y la segunda una lista con los nombres de los “premiosNovelArgentinos”. Este polimorfismo paramétrico en OOP (Object Oriented Programming) es implementado mediante “Generics” en el lenguaje C#.
```csharp
namespace PolimorfismoPorParametro
{
    internal class Program
    {
        static void Main(string[] args)
        {
            List<int> tablaDelDos = new List<int>();
            tablaDelDos.Add(0);
            tablaDelDos.Add(2);
            tablaDelDos.Add(4);

            List<string> premioNovelArgentinos = new List<string>();
            premioNovelArgentinos.Add("Leloir");
            premioNovelArgentinos.Add("Milstein");
            premioNovelArgentinos.Add("Houssay");            
        }
    }
}
```

## 4. Polimorfismo por herencia
Podemos observar que la propiedad “Sueldo” de un “Empleado” adopta diversas formas o valores, de ahí su característica polimórfica, dependiendo de como se haya creado el objeto, ver operador “new”. De este modo si se trata de un “Empleado” su sueldo será de 100, para un “EmleadoContratado” será de 200 y para un “EmleadoPorHora” de 300 aunque el tipo de objeto es en todos los casos “Empleado”. Observemos como trabajan los modificadores “virtual 
” y “override” siendo este último el causante de reemplazar o sobrescribir el código de la propiedad “Sueldo” definido en la clase base “Empleado”. 
Cundo no se especifica el tipo de polimorfismo, se sobreentiende que estamos en presencia de uno por herencia. 
```csharp
namespace PolimorfismoPorHerencia
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Emleado emleadoX;
            emleadoX = new Emleado();           //Sueldo = 100
            emleadoX = new EmleadoContratado(); //Sueldo = 200
            emleadoX = new EmleadoPorHora();    //Sueldo = 300
        }
    }

    class Emleado
    {
        public virtual int Sueldo { get; } = 100;
    }

    class EmleadoContratado : Emleado
    {
        public override int Sueldo { get; } = 200;      
    }

    class EmleadoPorHora : Emleado
    {
        public override int Sueldo { get; } = 300;
    }
}
```

## Enlaces útiles:

[Video publicado en youtube que explica Los 4 tipos de polimorfismo](https://youtu.be/dPLOs9jHioM)

[Repositorio al código fuente C# utilizado en el video](https://github.com/HoracioAldoTore/Youtube_TiposDePolimorfismo)

[Clases genéricas C#](https://youtu.be/k4UKSHPwRH8)

[POLIMORFISMO La CLAVE de la POO en Java](https://www.youtube.com/watch?v=hcL0-LFYpIc&t=5s)