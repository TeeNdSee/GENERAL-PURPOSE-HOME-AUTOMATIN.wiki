## ### # Welcome to the GENERAL-PURPOSE-HOME-AUTOMATION wiki!
HERE IS THE OUR FIRST CODE

import processing.serial.*;

import cc.arduino.*;

Arduino arduino;

color off = color(4, 79, 111);
color on = color(84, 145, 158);

int[] values = { Arduino.LOW, Arduino.LOW, Arduino.LOW, Arduino.LOW, //MAKING AN ARRAY
  Arduino.LOW, Arduino.LOW, Arduino.LOW, Arduino.LOW, Arduino.LOW, 
  Arduino.LOW, Arduino.LOW, Arduino.LOW, Arduino.LOW, Arduino.LOW };

String[] appliances= { "FAN", "BULB", "AC", "COOLER", "TUBELIGHT", "MOTOR", "MIXER", "TV", "IRON", "MICROWAVE", "GRINDER", "FRIDGE" };

int k, l, m, n, pin, i; 
void setup() 
{
  size(displayWidth, displayHeight); //size of display

  //  println(Arduino.list());
  arduino = new Arduino(this, Arduino.list()[1], 57600);  //describing in which port arduino is connected
  k=width;
  l=height;
  for (int i = 1; i <= 12; i++)
    arduino.pinMode(i, Arduino.OUTPUT);  //defining pinmodes of arduino i.e output or input
}

void draw() {
  background(0,0,255); //setting the background image
  stroke(on);
  fill(255);
  textAlign(CENTER);
  textSize(50);
  text("GENERAL PURPOSE HOME AUTOMATION", k/2, l/5);
  
  for (i = 1; i <= 12; i++) 
  {
    if (values[i] == Arduino.HIGH)
      fill(on);
    else
      fill(off);
   //MAKING SWITCHES
    if (i<=6)
      rect((i*k/8), (l/3), 120, 120, 30);
    else
    { 
      for (m=6; m>=6; m--)
      { 
        n=i-m;
        rect((n*k/8), ((2*l)/3), 120, 120, 30);
      }
    }
  }
  //NAMING SWITCHES
  fill(255);
  textSize(20);
  for (i = 1; i <= 12; i++) 
  {
    if (i<=6)
      text(appliances[i], (i*k/8)+60, (l/3)+60);
    else
    { 
      for (m=6; m>=6; m--)
      { 
        n=i-m;
        text(appliances[i-1], (n*k/8)+60, ((2*l)/3+60));
      }
    }
  }
}
void mousePressed()
{  
  for (i=1; i<=12; i++)
  {  
    if (i<=6)
    { 
      if (mouseX>(i*k/8) && mouseX<(i*k/8)+120 && mouseY>(l/3) && mouseY<(l/3)+120)
        pin=i;
    } else
    { 
      for (int m=6; m>=6; m--)
      { 
        int n=i-m;
        if (mouseX>(n*k/8) && mouseX<(n*k/8)+120 && mouseY>((2*l)/3) && mouseY<((2*l)/3)+120)
          pin=i;
      }
    }
  }
  if (values[pin] == Arduino.LOW) {
    arduino.digitalWrite(pin, Arduino.HIGH);
    values[pin] = Arduino.HIGH;
  } else {
    arduino.digitalWrite(pin, Arduino.LOW);
    values[pin] = Arduino.LOW;
  }
}
