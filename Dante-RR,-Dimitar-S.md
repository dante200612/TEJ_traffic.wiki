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