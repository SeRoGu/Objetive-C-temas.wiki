## Crear una cadena de texto y visualizarla
Cuando utilizamos NSLog y se trata de NSString utilizamos %@.

    NSString * miCadena = @"Hola soy una cadena de texto.";
    NSLog(@" %@", miCadena);

## Crear una cadena de texto mutable

    NSMutableString * miCadena = [NSMutableString stringWithString: @ "Hola soy una cadena de texto que puede ser modificada."];

## Modificar cadena de texto mutable
añadir texto a esta cadena Cuando utilizamos NSLog y se trata de NSString utilizamos %@.

    NSMutableString * miCadena= [NSMutableString stringWithString: @"Hola soy una cadena"];
    [miCadena appendFormat:@" y estoy siendo modificada"];
    [miCadena appendFormat:@" dos veces."];
    NSLog (@" %@", miCadena);

Copiar el contenido de una cadena.

    NSString * miCadena = @"Hola soy una cadena de texto.";
    NSString * miCadena2 = miCadena;

Medir la longitud de una cadena
Cuando utilizamos NSLog y se trata de int utilizamos %i o %d. Utilizaremos el método len.

    int len = [@"Hola soy una cadena de texto." length];

## Buscar una palabra dentro de nuestra cadena
Buscar y medir de cuántas letras está compuesta. Hay que tener en cuenta que la posición comienza en 0. En NSLog volvemos a utilizar $i o %d para mostrar un integer. Utilizaremos rangeOfString.

    NSString * miCadena = @"Hola soy una cadena de texto.";
    NSRange detectar;
    detectar = [miCadena rangeOfString: @"soy"];
    NSLog (@"Se ha encontrado una coincidencia en la posición: %i", detectar.location);
    NSLog (@"Está tiene %i caracteres.", detectar.length);
 
## Verificar que la búsqueda existe
En el ejemplo anterior, podemos encontrarnos con el caso de no encontrar la palabra porque no esté incluida en la cadena de texto. Para evitar problemas de este tipo, debemos verificar siempre que esta palabra existe en alguna posición de nuestra cadena con NSNotFound.

    NSString * miCadena = @"Hola soy una cadena de texto.";
    NSRange detectar;
    detectar = [miCadena rangeOfString: @"@eneakao"];
    if (detectar.location == NSNotFound) {
        NSLog(@"La palabra que buscas no existe.");
    }else{
        NSLog (@"Se ha encontrado una coincidencia en la posición: %i", detectar.location);
       NSLog (@"Está tiene %i caracteres.", detectar.length);
    }
 
## Sustituir parte de la cadena por su posición
Sustituir un trozo de la nuestra cadena por otra cadena. Debemos tener en cuenta que para esto vamos a utilizar la posición desde dónde queremos sustituir y cuántos caracteres vamos a sustituir. Utilizaremos el método replaceCharactersInRange.

    NSMutableString * miCadena = [NSMutableString stringWithString: @"Esta es mi cadena de texto modificable"];
    [miCadena replaceCharactersInRange: NSMakeRange(11, 6) withString: @"*******"];
    NSLog (@" %@", miCadena);
 
## Sustituir parte de la cadena por búsqueda
Sustituir un trozo de la nuestra cadena por otra cadena. Debemos tener en cuenta que para hacer esta sustitución buscaremos el trozo a sustituir en concreto. Utilizaremos el método replaceCharactersInRange.

    NSMutableString * miCadena = [NSMutableString stringWithString: @"Hola soy una cadena de texto."];
    [miCadena replaceCharactersInRange: [miCadena rangeOfString: @"soy"] withString: @"era"];
    NSLog(@" %@", miCadena);

## Eliminar un trozo de cadena
Eliminar un trozo de la nuestra cadena. Debemos tener en cuenta que para hacer esta sustitución buscaremos el trozo a eliminar en concreto. Utilizaremos el método deleteCharactersInRange.

    NSMutableString * miCadena = [NSMutableString stringWithString: @"Hola soy una entrada de texto."];
    [miCadena deleteCharactersInRange: [miCadena rangeOfString: @" de texto"]];
    NSLog(@" %@", miCadena);

Todavía nos faltan algunas cosas trabajando con cadenas de texto, pero lo voy a dejar para la siguiente entrada, creo que se puede hacer muy pesada si lo pongo todo en una.
Si alguien necesita realizar alguna operación determinada con su cadena y no lo consigue, que deje un comentario en la entrada y veremos como solucionarlo.

## Cargar TXT a un string
    
    NSError *error;
    NSString *contenido = [NSString
               stringWithContentsOfFile: @"texto.txt"
                               encoding: NSASCIIStringEncoding
                                  error: &error];