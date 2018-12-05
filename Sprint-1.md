                                                                   Sprint 1

                                                             Circuit diagram

![shivaraj 1](https://user-images.githubusercontent.com/42487082/49465001-72005100-f822-11e8-9641-b69aca2e338c.PNG)

                                                              Flow chart

![flow chart for sprint 1 sh](https://user-images.githubusercontent.com/42487082/49465131-c86d8f80-f822-11e8-9401-23964806bf4c.png)

                                                          3D Modelling

![sprint 1 3d](https://user-images.githubusercontent.com/42487082/49465200-fbb01e80-f822-11e8-81b4-9a7ecc157a40.PNG)

                                                           Bill of material

![img-20181204-wa0003](https://user-images.githubusercontent.com/42487082/49465817-7594d780-f824-11e8-9708-2d5279dc4550.jpg)

                                                Sprint building and testing




![screenshot_2018-12-05-00-18-19-747_com miui videoplayer](https://user-images.githubusercontent.com/42487082/49465532-e38ccf00-f823-11e8-8e05-7fa5b174bda7.png)

                                                   Arduino code

 pinMode(7,OUTPUT);//IN1 DC MOTOR

   pinMode(5,OUTPUT);//IN2 DC MOTOR

   pinMode(trigPin,OUTPUT);

   pinMode(echoPin,INPUT); 
// put your setup code here, to run once:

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

 } // put your main code here, to run repeatedly:

}
