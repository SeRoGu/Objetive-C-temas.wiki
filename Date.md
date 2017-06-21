# Date

[http://www.jtech.ua.es/cursos/apuntes/moviles/dai2013/sesion02-apuntes.html#Tipos+de+datos+b%C3%A1sicos](http://www.jtech.ua.es/cursos/apuntes/moviles/dai2013/sesion02-apuntes.html#Tipos+de+datos+b%C3%A1sicos)

Otro tipo de datos que normalmente necesitaremos tratar en nuestras aplicaciones son las fechas. En Objective-C las fechas se encapsulan en NSDate. Muchos de los métodos de dicha clase toman como parámetro datos del tipo NSTimeInterval, que equivale a double, y corresponde al tiempo en segundos (con una precisión de submilisegundos).

La forma más rápida de crear un objeto fecha es utilizar su inicializador (o factoría) sin parámetros, con lo que se creará un objeto representando la fecha actual.

    NSDate *fechaActual = [NSDate date];

También podemos crear la fecha especificando el número de segundos desde la fecha de referencia (1 de enero de 1970 a las 0:00).

    NSDate *fecha = [NSDate dateWithTimeIntervalSince1970: segundos];

De la misma forma que en el caso de las cadenas, podemos comparar fechas con el método compare, que también nos devolverá un valor de la enumeración NSComparisonResult.

## Componentes de la fecha
El objeto NSDate representa una fecha simplemente mediante el número de segundos transcurridos desde la fecha de referencia. Sin embargo, muchas veces será necesario obtener los distintos componentes de la fecha de forma independiente (día, mes, año, hora, minutos, segundos, etc). Estos componentes se encapsulan como propiedades de la clase NSDateComponents.

Para poder obtener los componentes de una fecha, o crear una fecha a partir de sus componentes, necesitamos un objeto calendario NSCalendar:

    NSDate *fecha = [NSDate date];
    NSCalendar *calendario = [NSCalendar currentCalendar];
    NSDateComponents *componentes = [currentCalendar components:(NSDayCalendarUnit | NSMonthCalendarUnit | 
                NSYearCalendarUnit) fromDate:fecha];
    NSInteger dia = [componentes day];
    NSInteger mes = [componentes month];
    NSInteger anyo = [componentes year];

Con el método de clase currentCalendar obtenemos una instancia del calendario correspondiente al usuario actual. Con el método components:fromDate: de dicho calendario podemos extraer los componentes indicados de la fecha (objeto NSDate) que proporcionemos. Los componentes se especifican mediante una máscara que se puede crear a partir de los elementos de la enumeración NSCalendarUnit, y son devueltos mediante un objeto de tipo NSDateComponents que incluirá los componentes solicitados como campos.

También se puede hacer al contrario, crear un objeto NSDateComponents con los campos que queramos para la fecha, y a partir de él obtener un objeto NSDate:

    NSDateComponents *componentes = [[NSDateComponents alloc] init];
    [componentes setDay: dia];
    [componentes setMonth: mes];
    [componentes setYear: anyo];
 
    NSDate *fecha = [calendario dateFromComponents: componentes];
    [componentes release];

Con el calendario también podremos hacer operaciones con fechas a partir de sus componentes. Por ejemplo, podemos sumar valores a cada componentes con dateByAddingComponents:toDate:, u obtener la diferencia entre dos fechas componente a componente con components:fromDate:toDate:options:.

## Formato de fechas
Podemos dar formato a las fecha con NSDateFormatter. La forma más sencilla es utilizar alguno de los estilos predefinidos en la enumeración NSDateFormatterStyle (NSDateFormatterNoStyle, NSDateFormatterShortStyle, NSDateFormatterMediumStyle, NSDateFormatterLongStyle, NSDateFormatterFullStyle):

    NSDateFormatter formato = [[NSDateFormatter alloc] init];             
    [formato setTimeStyle: NSDateFormatterNoStyle];
    [formato setDateStyle: NSDateFormatterFullStyle];
 
    NSString *cadena = [formato stringFromDate: fecha];
    [formato release];

Podemos también especificar un formato propio mediante un patrón con setDateFormat:

    [formato setDateFormat: @"dd/MM/yyyy HH:mm"];

También podremos utilizar nuestro objeto de formato para parsear fechas con dateFromString:

    NSDate *fecha = [formato dateFromString: @"20/06/2012 14:00"];
