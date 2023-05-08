04/24/2023
----------------------------------------
Created a traffic light system with Dimitar, everything was working, however, he isn't here today and the code was on his computer, trying to recreate it.

changeLights() function is being called immediately without the button press.

Figured out that the input wire for the button was on the wrong pin so the code wasn't reading its state

Added comments to the code


Added a buzzer to the street light to let pedestrians know when the light is red so they can cross

![image](https://user-images.githubusercontent.com/119539966/234017321-15300c6a-d71a-492f-8e25-c5306597475a.png)

````

int red = 10, yellow = 9, green = 8, button = 12, count = 0;
boolean button_state;

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  //turning the light to green
  digitalWrite(green, HIGH);
}

void loop() {
  //reading the state of the button
  button_state = digitalRead(button);
  //if button is pressed, run change lights function
  if(button_state == HIGH){
    changeLights();
    //wait 5 seconds after the change lights function to allow cars to drive through
    delay(5000);
  }
  
}

void changeLights(){
  //turn the green light off and yellow light on
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  while(count<7){
    tone(5, 700, 500);
    delay(500);
    tone(5, 800, 500);
    delay(500);
    count+=1;
  }

  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  count = 0;
  

  

}


````
04/25/2023
-------------------------------------------------------
Added an RGB LED for the crosswalk signal

created a setColor() function for the RGB LED

replaced the RGB LED with a new one because the red pin wasn't working

changed the 220ohm resistors to 1k ohm resistors for the RGB LED to make it less bright

increased the delay for the buzzer

made RGB LED more orange on crosswalk light

![image](https://user-images.githubusercontent.com/119539966/234299441-26ed46cf-61f3-462c-bb36-dcda7923b585.png)
![image](https://user-images.githubusercontent.com/119539966/234299503-a83d82c2-b320-4999-a2ee-01748d06a2b4.png)
![image](https://user-images.githubusercontent.com/119539966/234299543-92ffbf3e-5efa-433b-8d1b-48455c274872.png)


````

int red = 10, yellow = 9, green = 8, button = 12, count = 0, RGBred = 2, RGBgreen = 3, RGBblue = 4;
boolean button_state;

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
}

void loop() {
  //reading the state of the button
  button_state = digitalRead(button);
  //if button is pressed, run change lights function
  if(button_state == HIGH){
    changeLights();
    //wait 5 seconds after the change lights function to allow cars to drive through
    delay(5000);
  }
  
}

void changeLights(){
  //turn the green light off and yellow light on
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  setColor(255,255,240);
  //while loop to make it beep
  while(count<7){
    tone(5, 700, 500);
    delay(600);
    tone(5, 800, 500);
    delay(600);
    count+=1;
  }

  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
  count = 0;
  

}//changeLights() ends

void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}
````

04/26/2023
-----------------------------------------------
Replaced broken red LED

changed the sound to a lower pitch and lowered the resistance to make the buzzer louder

````
int red = 10, yellow = 9, green = 8, button = 12, count = 0, RGBred = 2, RGBgreen = 3, RGBblue = 4;
boolean button_state;

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
}

void loop() {
  //reading the state of the button
  button_state = digitalRead(button);
  //if button is pressed, run change lights function
  if(button_state == HIGH){
    changeLights();
    //wait 5 seconds after the change lights function to allow cars to drive through
    delay(5000);
  }
  
}

void changeLights(){
  //turn the green light off and yellow light on
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  setColor(255,255,240);
  //while loop to make it beep
  while(count<8){
    tone(5, 175, 500);
    delay(600);
    tone(5, 300, 500);
    delay(600);
    count+=1;
  }

  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
  count = 0;
  

}//changeLights() ends

void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}
````


04/27/2023
-----------------------------------
Human trafficking assembly

04/28/2023
-----------------------------------
removed resistor from piezo buzzer

changed buzzer noise to a click for 10ms

created two functions for the buzzer noise(only uses one)

added comments to the code

https://user-images.githubusercontent.com/119539966/235456327-08bd23e3-9204-41c4-9528-8c53721eeb1d.MOV

