## Name of the subsystem  :- Head
## Fabrication plan :- 
The Head part of the bot is built through 5 mm high density foam sheet with the use of 843 gum.
## Program :- 
#include <SD.h>

#include <TMRpcm.h>

#include <SPI.h>

TMRpcm music;

int SD_ChipSelectPin = 4;

int trig = 9;

int echo = 10;

void setup( ) 

{

  music.speakerPin = 8;

  music.quality(0);

  Serial.begin(9600);

  if (!SD.begin(SD_ChipSelectPin))
 
  {

   Serial.println("SD fail");

  }

  else

  Serial.println("SD Success");

  pinMode(13,OUTPUT);

  pinMode(trig,OUTPUT);

  pinMode(echo,INPUT);

}

void loop( ) 

{

  digitalWrite(trig,LOW);

  delayMicroseconds(2);

  digitalWrite(trig,HIGH);

  delayMicroseconds(10);

  long t = pulseIn(echo,HIGH);

  long d = t/58.2;

  delay(10);

  if(d>15)

  music.setVolume(6);

  music.play("1.wav");

}

## Images :-
