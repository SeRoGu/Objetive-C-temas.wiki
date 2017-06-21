Datos NSLog con Data formatters

data formatters iOS
Para NSString se utiliza %@

    #import
    NSString * miCadena = @"Soy el texto almacenado.";
    NSLog(@"Lo que hay en miCadena es: %@", miCadena);

Para números enteros positivos o negativos, integer podemos utilizar %d o %i.

    #import
    int prefijo = 924;
    int telefono = -111222;
    NSLog(@"Mi prefijo es: %d", prefijo);
    NSLog(@"Mi telefono es: %i", telefono);

%x Hexidecimal Integer

%X Hexidecimal Integer

%o Octal Integer

%zu size_t

%p Pointer

%e Float / Double (en notación científica).

%g Float / Double (como %f o %e, en base al valor).

%s C String

%.*s Pascal String

%c Character

%C Unicode Character

%ll Long Long

%llu Unsigned Long Long

%Lf Long Double
