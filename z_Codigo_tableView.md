## #import "ViewController.h"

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

## #import "PickerViewController.h"

    #import "ViewController.h"
    @interface PickerViewController : ViewController <UIPickerViewDataSource , UIPickerViewDelegate>{
        NSMutableArray *elementos;
    }
    @property (strong, nonatomic) IBOutlet UILabel *label;
    @property (strong, nonatomic) NSMutableArray *elementos;
    @property (strong, nonatomic) IBOutlet UILabel *LabelPicker;
    @end

## #import "PickerViewController.m"

    #import "PickerViewController.h"
    @interface PickerViewController ()
    @end
    @implementation PickerViewController
    @synthesize elementos;
    - (void)viewDidLoad {
        [super viewDidLoad];
        elementos = [[NSMutableArray alloc] initWithObjects:@"1", @"2", @"3", @"4", @"5", @"6", @"7", @"8", @"9", @"10", @"11", @"12", @"13", @"14", @"15", nil];
        // Do any additional setup after loading the view.
    }
    - (void)didReceiveMemoryWarning {
        [super didReceiveMemoryWarning];
        // Dispose of any resources that can be recreated.
    }
    // returns the number of 'columns' to display.
    - (NSInteger)numberOfComponentsInPickerView:(UIPickerView *)pickerView{
        return 1;
    }
    // returns the # of rows in each component..
    - (NSInteger)pickerView:(UIPickerView *)pickerView numberOfRowsInComponent:(NSInteger)component{
        return [elementos count];
    }
    - (nullable NSString *)pickerView:(UIPickerView *)pickerView titleForRow:(NSInteger)row forComponent:(NSInteger)component {
        return [elementos objectAtIndex:row];
    }
    - (void)pickerView:(UIPickerView *)pickerView didSelectRow:(NSInteger)row inComponent:(NSInteger)component {                                            
        [ self.LabelPicker setText: elementos[row ] ] ;        
    }
    @end

## #import "ViewController.h"

    #import "ViewController.h"
    @interface LabelViewController : ViewController
    @property (strong, nonatomic) IBOutlet UILabel *label;
    @end
