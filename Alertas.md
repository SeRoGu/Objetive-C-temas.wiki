## Alerta view

 
#import <UIKit/UIKit.h>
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