````
//declaring variables
int red = 10, yellow = 9, green = 8, button = 12, count = 0, crosscount=0, RGBred = 2, RGBgreen = 3, RGBblue = 4, seconds;
boolean button_state;

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
}

void loop() {
  //reading the state of the button
  button_state = digitalRead(button);
  //if button is pressed, run change lights function
  if(button_state == HIGH){
    changeLights();
    //wait 5 seconds after the change lights function to allow cars to drive through
    delay(5000);
  }
  
} //loop() ends

//creating changlights function to change the traffic lights
void changeLights(){
  //turn the green light off and yellow light on for 5 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

 // turning the yellow light off and the red light on for 12 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  //changing the crosswalk color to white
  setColor(255,255,255);
  //running the crosswalk noise function
  crosswalkNoise();
// turning the red light off and the green light on until button is pressed
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //turning the crosswalk light orange
  setColor(254, 15, 0);
  //ressetting count
  count = 0;
  

}//changeLights() ends

//creating setColor function for the RGB LED
void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}//setColor() ends


// creating a crosswalk noise function for when light turns red
  void crosswalkNoise(){
    seconds = 10;
    crosscount = 0;
    //beeps 12 times
    while (crosscount <13){
      tone(5, 600, seconds);
      delay(1000);
      crosscount+=1;
    }

  }//crosswalkNoise() ends
    
  /*
   * fun exponential crosswalk noise, unused
void crosswalkNoise(){
  seconds = 1000;
  //creating a loop to play the crosswalk noise exponentially faster
  while(crosscount <4){
  tone(5, 300, seconds);
  delay(seconds*2);
  crosscount+=1;
    if(crosscount == 3){
      seconds/=2;
      crosscount = 0;
      crossend+=1;
     
    }
    if(crossend == 8){
      crossend = 0;
      break;
    }
    }
  }*/
````
05/01/2023
--------------------------------
created an advanced green function that flashes the green light for 10 seconds

made the lights run automatically after 15 seconds of checking for the button press

https://user-images.githubusercontent.com/119539966/235461799-f7f9085f-a050-46a2-ab5f-2f4f76340ecb.mp4


````
//declaring variables
int red = 10, yellow = 9, green = 8, button = 12, count = 0, crosscount=0, RGBred = 2, RGBgreen = 3, RGBblue = 4, seconds, AG=0, light_count=0;
boolean button_state;

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
}

void loop() {
  //resetting light count to zero
  light_count=0;
  //running advanced green function
  advancedGreen();
  //reading the state of the button
  button_state = digitalRead(button);
  //check if the button is pressed for 15 seconds
  while(button_state != HIGH && light_count < 1500){
    button_state = digitalRead(button);
    delay(10);
    light_count+=1;
  }
  //running change lights function
  changeLights();
  
} //loop() ends

//creating changlights function to change the traffic lights
void changeLights(){
  //turn the green light off and yellow light on for 5 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

 // turning the yellow light off and the red light on for 12 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  //changing the crosswalk color to white
  setColor(255,255,255);
  //running the crosswalk noise function
  crosswalkNoise();
// turning the red light off and the green light on until button is pressed
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //turning the crosswalk light orange
  setColor(254, 15, 0);
  //ressetting count
  count = 0;
  

}//changeLights() ends

//creating setColor function for the RGB LED
void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}//setColor() ends


// creating a crosswalk noise function for when light turns red
  void crosswalkNoise(){
    seconds = 10;
    crosscount = 0;
    //beeps 12 times
    while (crosscount <13){
      tone(5, 600, seconds);
      delay(1000);
      crosscount+=1;
    }

  }//crosswalkNoise() ends


    // creating an advanced green function
    void advancedGreen(){
      //setting the advanced green count variable to 0
      AG = 0;
      while(AG < 10){
      digitalWrite(green, LOW);
      delay(400);
      digitalWrite(green, HIGH);
      delay(400);
      AG+=1;
      }
    }
````

05/02/2023
------------------

rearranged pins to make it more organized and to fit lcd screen

added lcd screen that flashes a left arrow when advanced green flashes

