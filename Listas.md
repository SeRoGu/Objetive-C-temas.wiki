[http://www.jtech.ua.es/cursos/apuntes/moviles/dai2013/sesion03-apuntes.html](http://www.jtech.ua.es/cursos/apuntes/moviles/dai2013/sesion03-apuntes.html)
## Listas
Las listas son colecciones en las que los datos se guardan en un orden determinado. Cada elemento se almacena en un índice de la lista. Las listas se definen mediante los tipos NSArray (inmutable) y NSMutableArray (mutable).

En caso de la versión inmutable, deberemos inicializarlo a partir de sus elementos, ya que al ser inmutable no podremos añadirlos más adelante. En este caso normalmente utilizaremos un constructor que tome como parámetros los elementos de la lista. Este constructor recibe una lista de parámetros terminada en nil:

    NSArray *lista = [NSArray arrayWithObjects: obj1, obj2, obj3, nil];

Es importante no olvidarnos de poner nil al final de la lista. Muchos métodos con número variable de parámetros se definen de esta forma. Podemos consultar la documentación para saber si debe llevar nil al final, o bien fijarnos en la firma del método que aparece en Xcode al autocompletar (si aparece ... nil se trata de una lista acabada en nil). Si no incluimos nil al final obtendremos un warning del compilador y un error en tiempo de ejecución.

Su versión mutable, NSMutableArray, incorpora inicializadores adicionales en los que se indica la capacidad inicial de la lista, aunque ésta podría crecer conforme añadamos datos:

    NSMutableArray *listaMutable = [NSMutableArray arrayWithCapacity: 100];

## Acceso a los elementos de la lista
Podemos saber el número de elementos que tiene una lista con el método count:

    NSUInteger numElementos = [lista count];

Esto se aplicará a cualquier tipo de colección (no exclusivamente a las listas). En el caso de las listas, los índices irán desde 0 hasta count-1. Podemos acceder al objeto que esté en un índice determinado con objectAtIndex:

    id primerObjeto = [lista objectAtIndex: 0];

También podemos buscar el índice en el que está un objeto determinado con indexOfObject:

    NSUInteger indice = [lista indexOfObject: obj];
    if(indice==NSNotFount) {
        // Objeto no encontrado
     }

El objeto proporcionado se comparará con cada objeto de la lista utilizando su método isEqual. Si lo que queremos es buscar la misma instancia, entonces deberemos utilizar indexOfObjectIdenticalTo.

Modificación de los elementos de la lista
En el caso de que nuestra lista sea mutable, podremos modificar la lista de elementos que contiene para añadir, insertar, reemplazar o eliminar elementos:

    // A partir del indice 5 se mueven a la siguiente posición
    [listaMutable insertObject:obj atIndex:5];  
                                     
    // Lo añade al final de la lista
    [listaMutable addObject:obj];              
 
    // A partir del indice 5 se mueven a la anterior posición
    [listaMutable removeObjectAtIndex:5];      
                                     
    // Es más eficiente, con coste constante
    [listaMutable removeLastObject];           
 
    [listaMutable replaceObjectAtIndex:5 withObject:obj];

También podremos encontrar gran cantidad de variantes de los métodos anteriores.

## Conjuntos
Un conjunto es una colección no ordenada de elementos distintos. Dos objetos iguales (según isEqual) no pueden repetirse dentro del conjunto. De la misma forma que las listas, existen en versión inmutable NSSet y mutable NSMutableSet.

Se puede inicializar de forma similar a las listas, según sea mutable o inmutable:

    NSSet *conjunto = [NSSet setWithObjects: obj1, obj2, obj3, nil];
    NSMutableSet *conjuntoMutable = [NSMutableSet setWithCapacity: 100];

Al igual que en las listas, contamos con el método count para conocer el número de elementos del conjunto, y con el método containsObject que nos dirá si el conjunto contiene un determinado objeto.

    BOOL pertenece = [conjunto containsObject: obj];

En el caso de los conjuntos mutables, tenemos métodos para añadir o eliminar elementos:

    // Solo lo añade si no pertenece todavía al conjunto
    [conjuntoMutable addObject:obj];
    [conjuntoMutable removeObject:obj];

Además de estas operaciones, también encontramos métodos para realizar las operaciones habituales sobre conjuntos (unión, intersección, resta, etc).

Existe otra subclase de NSSet a parte de NSMutableSet: NSCountedSet. La diferencia con las anteriores consiste en que en este caso cada objeto lleva asociado un contador que indica cuántas veces se encuentra repetido en el conjunto. Si añadimos varias veces el mismo objeto, lo que estaremos haciendo es incrementar su contador. Podemos obtener el número de veces que se ha añadido un objeto dado con countForObject. Este tipo de conjuntos también se denomina bolsa de objetos.

Diccionarios
Los diccionarios son un tipo de colección en la que cada objeto se encuentra asociado a una clave. Realmente lo que almacenan es un conjunto de pares clave-valor. Igual que en los casos anteriores, tenemos un diccionario inmutable (NSDictionary) y uno mutable (NSMutableDictionary). Los diccionarios equivalen a la colección que en Java se denomina Map.

Al crear un diccionario ya no basta con dar una lista de objetos, sino que necesitaremos también una lista de claves:

    NSDictionary *diccionario =[NSDictionary dictionaryWithObjectsAndKeys: 
              obj1, @"clave1", obj2, @"clave2", obj3, @"clave3", nil];

Las claves pueden ser cualquier tipo de objeto, pero será conveniente que sean cadenas. Podemos también crear un diccionario mutable vacío:

    NSMutableDictionary *diccionarioMutable =  [NSMutableDictionary dictionaryWithCapacity: 100];

No puede haber más de una ocurrencia de la misma clave (esto se comprobará con isEqual). Del diccionario podemos sacar el objeto asociado a una clave con el método objectForKey:

    id obj = [diccionario objectForKey:@"clave1"];

Si no hay ningún objeto asociado a dicha clave, este método nos devolverá nil.

También podemos sacar la lista de todas las claves (allKeys) o de todos los objetos almacenados en el diccionario (allValues). Estas listas se obtendrán como un objeto del tipo NSArray:

    NSArray *claves = [diccionario allKeys];
    NSArray *valores = [diccionario allValues];

En el caso de los diccionarios mutables tenemos también métodos para establecer el objeto asociado a una clave dada, o para borrarlo:

    [diccionario setObject:obj forKey:@"clave1"];
    [diccionario removeObjectForKey:@"clave1"];

## Recorrer las colecciones
La forma más sencilla de recorrer una lista es utilizar la estructura for-in.

    for(id obj in lista) {
        NSLog(@"Obtenido el objeto %@", obj);       
    }

Si sabemos que todos los elementos de la lista son de un tipo concreto, podemos declarar los items con ese tipo. Por ejemplo, si tenemos una lista de cadenas podríamos recorrerlas con:

    for(NSString *cadena in lista) {
        NSLog(@"Obtenida la cadena %@", cadena);        
    }

Con esta estructura también podremos recorrer los elementos pertenecientes a un conjunto y las claves registradas en un diccionario. Si quisiésemos recorrer los objetos de un diccionario, sin tener que pasar por las claves, podríamos hacerlo de la siguiente forma:

    for(id valor in [diccionario allValues]) {
        NSLog(@"Obtenido el objeto %@", valor);             
    }

Lo habitual será recorrer las claves, ya que a partir de ellas es muy sencillo obtener sus valores asociados:

    for(NSString *clave in diccionario) {
        NSLog(@"(%@, %@)", clave, [diccionario objectForKey: clave]);               
    }

También podemos utilizar objetos enumeradores (NSEnumerator) para recorrer las listas. Estos objetos vienen de versiones anteriores de Objective-C en las que no existía la estructura for-in. Actualmente es más sencillo y limpio utilizar dicho tipo de for para recorrer las colecciones.

    NSEnumerator *enumerador = [lista objectEnumerator];
    id obj;
  
    while (obj = [enumerador nextObject]) {
        NSLog(@"Obtenido el objeto %@", valor);             
    }

## Cuidado
Si mientras estamos recorriendo una colección mutable (tanto con for-in como con un enumerador) tratamos de modificarla, obtendremos un error en tiempo de ejecución.
Almacenamiento persistente