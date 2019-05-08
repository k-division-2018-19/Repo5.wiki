## SUBSYSTEM NAME: CONTROLLING UNIT

## FABRICATION PLAN:
                  
 Since controlling unit doesn't involve any physical implementation so no fabrication is required for the subsystem in 
sprint-1 but we need to write the code to control the bot and we made a model which worked on bluetooth so we built an app 
and we arranged buttons for certain functions to be performed by the bot.

## Interaction aspect details
 
### system controlling program


#include <Servo.h>                                                                                                     
#include <Stepper.h>                                                                                                    
                                                                                                                           
const int stepsPerRevolution=200;  // change this to fit the number of steps per revolution                                  
// for your motor                                                                                                      
                                                                                                                  
// initialize the stepper library on pins 8 through 11:                                                                  
Stepper myStepper(stepsPerRevolution,22,23,24,25);                                                                              
                                                                                                                      
Servo myservo;                                                                                                     
char data;                                                                                                                
int pos = 0;                                                                                                            
void setup() {//setup run once//                                                                                            
   myservo.attach(5);                                                                                                     
    // set the speed at 60 rpm:                                                                                           
  myStepper.setSpeed(60);                                                                                                 
  // initialize the serial port:                                                                                            
  pinMode(6 ,OUTPUT);                                                                                              
  pinMode(7 ,OUTPUT);                                                                                                 
  pinMode(8 ,OUTPUT);                                                                                                
  pinMode(9 ,OUTPUT);                                                                                               
  pinMode(10 ,OUTPUT);                                                                                               
  pinMode(11 ,OUTPUT);                                                                                        
  pinMode(12,OUTPUT);                                                                                                     
  pinMode(13 ,OUTPUT);                                                                                              
                                                                                                               
 Serial.begin(9600);                                                                                          
                                                                                                                   
}                                                                                                         
void loop() {//loop runs forever//                                                                                    
                                                                                                                
                                                                                                               
                                                                                                                
 if(data=='1')                                                                                                      
      {                                                                                                       
    digitalWrite(8,LOW);                                                                                             
    digitalWrite(9,HIGH);                                                                                            
    digitalWrite(10,HIGH);                                                                                        
    digitalWrite(11,LOW);                                                                                          
      }                                                                                                                
                                                                                                                    
      else if(data=='2')                                                                                                                
      {                                                                                                           
    digitalWrite(8,HIGH);                                                                                             
    digitalWrite(9,LOW);                                                                                               
    digitalWrite(10,LOW);                                                                                               
    digitalWrite(11,HIGH);                                                                                         
      }                                                                                                           
      else if(data=='3')                                                                                             
      {                                                                                                            
    digitalWrite(8,LOW);                                                                                               
    digitalWrite(9,HIGH);                                                                                            
    digitalWrite(10,HIGH);                                                                                        
    digitalWrite(11,HIGH);                                                                                               
      }                                                                                                             
      else if(data=='4')                                                                                                  
      {                                                                                                             
    digitalWrite(8,HIGH);                                                                                            
    digitalWrite(9,HIGH);                                                                                                
    digitalWrite(10,HIGH);                                                                                               
    digitalWrite(11,LOW);                                                                                                
      }                                                                                                               
                                                                                                                   
 else if(data=='5')                                                                                                  
   {                                                                                                               
  digitalWrite(6,HIGH);                                                                                            
  digitalWrite(7, LOW);                                                                                           
   }                                                                                                                   
                                                                                                                   
    else if(data=='6')                                                                                                 
    {                                                                                                              
  digitalWrite(6, LOW);                                                                                            
  digitalWrite(7,HIGH);                                                                                             
    }                                                                                                           
     else if(data=='7')                                                                                           
   {                                                                                                             
  digitalWrite(12,HIGH);                                                                                             
  digitalWrite(13, LOW);                                                                                         
   }                                                                                                             
    else if(data=='8')                                                                                             
    {                                                                                                           
  digitalWrite(12, LOW);                                                                                          
  digitalWrite(13,HIGH);                                                                                           
    }                                                                                                           
 else if(data=='9')                                                                                           
 {//clockwise//                                                                                                         
   Serial.println("clockwise");                                                                                   
  myStepper.step(stepsPerRevolution);                                                                           
                                                                                                                  
 }                                                                                                                
                                                                                                           
 else if(data =='10')                                                                                          
{//anti-clockwise//                                                                                     
  Serial.println("counterclockwise");                                                                      
  myStepper.step(-stepsPerRevolution);                                                                         
                                                                                                        
}                                                                                                                
                                                                                                               
else if(data== '11');                                                                                      
{//up//                                                                                                   
pos=pos-20;                                                                                                        
 myservo.write(pos);                                                                                               
  }                                                                                                              
 if(data=='12')                                                                                                
  {//down//                                                                                                    
  pos=pos+20;  // goes from 180 degrees to 0 degrees                                                               
    myservo.write(pos);              // tell servo to go to position in variable 'pos'                                     
                         // waits 15ms for the servo to reach the position                                                
  }                                                                                                                         
  else if(data=='13')                                                                                                      
  {                                                                                                                    
    digitalWrite(8,HIGH);                                                                                              
    digitalWrite(9,HIGH);                                                                                        
    digitalWrite(10,HIGH);                                                                                               
    digitalWrite(11,HIGH);                                                                                                             
                                                                                                                            
     digitalWrite(6,HIGH);                                                                                                
  digitalWrite(7,HIGH);                                                                                                     
                                                                                                                          
  digitalWrite(12,HIGH);                                                                                                  
  digitalWrite(13,HIGH);                                                                                                     
                                                                                                                           
  }                                                                                                                     
                                                                                                                            
}                                                                                                                         
                                                                                                                         
## Bluetooth App Building

![](https://scontent.fixe1-1.fna.fbcdn.net/v/t1.0-9/59690952_138569507283474_7320983523689496576_o.jpg?_nc_cat=105&_nc_ht=scontent.fixe1-1.fna&oh=1e70c7e102f6cef5fdf12276b6e5531c&oe=5D5DF8C4)


## View of the finally built app

![](https://scontent.fixe1-1.fna.fbcdn.net/v/t1.0-9/59620825_138569393950152_135883698569478144_n.jpg?_nc_cat=105&_nc_ht=scontent.fixe1-1.fna&oh=f138e103819d8ee9be5b6cbe2d8d8df7&oe=5D2B2965)