lcd screen is speaking an alien language
![fdas](https://user-images.githubusercontent.com/119539966/235926814-60784668-b13b-4ad9-82cd-0cc3f1668cb3.jpg)

![adsaff](https://user-images.githubusercontent.com/119539966/235926836-8d9eb3e1-600a-4155-af90-34fd6b7987be.jpg)

![adsfa](https://user-images.githubusercontent.com/119539966/235926862-6d55a4ad-c255-4f4a-a834-c25090b9f08d.jpg)


````
//including the lcd library
#include <LiquidCrystal.h>

//declaring variables
int red = 12, yellow = 11, green = 10, button = 13, count = 0, crosscount=0, RGBred = 6, RGBgreen = 7, RGBblue = 8, seconds, AG=0, light_count=0;
boolean button_state;
//initializing the liubrary with the right pins
LiquidCrystal lcd(5, 4, 3, 2, 1, 0);


void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);
  //setup # of columns and rows
  lcd.begin(16, 2);
  
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
}

void loop() {
  //resetting light count to zero
  light_count=0;
  //running advanced green function
  advancedGreen();
  //reading the state of the button
  button_state = digitalRead(button);
  //check if the button is pressed for 15 seconds
  while(button_state != HIGH && light_count < 1500){
    button_state = digitalRead(button);
    delay(10);
    light_count+=1;
  }
  //running change lights function
  changeLights();
  
  lcd.setCursor(0,1);
} //loop() ends

//creating changlights function to change the traffic lights
void changeLights(){
  //turn the green light off and yellow light on for 5 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

 // turning the yellow light off and the red light on for 12 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  //changing the crosswalk color to white
  setColor(255,255,255);
  //running the crosswalk noise function
  crosswalkNoise();
// turning the red light off and the green light on until button is pressed
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //turning the crosswalk light orange
  setColor(254, 15, 0);
  //ressetting count
  count = 0;
  

}//changeLights() ends

//creating setColor function for the RGB LED
void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}//setColor() ends


// creating a crosswalk noise function for when light turns red
  void crosswalkNoise(){
    seconds = 10;
    crosscount = 0;
    //beeps 12 times
    while (crosscount <13){
      tone(9, 600, seconds);
      delay(1000);
      crosscount+=1;
    }

  }//crosswalkNoise() ends


    // creating an advanced green function
    void advancedGreen(){
      //setting the advanced green count variable to 0
      
      AG = 0;
      while(AG < 10){
      digitalWrite(green, LOW);
      lcd.clear();
      delay(550);
      digitalWrite(green, HIGH);
      lcd.print("<----");
      delay(550);
      AG+=1;
      }
      lcd.clear();
    }

````

05/03/2023
--------------------------
added a little man symbol when the crosswalk is safe to cross

created custom characters for the crosswalk sequence

added a countdown for the crosswalk with a visual input 

added a little guy crossing with the countdown

designed a new arrow(not implemented into code yet)

![;lfsad;kj](https://user-images.githubusercontent.com/119539966/236231313-4a576bf5-e417-4014-b70c-131297394930.jpg)

![adfassaedf](https://user-images.githubusercontent.com/119539966/236231326-adc3af28-c532-4310-bbc8-5e42d762ca36.jpg)

````

//including the lcd library
#include <LiquidCrystal.h>

//declaring variables
int red = 12, yellow = 11, green = 10, button = 13, count = 0, crosscount=0, RGBred = 6, RGBgreen = 7, RGBblue = 8, seconds, AG=0, light_count=0, countdown=15;
boolean button_state, walk = false;
//initializing the liubrary with the right pins
LiquidCrystal lcd(5, 4, 3, 2, 1, 0);

//creating a custom character countdown thing
byte fullSquare[] = {
  B11111,
  B11111,
  B11111,
  B11111,
  B11111,
  B11111,
  B11111,
  B11111
};

byte walkerOne[] = {
  B01110,
  B01110,
  B01110,
  B10100,
  B01110,
  B00101,
  B01010,
  B01010
};
byte walkerTwo[] = {
  B01110,
  B01110,
  B01110,
  B00101,
  B01110,
  B10100,
  B01010,
  B01010
};

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);
  //setup # of columns and rows
  lcd.begin(16, 2);
  //creating custom characters for walk sequence
  lcd.createChar(0, fullSquare); 
  lcd.createChar(1, walkerOne);
  lcd.createChar(2, walkerTwo);
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
}

