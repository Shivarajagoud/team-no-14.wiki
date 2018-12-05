                                                                   Sprint 2

                                                             Circuit diagram

![shivaraj 2](https://user-images.githubusercontent.com/42487082/49466051-12f00b80-f825-11e8-96a5-e83926c61a86.PNG)

                                                               Flow chart

![sprint 2 sh](https://user-images.githubusercontent.com/42487082/49466085-2a2ef900-f825-11e8-9160-c5cec047ebdb.png)
                                                                  
                                                            Bill of material

![img-20181204-wa0002](https://user-images.githubusercontent.com/42487082/49466268-a1648d00-f825-11e8-8ef7-9d87f316addf.jpg)

                                                        sprint building and testing

![screenshot_2018-12-05-00-19-22-127_com miui videoplayer](https://user-images.githubusercontent.com/42487082/49466334-c9ec8700-f825-11e8-8932-72cda576b48b.png)

                                                      Arduino code

#include <Servo.h>


Servo myservo1;

Servo myservo2;

Servo myservo3;// create servo object to control a servo

// twelve servo objects can be created on most boards


int trigPin=8;

int echoPin=9;

void setup() {

    myservo1.attach(3);//base

  myservo2.attach(2);//arm

  myservo3.attach(4);Serial.begin(9600);//intialize comunication
  

  pinMode(7,OUTPUT);//IN1 DC MOTOR

   pinMode(5,OUTPUT);//IN2 DC MOTOR

   pinMode(trigPin,OUTPUT);

   pinMode(echoPin,INPUT);

}


void loop() {

    long duration,distance;
  
digitalWrite(trigPin,HIGH);
  
delayMicroseconds(1000);
  
digitalWrite(trigPin,LOW);
  
duration=pulseIn(echoPin,HIGH);
 
distance=(duration/2)/29.1;

  if(distance<20)

  {

    digitalWrite(7,HIGH);

    digitalWrite(5,LOW);

  }

  else if(distance>20)

  {

  digitalWrite(7,LOW); 

  digitalWrite(5,LOW);

 }

 //for (pos = 0; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees

    // in steps of 1 degree

    myservo1.write(0); 

    myservo1.write(180);// tell servo to go to position in variable 'pos'

    delay(1000);

    myservo3.write(0);  

    myservo3.write(180);// tell servo to go to position in variable 'pos'

    delay(1000);

     myservo2.write(70);  

    myservo2.write(30);// tell servo to go to position in variable 'pos'

    delay(1000);

   // waits 15ms for the servo to reach the position

  //}

  //for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees

    myservo1.write(30);              // tell servo to go to position in variable 'pos'

    myservo1.write(70);              // tell servo to go to position in variable 'pos'

    delay(1000);

    myservo3.write(180);  

    myservo3.write(0);// tell servo to go to position in variable 'pos'

    delay(1000);

     myservo2.write(0);  

    myservo2.write(180);// tell servo to go to position in variable 'pos'

    delay(1000);

}