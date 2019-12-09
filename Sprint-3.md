## Name of the subsystem  :- Body
## Fabrication plan :- 
The Body of the bot is built through 5 mm and 10 mm high density foam sheet with the use of 843 gum.
## Program :- 
#include <SD.h>

#include <TMRpcm.h>

#include <SPI.h>

TMRpcm music;

int SD_ChipSelectPin = 4;

#include<Servo.h>

Servo myservo;

int trig = 7;//YELLOW:

int echo = 8;//ORANGE:

int s = 9;

char x;

int d=0;

int t=0;

int pos = 0;

int d3=500;

int d2=800;

void setup( ) 

{

  pinMode(30,OUTPUT);//left back back:

  pinMode(31,OUTPUT);//left back front:

  pinMode(32,OUTPUT);//left front back:

  pinMode(33,OUTPUT);//left front front:

  pinMode(34,OUTPUT);//right back back:

  pinMode(35,OUTPUT);//right back front:

  pinMode(36,OUTPUT);//right front back:

  pinMode(37,OUTPUT);//right front front:
  
  pinMode(echo,INPUT);//echo pin:

  pinMode(trig,OUTPUT);//trig pin:

  myservo.attach(s);

  Serial.begin(9600);

  music.speakerPin = 8;

  music.quality(0);

  if (!SD.begin(SD_ChipSelectPin))
 
  {

   Serial.println("SD fail");

  }

  else

  Serial.println("SD Success");

}

void loop( )
 
{

   if(x=='3')

         {   music.setVolume(6);

             music.play("1.wav");

            for (pos = 0; pos <= 60; pos += 1)
 
            { 

                myservo.write(pos);             
                delay(15);                      
            }
           for (pos = 30; pos >= 0; pos -= 1) 
           { 
               myservo.write(pos); 
             
               delay(15);   
                    
           }
          
           for (pos = 0; pos <= 70; pos += 1) 

            { 

                myservo.write(pos); 
            
                delay(15);  
                 
            }

            for (pos = 100; pos >= 0; pos -= 1) 

           { 

               myservo.write(pos); 
             
               delay(15);   
                    
           }

  digitalWrite(trig,LOW);

  delayMicroseconds(2);

  digitalWrite(trig,HIGH);

  delayMicroseconds(10);
  
  long t = pulseIn(echo,HIGH);

  long d = t/58.2;

  delay(10);
  
  if(d>18)

 {

   if(Serial.available( ) )

     {       
       x = Serial.read();

        if(x=='1')

         {  
             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,HIGH);

             digitalWrite(34,LOW);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d3);//6

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,LOW);

             digitalWrite(37,HIGH);

             delay(d2);//7

             digitalWrite(30,HIGH);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d3);//8

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,HIGH);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,LOW);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d2);//9

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,LOW);

             delay(d2);//10

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,HIGH);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d2);//11 

             digitalWrite(30,HIGH);

             digitalWrite(31,HIGH);

             digitalWrite(32,HIGH);

             digitalWrite(33,HIGH);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d2);//12

            //forward_4dc

         }

        else if(x=='2')

         {  
             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,HIGH);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,LOW);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d3);//6

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,LOW);

             delay(d2);//7

             digitalWrite(30,LOW);

             digitalWrite(31,HIGH);

             digitalWrite(32,LOW);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d3);//8

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,HIGH);

             digitalWrite(34,LOW);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d2);//9

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,LOW);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,LOW);

             digitalWrite(37,HIGH);

             delay(d2);//10

             digitalWrite(30,LOW);

             digitalWrite(31,LOW);

             digitalWrite(32,LOW);

             digitalWrite(33,HIGH);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d2);//11

             digitalWrite(30,HIGH);

             digitalWrite(31,HIGH);

             digitalWrite(32,HIGH);

             digitalWrite(33,HIGH);

             digitalWrite(34,HIGH);

             digitalWrite(35,HIGH);

             digitalWrite(36,HIGH);

             digitalWrite(37,HIGH);

             delay(d2);//12

            //backward_4dc

        } 
       
      } 

    } 

  }

}

## Images :-