void loop() {
  //resetting light count to zero
  light_count=0;
  //running advanced green function
  advancedGreen();
  //reading the state of the button
  button_state = digitalRead(button);
  //check if the button is pressed for 15 seconds
  while(button_state != HIGH && light_count < 1500){
    button_state = digitalRead(button);
    delay(10);
    light_count+=1;
  }
  //running change lights function
  changeLights();
  
  lcd.setCursor(0,1);
} //loop() ends

//creating changlights function to change the traffic lights
void changeLights(){
  //turn the green light off and yellow light on for 5 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

 // turning the yellow light off and the red light on for 12 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  //changing the crosswalk color to white
  setColor(255,255,255);
  //running the crosswalk noise function
  crosswalkNoise();
// turning the red light off and the green light on until button is pressed
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //turning the crosswalk light orange
  setColor(254, 15, 0);
  //ressetting count
  count = 0;
  

}//changeLights() ends

//creating setColor function for the RGB LED
void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}//setColor() ends


// creating a crosswalk noise function for when light turns red
  void crosswalkNoise(){
    //declaring local variables
    seconds = 10;
    crosscount = 0;
    countdown = 15;
    //printing the walking symbol
    lcd.setCursor(0,1);
    //displaying the countdown for the crosswalk
    for(int i=0; i<16; i++){
    lcd.write((byte)0);
    }
    lcd.setCursor(15,0);
    lcd.write((byte)1);
    
    //beeps 12 times
    while (crosscount <16){
      walk = !walk;
      lcd.setCursor(countdown,1);
      lcd.print(" ");
      lcd.setCursor(countdown,0);
      lcd.print(" ");
      lcd.setCursor(countdown-1, 0);
      if(walk == true){
      lcd.write((byte)2);
      }
      if(walk == false){
        lcd.write((byte)1);
      }
      
      tone(9, 600, seconds);
      delay(1000);
      crosscount+=1;
      countdown-=1;
    }

  }//crosswalkNoise() ends


    // creating an advanced green function
    void advancedGreen(){
      //setting the advanced green count variable to 0
      AG = 0;
      //setting the lcd cursor to 0,0
      lcd.setCursor(0,0);
      while(AG < 10){
      digitalWrite(green, LOW);
      lcd.clear();
      delay(550);
      digitalWrite(green, HIGH);
      lcd.print("<----");
      delay(550);
      AG+=1;
      }
      lcd.clear();
    }
````

05/04/2023
------------------------
created 6 new arrow bytes for the lcd screen

changed the crosswalk while loop to a for loop

https://user-images.githubusercontent.com/119539966/236232528-ff1e1f1b-1e55-4451-a1c5-281463841825.mov

