The first thing you will need is the existing Arduino LiquidCrystal Library. This can be added with one line of code. Find a link to this library [here.](https://www.arduino.cc/en/Reference/LiquidCrystal)

    #include <LiquidCrystal.h>

You will also need Dexter Industries GPS library. That can be downloaded [here.](https://github.com/DexterInd/DI_Arduino/archive/master.zip) For this project, the entire library can be found [here.](https://github.com/werleyst/387midterm/tree/master/GPS_Shield%20Dexter%20Industries%20Library) The needed files are "dGPS.cpp" and "dGPS.h". Place these files in the same folder as your Arduino project file. To access the library in your project include this code

    #include "dGPS.h"


Include these next few lines of code to setup global variables for the LCD and gps peripherals.

    float desLat=0;
    float desLon=0;
    dGPS dgps = dGPS();
    LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

These lines are added into the setup method to initialize the GPS and LCD

    dgps.init();
    lcd.begin(16, 2);

This code is all of the variables needed to read and calculate wind speed

    int serial_in;
    double x = 0;
    double y = 0;
    const int sensorPin = A1; //Defines the pin that the anemometer output is connected to
    int sensorValue = 0; //Variable stores the value direct from the analog pin
    float sensorVoltage = 0; //Variable that stores the voltage (in Volts) from the anemometer being sent to the analog pin
    float windSpeed = 0; // Wind speed in meters per second (m/s)

    float voltageConversionConstant = .004882814; //This constant maps the value provided from the analog read function, which ranges from 0 to 1023, to actual voltage, which ranges from 0V to 5V
    int sensorDelay = 2000; //Delay between sensor readings, measured in milliseconds (ms)

    //Anemometer Technical Variables
    //The following variables correspond to the anemometer sold by Adafruit, but could be modified to fit other anemometers.

    float voltageMin = .17; // Mininum output voltage from anemometer in mV.
    float windSpeedMin = 1; // Wind speed in meters/sec corresponding to minimum voltage

    float voltageMax = 4.5; // Maximum output voltage from anemometer in mV.
    float windSpeedMax = 30; // Wind speed in meters/sec corresponding to maximum voltage

The rest of the code is run continuously in the loop section. First it checks to see if a push button is pressed. If it is then the display mode is changed or the timer is started.

    if (digitalRead(button) == LOW){
        if(displayType == 4 & !start){ 
          start = true;
          seconds=0;
          minutes=5;
        }else if(displayType == 4){
          lcd.clear();
          start = false;
          displayType = 1;
        }else
          lcd.clear();
          displayType++;
      }

If we are in coordinate mode display coordinates

    // gps coordinate mode
    if(displayType == 1){
      dgps.update(desLat, desLon);   
      lcd.setCursor(0, 0); // sets cursor on the first line
      lcd.print("Lat: ");
      lcd.print(dgps.Lat(), 6); //outputs gps latitude measurement to LCD screen
      
      lcd.setCursor(0, 1); // sets cursor on next line
      lcd.print("Lon: "); 
      lcd.print(dgps.Lon(), 6); //outputs gps longitude measurment to LCD screen
      
    } 


[References](https://github.com/werleyst/387final/wiki/references)