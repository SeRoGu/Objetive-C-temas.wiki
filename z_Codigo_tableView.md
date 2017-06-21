## #import <UIKit/UIKit.h>

    #import <UIKit/UIKit.h>
    @interface ViewController : UIViewController <UITableViewDelegate ,UITableViewDataSource >{
        NSArray *array;
    }
    @property(nonatomic,retain) NSArray *array;
    @end

## #import "ViewController.m"
    
    #import "ViewController.h"
    #import "LabelViewController.h"
    #import "PickerViewController.h"
    @interface ViewController ()
    @end

    @implementation ViewController
    @synthesize array;
    - (void)viewDidLoad {
        [super viewDidLoad];
        array = [[NSMutableArray alloc] initWithObjects:@"Palio" , @"Fiat", @"Fort",@"Volwagen", @"Renault" , @"Renault 12", @"Sierra", @"Palio" , @"Renault", @"1" @"2" ,@"3", @"4", @"5", @"6", @"8", @"9", @"10", @"11", @"12", @"13", @"14", @"15", @"16", @"17", nil];
    }
    - (void)didReceiveMemoryWarning {
        [super didReceiveMemoryWarning];
        // Dispose of any resources that can be recreated.
    }
    - (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath{
        NSNumber *number =[[NSNumber alloc] initWithInteger:indexPath.row ];
        if (indexPath.row%2  == 0) {
            [self performSegueWithIdentifier:@"seguePicker"   sender:number];
        }else{
            [self performSegueWithIdentifier:@"segueLabel"   sender:number ];
        }
    }
    - (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section{
        return [array count];
    }
    - (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
        UITableViewCell *cell;
        if (indexPath.row%2  == 0) {
            cell= [tableView dequeueReusableCellWithIdentifier:@"celdaLabel"];
            cell.textLabel.text = [array objectAtIndex:indexPath.row]  ;
        }else{
            cell= [tableView dequeueReusableCellWithIdentifier:@"celdaPicker"];
            cell.textLabel.text = [array objectAtIndex:indexPath.row]  ;
        }
        return cell;
    }
    - (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(nullable id)sender {
        NSNumber *senderAux = (NSNumber *)sender ;
        if([segue.identifier isEqualToString:@"seguePicker" ]){
            PickerViewController *viewController= (PickerViewController *)segue.destinationViewController;
            dispatch_async(dispatch_get_main_queue(),^{
                viewController.label.text = array[ [senderAux intValue] ];
            });
        }else if([segue.identifier isEqualToString:@"segueLabel" ]){
            LabelViewController *viewController= (LabelViewController *)segue.destinationViewController;
            dispatch_async(dispatch_get_main_queue(), ^{
            viewController.label.text = array[ [senderAux intValue] ];
            } );
        }
    }
    @end