![asdfiohapoi](https://user-images.githubusercontent.com/119539966/236232856-b2a66df9-2746-47ee-b7de-16aac6dadecc.jpg)

````
//including the lcd library
#include <LiquidCrystal.h>

//declaring variables
int red = 12, yellow = 11, green = 10, button = 13, count = 0, RGBred = 6, RGBgreen = 7, RGBblue = 8, seconds, AG=0, light_count=0, countdown=15, lineX=0, lineY=0;
boolean button_state, walk = false;
//initializing the liubrary with the right pins
LiquidCrystal lcd(5, 4, 3, 2, 1, 0);

//creating custom characters for the crosswlk and advanced green
byte fullSquare[] = {
  B11111,
  B11111,
  B11111,
  B11111,
  B11111,
  B11111,
  B11111,
  B11111
};

byte walkerOne[] = {
  B01110,
  B01110,
  B01110,
  B10100,
  B01110,
  B00101,
  B01010,
  B01010

};
byte walkerTwo[] = {
  B01110,
  B01110,
  B01110,
  B00101,
  B01110,
  B10100,
  B01010,
  B01010
};

byte tipTop[] = {
  B00000,
  B00000,
  B00000,
  B00000,
  B00000,
  B00001,
  B00011,
  B00111
};

byte tipBottom[] = {
  B00111,
  B00011,
  B00001,
  B00000,
  B00000,
  B00000,
  B00000,
  B00000
};

byte secondtipTop[] = {
  B00001,
  B00011,
  B00111,
  B01111,
  B11111,
  B11111,
  B11111,
  B11111
};

byte secondtipBottom[] = {
  B11111,
  B11111,
  B11111,
  B11111,
  B01111,
  B00111,
  B00011,
  B00001
};

byte lineTop[] = {
  B00000,
  B00000,
  B00000,
  B00000,
  B11111,
  B11111,
  B11111,
  B11111
};

byte lineBottom[] = {
  B11111,
  B11111,
  B11111,
  B11111,
  B00000,
  B00000,
  B00000,
  B00000
};

byte linetopEnd[] = {
  B00000,
  B00000,
  B00000,
  B00000,
  B11100,
  B11100,
  B11100,
  B11100
};

byte linebottomEnd[] = {
  B11100,
  B11100,
  B11100,
  B11100,
  B00000,
  B00000,
  B00000,
  B00000
};

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);

  
  //creating custom characters for walk sequence
  lcd.createChar(0, fullSquare); 
  lcd.createChar(1, walkerOne);
  lcd.createChar(2, walkerTwo);
  lcd.createChar(3, tipTop);
  lcd.createChar(4, tipBottom);
  lcd.createChar(5, secondtipTop);
  lcd.createChar(6, secondtipBottom);
  lcd.createChar(7, lineTop);
  lcd.createChar(8, lineBottom);
  //setup # of columns and rows with lcd screen
  lcd.begin(16, 2);
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(254, 15, 0);
}

void loop() {
  //resetting light count to zero
  light_count=0;
  
  //running advanced green function
  advancedGreen();
  
  //reading the state of the button
  button_state = digitalRead(button);
  
  //check if the button is pressed for 15 seconds
  while(button_state != HIGH && light_count < 1500){
    button_state = digitalRead(button);
    delay(10);
    light_count+=1;
  }
  //running change lights function
  changeLights();
  
  
} //loop() ends

//creating changlights function to change the traffic lights
void changeLights(){
  
  //turn the green light off and yellow light on for 5 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

 // turning the yellow light off and the red light on for 12 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  
  //changing the crosswalk color to white
  setColor(255,255,255);
  
  //running the crosswalk noise function
  crosswalkNoise();
  
// turning the red light off and the green light on until button is pressed
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //turning the crosswalk light orange
  setColor(254, 15, 0);
  //ressetting count
  count = 0;
  

}//changeLights() ends

//creating setColor function for the RGB LED
void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}//setColor() ends


// creating a crosswalk noise function for when light turns red
  void crosswalkNoise(){
    //declaring local variables
    seconds = 10;
    
    countdown = 15;
    //printing the walking symbol
    lcd.setCursor(0,1);
    
    //displaying the countdown for the crosswalk
    //creating a for to display the ground the guy walks on
    for(int i=0; i<16; i++){
    lcd.write((byte)0);
    }
    
    lcd.setCursor(15,0);
    lcd.write((byte)1);
    
    //beeps 12 times
    //displaying the walking guy and removing ground
    for(int crosscount =0; crosscount <16; crosscount++){
      //changing walk to the opposite of walk
      walk = !walk;
      lcd.setCursor(countdown,1);
      lcd.print(" ");
      lcd.setCursor(countdown,0);
      lcd.print(" ");
      lcd.setCursor(countdown-1, 0);
      if(walk == true){
      lcd.write((byte)2);
      }
      if(walk == false){
        lcd.write((byte)1);
      }
      
      tone(9, 600, seconds);
      delay(1000);
      
      countdown-=1;
    }

  }//crosswalkNoise() ends


    // creating an advanced green function
    void advancedGreen(){
      //setting the advanced green count variable to 0
      AG = 0;
      //setting the lcd cursor to 0,0
      lcd.setCursor(0,0);
      while(AG < 10){
      digitalWrite(green, LOW);
      lcd.clear();
      delay(550);
      digitalWrite(green, HIGH);
      lcdArrow();
      delay(550);
      AG+=1;
      }
      lcd.clear();
    }//advancedGreen() ends

