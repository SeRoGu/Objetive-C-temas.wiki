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

## NSAssert
### Declaration

    #define NSAssert(condition, desc, ...)
[https://developer.apple.com/documentation/foundation/nsassert?preferredLanguage=occ](https://developer.apple.com/documentation/foundation/nsassert?preferredLanguage=occ)
Parameters
condition
An expression that evaluates to YES or NO.
desc
An NSString object that contains a printf-style string containing an error message describing the failure condition and placeholders for the arguments.
...
The arguments displayed in the desc string.
Discussion
The NSAssert macro evaluates the condition and serves as a front end to the assertion handler.
Each thread has its own assertion handler, which is an object of class NSAssertionHandler. When invoked, an assertion handler prints an error message that includes the method and class names (or the function name). It then raises an NSInternalInconsistencyException exception. If condition evaluates to NO, the macro invokes 
handleFailureInMethod:object:file:lineNumber:description:
on the assertion handler for the current thread, passing desc as the description string.
This macro should be used only within Objective-C methods.
Assertions are disabled if the preprocessor macro NS_BLOCK_ASSERTIONS is defined or the ENABLE_NS_ASSERTIONS Xcode build setting is disabled.
Important
Do not call functions with side effects in the condition parameter of this macro. The condition parameter is not evaluated when assertions are disabled, so if you call functions with side effects, those functions may never get called when you build the project in a non-debug configuration.
Note
Not all release configurations disable assertions by default.

