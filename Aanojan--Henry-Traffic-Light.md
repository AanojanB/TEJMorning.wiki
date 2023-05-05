Welcome to the TEJMorning wiki!

Getting the Parts Together


![IMG_20230421_091617](https://user-images.githubusercontent.com/131679513/234013939-66d5847d-e603-40c8-ad8b-4722436088e4.jpg)









Figuring out why the button wasn't working

Button didn't work because of incorrect wiring

Both wires were connected to the ground

Put one wire in 5V and the other on ground

````int red = 10;
int yellow = 9;
int green = 8;
int button = 13;

void setup() {

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(button, INPUT);

  digitalWrite(green, HIGH);


}

void loop(){

  if(digitalRead(button) == HIGH){
   delay(15);
     if(digitalRead(button) == HIGH){
     changeLights();
   delay(15000);
   }


    }

  }

void changeLights() {

  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  digitalWrite(yellow, HIGH);
  digitalWrite(red, LOW);
  delay(2000);

  digitalWrite(red, LOW);
  digitalWrite(yellow, LOW);
  digitalWrite(green, HIGH);
  delay(3000);

}
````````
Code above was used to test if the button worked, gives you a 0 if you press the button and it gives you a 1 if you don't press the button


![IMG_20230425_091722](https://user-images.githubusercontent.com/131679513/234289085-36ee5485-4770-415c-9348-1aef895d2a4f.jpg)


Modify the code to change the traffic light sequence if the button is pressed

````````int red = 10;
int yellow =   9;
int green = 8 ;
int button = 12;



void setup() {

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(button, INPUT);

  digitalWrite(green, HIGH);
  

}

void loop(){

  if(digitalRead(button) == HIGH){
   delay(15);
     if(digitalRead(button) == HIGH){
     changeLights();
     //delay(15000);
   }
  
    
    }
  
  }

void changeLights() {

  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  digitalWrite(yellow, HIGH);
  digitalWrite(red, LOW);
  delay(2000);

  digitalWrite(red, LOW);
  digitalWrite(yellow, LOW);
  digitalWrite(green, HIGH);
  delay(3000);

}

Code works by,

Traffic Light stays greens if you don' press the button but if you do press the button it will turn yellow then red then go back to green and it will stay green until you press the button.
````````



Green Light Stopped Working

Green light was fixed by reversing the sides, the wrong side was getting grounded


https://user-images.githubusercontent.com/131679513/234304354-5c1f37db-517b-4ee7-be15-1d1751d243a0.mp4

Tried adding a buzzer to the breadboard, added some wires and a resistor but didn't figured out how to make it work.

Then we tried adding buzzer in between the LED lights like resistor and that worked.

Replaced the red resistor with buzzer as like warning sound to not cross or drive when it is red.


https://user-images.githubusercontent.com/131679513/234600427-3c39f425-d502-4ae0-a52d-4c103612c9e6.mp4

Checked the instruction on the assignment page and realized the buzzer it suppose to make it a sound when its green.

Switched green resistor with the buzzer so it would make the sound when green

Looked at the instructions again and saw that we needed to modify the code to make the buzzer make sound when its green.

Moved buzzer and aligned the jumper wires with the pins, one went to side with power and the other one with the board number so it works with the code.



![IMG_20230426_105149](https://user-images.githubusercontent.com/131679513/234615369-850e192d-aeb1-4ba2-99bd-762ba90c65b5.jpg)

````````int red = 10;
int yellow =   9;
int green = 8 ;

int buzzer = 13;

int button = 12;




void setup() {

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(buzzer, OUTPUT);

  pinMode(button, INPUT);

  digitalWrite(green, HIGH);
  digitalWrite(buzzer, HIGH);
  

}

void loop(){

  
  if(digitalRead(button) == HIGH){
   delay(15);
     if(digitalRead(button) == HIGH){
     changeLights();
     //delay(15000);
   }
  }


  
  }

void changeLights() {

  digitalWrite(green, LOW);
  digitalWrite(buzzer, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  digitalWrite(yellow, HIGH);
  digitalWrite(red, LOW);
  delay(2000);

  digitalWrite(red, LOW);
  digitalWrite(yellow, LOW);
  digitalWrite(green, HIGH);
    digitalWrite(buzzer, HIGH);
  //delay(3000);

}
````````

Added a RGB LED plugged all in the wires and resistors but the LED was acting weird and we suspected that it was because it was overlapping the button
so we moved down to right so that it wouldn't overlap and mess up the RGB LED.

The RGB LED is white while the green light on to represent pedestrian crossing sign and then turns orangeish red while it is yellow and red for a no crossing sign


````````
int red = 10;
int yellow =   9;
int green = 8 ;

int buzzer = 13;

int button = 12;

int b = 7;
int g = 6;
int r = 5;


void setup() {

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(buzzer, OUTPUT);

  pinMode(button, INPUT);

  pinMode(r,OUTPUT);
  pinMode(r,OUTPUT);
    pinMode(r,OUTPUT);

  digitalWrite(green, HIGH);
  digitalWrite(buzzer, HIGH);
    analogWrite(r,200);  
  analogWrite(g,200);
  analogWrite(b,200);

}

void loop(){

  
  if(digitalRead(button) == HIGH){
   delay(15);
     if(digitalRead(button) == HIGH){
     changeLights();
     //delay(15000);
   }
  }


  
  }

void changeLights() {

  digitalWrite(green, LOW);
  digitalWrite(buzzer, LOW);
  digitalWrite(yellow, HIGH);
  analogWrite(r,255);  
  analogWrite(g,128);
  analogWrite(b,0);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  digitalWrite(yellow, HIGH);
  digitalWrite(red, LOW);
  delay(2000);

  digitalWrite(red, LOW);
  digitalWrite(yellow, LOW);
  digitalWrite(green, HIGH);
  analogWrite(r,200);  
  analogWrite(g,200);
  analogWrite(b, 200);
  digitalWrite(buzzer, HIGH);
  //delay(3000);

}
````````
Added a 220 Ohm Resistor to quiet down the buzzer from being so loud

Reversed traffic light code to match up with our partner to act as a intersection so we start as red and they start green and when we press the button at the same time it will be synced and act as intersection with traffic lights

````````
int red = 10;
int yellow =   9;
int green = 8 ;

int buzzer = 13;

int button = 12;

int b = 7;
int g = 6;
int r = 5;


void setup() {

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(buzzer, OUTPUT);

  pinMode(button, INPUT);

  pinMode(r,OUTPUT);
  pinMode(r,OUTPUT);
    pinMode(r,OUTPUT);

  digitalWrite(red, HIGH);
  digitalWrite(buzzer, LOW);
  analogWrite(r,255);  
  analogWrite(g,128);
  analogWrite(b,0);
}

void loop(){

  
  if(digitalRead(button) == HIGH){
   delay(15);
     if(digitalRead(button) == HIGH){
     changeLights();
     delay(15000);
   }
  }


  
  }

void changeLights() {

  digitalWrite(red, LOW);
  digitalWrite(yellow, HIGH);
  analogWrite(r,255);  
  analogWrite(g,128);
  analogWrite(b,0);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(green, HIGH);
  analogWrite(r,130);  
  analogWrite(g,130);
  analogWrite(b, 130);
  digitalWrite(buzzer, HIGH);
  delay(5000);

  digitalWrite(yellow, HIGH);
  digitalWrite(green, LOW);
  analogWrite(r,255);  
  analogWrite(g,128);
  analogWrite(b,0);
  digitalWrite(buzzer, LOW);
  delay(2000);

  digitalWrite(red, HIGH);
  digitalWrite(yellow, LOW);
 

  delay(3000);

}
````````

https://user-images.githubusercontent.com/131679513/235170674-4196166c-5521-4b6d-acdc-6121397a0d54.mp4


Buzzer is wired to port 13. Button is wired to port 12. Red, yellow, and green LEDs are wired to ports 10, 9, and 8 respectively. The RGB LED is wired to ports A0, A1, and A2 (A0 is blue, A1 is green, and A2 is red).

Running the TrafficLight.ino program and pressing the button will cause the light to change from red to green, then to yellow, then to red. The buzzer beeps when the green light is lit. The RGB LED represents the crossing sign for pedestrians, orange for "do not cross," white for "cross."


Added a 16x2 LCD to a another breadboard by connecting it to the same arduino board just moving the jumper wires to the analog ports also the previous 5V jumper wire to 3V to connect the 5V to the breadboard with LCD. Found a website (https://circuitdigest.com/microcontroller-projects/interfacing-16x2-lcd-with-arduino#:~:text=Let's%20see%20how%20to%20connect,the%20GND%20through%20a%20220%CE%A9resistor.) to figure out how to connect the 16x2 LCD. Followed the guide so connected all the wires and aligned the LCD with the wire it was aligned on the guide then connected the USB A - USB B to the computer and arduino board and saw that the LCD worked.

![IMG_20230502_092835](https://user-images.githubusercontent.com/131679513/235682653-7559bfbc-7eeb-4ee0-b39c-0aa1d4873179.jpg)

Added the 50K potentiometer to the breadboard and the rest of the jumper wires to the breadboard to have the 16x2 LCD fully working.

Realized the wiring didn't work so we just followed another guide to wire the LCD (https://lastminuteengineers.com/arduino-1602-character-lcd-tutorial/).
Had some problems getting the LCD to turn at first but all we had to do was move some wires to left then it turned on. Then had another problem being that there was no image showing for that we moved the rest of wires that was near the initial wires we moved to left we moved them as well and it worked.
After we started a count down to the LCD and tried to make a character that would resemble a walking symbol in the byte character art tool in the website which is just binary with a 0 and b in front of the binary. 

````````#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

int red = 10;
int yellow =   9;
int green = 8 ;

int buzzer = 13;

int button = 6;

int b = A0;
int g = A1;
int r = A2;

boolean buzzerOn;


byte Walker[8] =
{
0b01110,
0b01110,
0b00100,
0b01111,
0b10100,
0b00110,
0b01001,
0b10001
};


byte Hand[8] =
{
0b00010,
0b00111,
0b10111,
0b11111,
0b11111,
0b01111,
0b00111,
0b00000
};

void setup() {

  lcd.begin(16, 2);

  lcd.createChar(0, Walker);

  
  lcd.createChar(1, Hand);

  lcd.clear();

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(buzzer, OUTPUT);

  pinMode(button, INPUT);

  pinMode(r,OUTPUT);
  pinMode(r,OUTPUT);
  pinMode(r,OUTPUT);
    
  buzzerOn = false;

  digitalWrite(red, HIGH);
  

  analogWrite(r,255);  
  analogWrite(g,127);
  analogWrite(b,0);
  
  Serial.begin(9600);

}

void loop(){

  

  Serial.println(buzzerOn);


  if(digitalRead(button) == HIGH){
   delay(15);
     if(digitalRead(button) == HIGH){
     changeLights();
     //delay(15000);
   }
  }

}

void changeLights() {

  for(int i = 0; i < 10; i++){


  digitalWrite(buzzer, HIGH);
  delay(300);
  digitalWrite(buzzer, LOW);
  delay(200);
  }


  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  analogWrite(r,200);  
  analogWrite(g,200);
  analogWrite(b, 200);
  
  lcd.setCursor(0,1);
  lcd.write(byte(0));

  delay(5000);

  
  
   for(int i = 10; i > 0; i--){

    for(int j = 10; j > 0; j--){
      lcd.clear();
      lcd.setCursor(0,0);
      lcd.print(i);
      lcd.setCursor(0,1);
      lcd.write(byte(1));
      delay(40);
      lcd.clear();
      lcd.setCursor(0,0);
      lcd.print(i);
      delay(60);
    
    }
   }
  
  

  digitalWrite(yellow, HIGH);
  digitalWrite(green, LOW);
  analogWrite(r,255);  
  analogWrite(g,127);
  analogWrite(b,0);
    digitalWrite(buzzer, LOW);
    lcd.clear();
  delay(2000);


  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  lcd.clear();
    lcd.setCursor(0,1);
  lcd.write(byte(1));


}
````````

https://user-images.githubusercontent.com/131679513/236212065-42177d47-485b-4235-b428-01e6e7086126.mp4


After creating the pedestrian crossing lights, we now wanted to make a advance green light that will indicate that you can turn left. We used RGB Common Cathode so it can switch between green and yellow using one LED. Plugged in the wires and it made it that it that while the advance green is on an arrow to the left will show on the LCD. The advance green will turn yellow to indicate that it the advance green is going away. 

Realized the pedestrian walking shouldn't show on the LCD while the advance green is on.

````````
#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

int red = 10;
int yellow =   9;
int green = 8 ;


int buzzer = 13;

int button = 6;

int r = A3;
int g = A4;
int b = A5;

boolean buzzerOn;


byte Walker[8] =
{
0b01110,
0b01110,
0b00100,
0b01111,
0b10100,
0b00110,
0b01001,
0b10001
};


byte Hand[8] =
{
0b00010,
0b00111,
0b10111,
0b11111,
0b11111,
0b01111,
0b00111,
0b00000
};


byte Arrow[8] =
{
0b00000,
0b00000,
0b00010,
0b11111,
0b00010,
0b00000,
0b00000,
0b00000
};

void setup() {

  lcd.begin(16, 2);

  lcd.createChar(0, Walker);

  
  lcd.createChar(1, Hand);

    lcd.createChar(2, Arrow);

  lcd.clear();
  lcd.setCursor(0,1);
  lcd.write(byte(1));
  

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(buzzer, OUTPUT);

  pinMode(button, INPUT);

  pinMode(r,OUTPUT);
  pinMode(r,OUTPUT);
  pinMode(r,OUTPUT);
    
  buzzerOn = false;

  digitalWrite(red, HIGH);
  

  analogWrite(r,0);  
  analogWrite(g,0);
  analogWrite(b,0);
  
  Serial.begin(9600);

}

void loop(){

  

  Serial.println(buzzerOn);


  if(digitalRead(button) == HIGH){
   delay(15);
     if(digitalRead(button) == HIGH){
     changeLights();
     //delay(15000);
   }
  }

}

void changeLights() {
   


  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  analogWrite(r,0);  
  analogWrite(g,255);
  analogWrite(b,0);
  
  lcd.setCursor(0,1);
  lcd.write(byte(2));

  delay(5000);

  analogWrite(r,200);  
  analogWrite(g,255);
  analogWrite(b,0);
    lcd.clear();
  lcd.setCursor(0,1);
  lcd.write(byte(0));

  delay(5000);

  lcd.clear();
  lcd.setCursor(0,1);
  lcd.write(byte(0));

   for(int i = 10; i > 0; i--){
  digitalWrite(buzzer, HIGH);
  lcd.clear();
  lcd.setCursor(0,1);
  lcd.write(byte(1));
  lcd.setCursor(0,0);
  analogWrite(r,0);  
  analogWrite(g,0);
  analogWrite(b,0);
  lcd.print(i);
  delay(300);
  lcd.clear();
  lcd.setCursor(0,0);
  lcd.print(i);
  digitalWrite(buzzer, LOW);
  delay(200);
  }
  
  

  digitalWrite(yellow, HIGH);
  digitalWrite(green, LOW);
  analogWrite(r,0);  
  analogWrite(g,0);
  analogWrite(b,0);
    digitalWrite(buzzer, LOW);
  lcd.clear();
  lcd.setCursor(0,1);
  lcd.write(byte(1));
  
  delay(2000);


  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  lcd.clear();
    lcd.setCursor(0,1);
  lcd.write(byte(1));


}
````````

https://user-images.githubusercontent.com/131679513/236232790-7913a0e6-3664-413d-92f1-ed3cf93d0eaf.mp4

Wanted to improve on the hand by using the 2 by 2 boxes so started to draw hand in pixel art 10 x 16, but we didn't have enough time to change it.






