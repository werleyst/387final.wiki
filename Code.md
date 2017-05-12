The first thing you will need is the existing Arduino LiquidCrystal Library. This can be added with one line of code. Find a link to this library [here.](https://www.arduino.cc/en/Reference/LiquidCrystal)

    #include <LiquidCrystal.h>

You will also need Dexter Industries GPS library. That can be downloaded [here.](https://github.com/DexterInd/DI_Arduino/archive/master.zip) For this project, the entire library can be found [here.](https://github.com/werleyst/387midterm/tree/master/GPS_Shield%20Dexter%20Industries%20Library) The needed files are "dGPS.cpp" and "dGPS.h". Place these files in the same folder as your Arduino project file. To access the library in your project include this code

    #include "dGPS.h"


Include these next few lines of code to setup global variables for the LCD and gps peripherals.

    float desLat=0;
    float desLon=0;
    dGPS dgps = dGPS();
    LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

These lines are added into the setup method to intialize.

    dgps.init();
    lcd.begin(16, 2);


[References](https://github.com/werleyst/387final/wiki/references)