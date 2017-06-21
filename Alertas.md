## Alerta view

#import <UIKithttps://github.com/SeRoGu/Objetive-C-temas/wiki/Alertas/_edit#/UIKit.h>
@interface ViewController : UIViewController
- (IBAction)mostrarMensaje:(id)sender;
@end
 
#import "ViewController.h"
@interface ViewController ()
@end
@implementation ViewController
- (IBAction)mostrarMensaje:(id)sender {
    UIAlertView *message = [[UIAlertView alloc] initWithTitle:@"Untitled.es"  message:@"Esto es una alerta"
                    delegate:nil  cancelButtonTitle:@"Muy bien"  otherButtonTitles:nil];
    [message show];
}
@end

___________________________________
ALERTA VIEW varios botones  
http://untitled.es/alertas-uialertview-con-ios-varios-botones/

#import <UIKit/UIKit.h>
@interface ViewController : UIViewController <UIAlertViewDelegate> {
    IBOutlet UILabel *frase;
}
- (IBAction)mostrarMensaje:(id)sender;
@end


#import "ViewController.h"
@interface ViewController ()
@end
@implementation ViewController
 
- (IBAction)mostrarMensaje:(id)sender {
    frase.textColor = [UIColor blackColor];
    UIAlertView *message = [[UIAlertView alloc] initWithTitle:@"Untitled.es"  message:@"Color para la etiqueta"
                                                     delegate:self  cancelButtonTitle:@"Cancelar"  otherButtonTitles:@"Rojo", @"Verde", nil];
    [message show];
}
- (void)alertView:(UIAlertView *)alertView clickedButtonAtIndex:
(NSInteger)buttonIndex
{
    NSString *title = [alertView buttonTitleAtIndex:buttonIndex];
    if([title isEqualToString:@"Cancelar"])
    {
        //Lo que queremos que haga una vez que pulsamos cancelar.
    }
    else if([title isEqualToString:@"Rojo"])
    {
        frase.textColor = [UIColor whiteColor];
        frase.backgroundColor = [UIColor redColor];
    }
    else if([title isEqualToString:@"Verde"])
    {
        frase.textColor = [UIColor whiteColor];
        frase.backgroundColor = [UIColor greenColor];
    }
}
@end
 


