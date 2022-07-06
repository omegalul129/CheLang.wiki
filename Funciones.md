## Funciones:
      definime => def / function
      (a, b, c) => (a, b, c)
      => =>  () => expr (Solo una expresion. No tiene "hastaaca" final.)
      hastaaca => } (Aceptando mas de una expresion)
      tirame => return

      definime fibonacci(n)=> ponele que n anda por 0 tonce 0 oSi n anda por 1 tonce 1 aLoSumo (fibonacci(n meno 1) ma fibonacci(n meno 2))

      definime fibonacci(n) => 
            ponele que n anda por 0 tonce
                  tirame 0 
            oSi n anda por 1 tonce 
                  tirame 1 
            aLoSumo 
                  tirame (fibonacci(n meno 1) ma fibonacci(n meno 2))
            hastaaca
      
      Cuchame( fibonacci(10) ) (just one expr (the if))

      definime welcome()
            che name es Traeme("Decime tu nombre, dale :")
            Cuchame("Que onda " ma name ma ". Todo bien?")
      hastaaca

      welcome()   (Tiene varias expresiones. Declara la variable y le manda al Cuchame)

## Cosas de fabrica:
### Constantes:
            "Milanesa" = "Carne"
            "Macri" = "Gato"
            "AltoGuiso" = 15
            "Vacio" =  Empty (Ojo que no se puede operar con esto. Es como un cirujano con parkinson)
            "Inviable" =  Number.null
            "Chamuyo" =  Number.false
            "Posta" =  Number.true
            "Pi" =  Number.math_PI

### Funciones:
            Cuchame()         => print()              => Imprimir en consola
            CuchameRet()      => return print         => Retorna el print
            Traeme()          => input("input str"?)  => Input en consola
            TraemeNumerito()  => input("input str"?) (int) => Input en consola (Solo numeros)
            Limpiame()        => clear console        => Limpia consola
            clear()           => clear console        => Limpia consola
            EsNumerito()      => isNumber(int)        => True si es numero, false si no
            EsTexto()         => isString(str)        => True si es string, false si no
            EsLista()         => isList([])           => True si es lista, false si no
            EsFuncion()       => isFunc(fun)          => True si es funcion, false si no
            Agregale()        => append(list, element) => Le agrega un elemento a una lista
            Rajale()          => pop(list, index)     => Le saca un elemento a una lista
            Metele()          => extend(listA,listB)  => Agrega una lista a otra
            TaLargo()         => len(list or string)  => Retorna la longitud de la lista o string
            Correme()         => run("path/file.che") => Ejecuta un archivo (Solo .che)
            Chorro()          => Probalo que esta re piola
            Argentina()       => Probalo que esta re piola
            Boludear(n)       => sleep(seconds)       => Espera n segundos
            Viborita(str)     => eval(str) => Usa python adentro de CheLang. Re pawerful. Retorna el return de python en string
            ANumerito(n-str)  => int(n-str)           => Convierte string o numero a int
            AFlotantito(n-str)=> float(n-str)         => Convierte string o numero a float
            ATextito(*)       => str(*)               => Convierte string o numero a string
            FloatYPico(n-str) => float(n-str) +- .5   => Da un float mas o menos cerca al numero
            Dolar()           => Tira el precio del dolar actual  => Tira el precio actual del dolar
            Campora()         => Probalo que esta re piola
            HalloEbribodi()   => Probalo que esta re piola
            Sumate(list[n])   => sum(list[n])         => Retorna la suma de la lista, solo numeros
            ElMasGrande()     => Probalo que esta re piola

(En ejemplos/ejemplo.che esta todo practico, se puede correr y demas)