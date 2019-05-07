# Building Phase
Acrylic sheet is cut into 10*2 dimensions. We have taken acrylic sheet of 4mm thickness.
The tapping part is nylon rod which is of 8mm diameter.The tapping is done by servo motor after integrating the acrylic link, nylon rod with the servo motor.

# Fabrication Phase
The excess part of the bolt is cut and filed. The nylon rod is bent according to the requirement. Proper base is made for placing of servo motor.

# Program
  


#include <Servo.h>

Servo myservo; 


int pos = 0;   

void setup() {
  myservo.attach(9); 
}

void loop() {
  for (pos = 0; pos <= 180; pos += 1) 
  { 
    myservo.write(pos);              
    delay(15);                    
   }
  for (pos = 180; pos >= 0; pos -= 1) { 
    myservo.write(pos);           
    delay(15);                      
  }
}
