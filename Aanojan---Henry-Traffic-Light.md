Welcome to the TEJMorning wiki!

Getting the Parts Together


![IMG_20230421_091617](https://user-images.githubusercontent.com/131679513/234013939-66d5847d-e603-40c8-ad8b-4722436088e4.jpg)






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

Figuring out why tactile switch button wasn't working.

Incorrect wiring, both wires connected to the board were connected to the ground.

Put one to 5V and the other one stays on ground

![IMG_20230424_102013](https://user-images.githubusercontent.com/131679513/234287658-b3dcf1e4-725a-4728-bfbc-7c158fffc652.jpg)