//creating a function for the advanced green arrow
  void lcdArrow(){
    lineX=5;
    lineY=0;
    lcd.setCursor(3,0);
    lcd.write((byte)3);
    lcd.setCursor(3,1);
    lcd.write((byte)4);
    lcd.setCursor(4,0);
    lcd.write((byte)5);
    lcd.setCursor(4,1);
    lcd.write((byte)6);
    
    for(int x =0; x<7; x++){
      lcd.setCursor(lineX,lineY);
     
      lcd.write((byte)7);  
      lineX++;
    }
    lineX=5;
    lineY=1;
    for(int x =0; x<7; x++){
      lcd.setCursor(lineX,lineY);
     
      lcd.write((byte)8);  
      lineX++;
    }
    
  }//lcdArrow() ends

````


05/05/2023
--------------------------
replaced the boxes underneath the crosswalker with a countdown from 15
added a 11 second delay on the red light to allow time for leo and daniels advanced green
made crosswalk light more orange

````

//including the lcd library
#include <LiquidCrystal.h>

//declaring variables
int red = 12, yellow = 11, green = 10, button = 13, count = 0, RGBred = 6, RGBgreen = 7, RGBblue = 8, seconds, AG=0, light_count=0, countdown=15, lineX=0, lineY=0;
boolean button_state, walk = false;
//initializing the liubrary with the right pins
LiquidCrystal lcd(5, 4, 3, 2, 1, 0);

//creating custom characters for the crosswlk and advanced green


byte walkerOne[] = {
  B01110,
  B01110,
  B01110,
  B10100,
  B01110,
  B00101,
  B01010,
  B01010

};
byte walkerTwo[] = {
  B01110,
  B01110,
  B01110,
  B00101,
  B01110,
  B10100,
  B01010,
  B01010
};

byte tipTop[] = {
  B00000,
  B00000,
  B00000,
  B00000,
  B00000,
  B00001,
  B00011,
  B00111
};

byte tipBottom[] = {
  B00111,
  B00011,
  B00001,
  B00000,
  B00000,
  B00000,
  B00000,
  B00000
};

byte secondtipTop[] = {
  B00001,
  B00011,
  B00111,
  B01111,
  B11111,
  B11111,
  B11111,
  B11111
};

byte secondtipBottom[] = {
  B11111,
  B11111,
  B11111,
  B11111,
  B01111,
  B00111,
  B00011,
  B00001
};

byte lineTop[] = {
  B00000,
  B00000,
  B00000,
  B00000,
  B11111,
  B11111,
  B11111,
  B11111
};

byte lineBottom[] = {
  B11111,
  B11111,
  B11111,
  B11111,
  B00000,
  B00000,
  B00000,
  B00000
};

byte linetopEnd[] = {
  B00000,
  B00000,
  B00000,
  B00000,
  B11100,
  B11100,
  B11100,
  B11100
};

byte linebottomEnd[] = {
  B11100,
  B11100,
  B11100,
  B11100,
  B00000,
  B00000,
  B00000,
  B00000
};

void setup() {
  //setting the LED pins to output and the button pin to input
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(RGBred, OUTPUT);
  pinMode(RGBgreen, OUTPUT);
  pinMode(RGBblue, OUTPUT);
  pinMode(button, INPUT);

  
  //creating custom characters for walk sequence

  lcd.createChar(1, walkerOne);
  lcd.createChar(2, walkerTwo);
  lcd.createChar(3, tipTop);
  lcd.createChar(4, tipBottom);
  lcd.createChar(5, secondtipTop);
  lcd.createChar(6, secondtipBottom);
  lcd.createChar(7, lineTop);
  lcd.createChar(8, lineBottom);
  //setup # of columns and rows with lcd screen
  lcd.begin(16, 2);
  
  //turning the light to green and crosswalk signal to orange
  digitalWrite(green, HIGH);
  setColor(255, 127, 80);
}

void loop() {
  //resetting light count to zero
  light_count=0;
  
  //running advanced green function
  advancedGreen();
  
  //reading the state of the button
  button_state = digitalRead(button);
  
  //check if the button is pressed for 15 seconds
  while(button_state != HIGH && light_count < 1500){
    button_state = digitalRead(button);
    delay(10);
    light_count+=1;
  }
  //running change lights function
  changeLights();
  
  
} //loop() ends

//creating changlights function to change the traffic lights
void changeLights(){
  
  //turn the green light off and yellow light on for 5 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

 // turning the yellow light off and the red light on for 12 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(11000);
  //changing the crosswalk color to white
  setColor(255,255,255);
  
  //running the crosswalk noise function
  crosswalkNoise();
  
// turning the red light off and the green light on until button is pressed
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //turning the crosswalk light orange
  setColor(255, 127, 80);
  //ressetting count
  count = 0;
  

}//changeLights() ends

//creating setColor function for the RGB LED
void setColor(int redValue, int greenValue, int blueValue){
  analogWrite(RGBred, redValue);
  analogWrite(RGBgreen, greenValue);
  analogWrite(RGBblue, blueValue);
}//setColor() ends


// creating a crosswalk noise function for when light turns red
  void crosswalkNoise(){
    //declaring local variables
    seconds = 10;
    
    countdown = 15;
    //printing the walking symbol
    lcd.setCursor(0,1);
    
    //displaying the countdown for the crosswalk
   
    lcd.setCursor(15,0);
    lcd.write((byte)1);
    lcd.setCursor(15,1);
    lcd.print(countdown+1);
    
    //beeps 12 times
    //displaying the walking guy and removing ground
    for(int crosscount =0; crosscount <16; crosscount++){
      //changing walk to the opposite of walk
      walk = !walk;
      //creating a countdown underneath the man
      if(countdown >=9){
      lcd.setCursor(countdown+1,1);
      lcd.print(" ");
      }
      if (countdown<10){
        lcd.setCursor(countdown,1);
        lcd.print(" ");
      }
      lcd.setCursor(countdown,0);
      lcd.print(" ");
      
      lcd.setCursor(countdown-1,1);
      lcd.print(countdown);
      lcd.setCursor(countdown-1, 0);
      if(walk == true){
      lcd.write((byte)2);
      }
      if(walk == false){
        lcd.write((byte)1);
      }
      
      tone(9, 600, seconds);
      delay(1000);
      
      
      countdown-=1;
    }

  }//crosswalkNoise() ends


    // creating an advanced green function
    void advancedGreen(){
      //setting the advanced green count variable to 0
      AG = 0;
      //setting the lcd cursor to 0,0
      lcd.setCursor(0,0);
      while(AG < 10){
      digitalWrite(green, LOW);
      lcd.clear();
      delay(550);
      digitalWrite(green, HIGH);
      lcdArrow();
      delay(550);
      AG+=1;
      }
      lcd.clear();
    }//advancedGreen() ends

//creating a function for the advanced green arrow
  void lcdArrow(){
    lineX=5;
    lineY=0;
    lcd.setCursor(3,0);
    lcd.write((byte)3);
    lcd.setCursor(3,1);
    lcd.write((byte)4);
    lcd.setCursor(4,0);
    lcd.write((byte)5);
    lcd.setCursor(4,1);
    lcd.write((byte)6);
    
    for(int x =0; x<7; x++){
      lcd.setCursor(lineX,lineY);
     
      lcd.write((byte)7);  
      lineX++;
    }
    lineX=5;
    lineY=1;
    for(int x =0; x<7; x++){
      lcd.setCursor(lineX,lineY);
     
      lcd.write((byte)8);  
      lineX++;
    }
    
  }//lcdArrow() ends
````