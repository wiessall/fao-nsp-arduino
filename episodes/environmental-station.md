---
title: 'Environmental station: from sensors to a Google Sheet'
teaching: 30
exercises: 60
---

:::::::::::::::::::::::::::::::::::::: questions

- How can several sensors share the same two wires?
- How does a board send its readings to a server on the internet?
- How can I log data to a Google Sheet, and read instructions back from it?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain how I2C sensors share two wires, each with its own address
- Wire two I2C sensors and upload a ready-made sketch
- Build a web request from text and numbers with `String`
- Explain the roles of client and server
- Log data to a shared Google Sheet, and describe how to set up your own

::::::::::::::::::::::::::::::::::::::::::::::::

## What we build

Until now, our board has talked to sensors on the desk, and with a relay it
gained an arm to switch real devices. Today it goes **online**.

We build a small environmental station with two sensors:

- **SHT31**: air temperature and air humidity;
- **BH1750**: light intensity, in lux.

The sketch also calculates the **dew point**: the temperature at which water
vapour in the air condenses on leaves, glass and electronics.

Why go online? A microcontroller has very little memory: it cannot keep weeks
of readings for a time series. And we want to see the data from anywhere. So
the board sends each reading to a server, which stores it for us.

We work in two steps:

1. **Read the sensors** and print the values in the Serial Monitor.
2. **Log them online**: every 30 seconds, the board sends its readings to a
   Google Sheet shared by the whole class.

## Which sketch for which board

| Your board | Step 1: read the sensors | Step 2: log online |
|------------|--------------------------|--------------------|
| UNO R3 or UNO R4 Minima | `ENV_BASE` | not possible: no Wi-Fi |
| UNO R4 WiFi | `ENV_BASE` | `R4WiFi_ENV_BASE_google_log` |
| ESP32-C3 SuperMini | `ENV_BASE` | `ESP32_ENV_BASE_google_log` |

## Two wires, many sensors: I2C

Every sensor needs pins on the board. With one sensor that is fine, but with
five or ten, the pins run out. In the early 1980s, Philips solved this for the
chips inside its electronic appliances with **I2C** (Inter-Integrated
Circuit): all devices share the **same two wires**.

- **SDA** (data): the readings travel on this wire, in both directions.
- **SCL** (clock): sets the rhythm, so that board and sensor agree on when
  each bit arrives.
- Each sensor has its own **address**. The board calls one address, and only
  that sensor answers, like calling a name in a crowded room. The messages
  never get mixed up.

| Sensor | Measures | Address | Other address (ADDR pin to VCC) |
|--------|----------|---------|---------------------------------|
| SHT31 | air temperature, air humidity | 0x44 | 0x45 |
| BH1750 | light intensity | 0x23 | 0x5C |

Two identical sensors would have the same address. To use both, change the
address of one of them with its ADDR pin.

::::::::::::::::::::::::::::::::: callout

### Digital sensors, libraries and cable length

- Both sensors are **digital**: they send a finished number, in °C, % or lux.
  An analog sensor such as the photoresistor gives a voltage that the board
  must read and interpret, and that picks up noise more easily.
- The **Wire** library handles the I2C conversation. The **SHT31** and
  **BH1750** libraries know the commands of each sensor: that is why reading
  a sensor takes a single line of code (see [Libraries](libraries.md)).
- I2C is made for **short cables**: beyond a couple of metres, messages get
  lost. For longer distances, many commercial sensors use another protocol,
  **RS485**, or the data goes wireless.

:::::::::::::::::::::::::::::::::::::::::

## Wiring

Both sensors connect to the **same four wires**.

![The environmental station on an UNO R4 WiFi: both sensors share the same four wires.](fig/Environmental_Monitoring_Station_bb.jpg){alt='Breadboard drawing. An Arduino UNO R4 WiFi is connected to a breadboard with four wires: red from 5V, black from GND, yellow from SCL and green from SDA. An SHT31 temperature and humidity sensor and a GY-30 light sensor (BH1750) are both connected to these same four lines.'}

The wire colours: **red** = VCC, **black** = GND, **yellow** = SCL,
**green** = SDA. On an ESP32-C3, use the same colours, with the pins in the
right-hand column of the table below.

| Sensor pin | UNO R3 / R4 Minima / R4 WiFi | ESP32-C3 SuperMini |
|------------|------------------------------|--------------------|
| VCC | 5V | 3V3 |
| GND | GND | GND |
| SCL | SCL (also A5) | GPIO 9 |
| SDA | SDA (also A4) | GPIO 8 |

::::::::::::::::::::::::::::::::: caution

### Three things to watch

- **Read the labels, not the colours.** The order of the pins differs from
  one module to another: your SHT31 may not have its pins in the same order
  as in the drawing. Connect SDA to SDA and SCL to SCL. The power pin may be
  labelled VCC, VIN, 5V or 3V. If your module has a fifth pin (ADDR or INT),
  leave it unconnected.
- The ESP32-C3 works at **3.3 V**: power the sensors from **3V3**, and never
  connect 5 V to its pins (see
  [Good electronics practices](good-electronics-practices.md)).
- On the UNO R4 WiFi, use the **SCL and SDA pins**, not the small Qwiic
  connector: the Qwiic connector is a second I2C bus, which these sketches do
  not use.

:::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: checklist

### Before you start

- Arduino IDE installed, and the board package for your board:
  **Arduino UNO R4 Boards**, or **esp32 by Espressif Systems**
- Library **SHT31 by Rob Tillaart** installed (**Tools → Manage Libraries**,
  search "SHT31"). Other SHT31 libraries use different commands: pick the one
  by Rob Tillaart.
- Library **BH1750 by Christopher Laws** installed
- ESP32-C3 only: board **ESP32C3 Dev Module**, and
  **Tools → USB CDC On Boot → Enabled**. Without this setting, the Serial
  Monitor stays empty.
- Serial Monitor set to **9600 baud**

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::: callout

### Two ways to get a sketch into the IDE

- **Download** the file with the link above each sketch and open it in the
  Arduino IDE. When the IDE offers to create a folder for it, accept.
- **Copy and paste**: in the IDE, choose **File → New Sketch** and delete
  everything in it. Then select the whole code box on this page, from the
  first `/*` to the last `}`, copy it, and paste it into the empty sketch.
  Save it with a name without spaces.

:::::::::::::::::::::::::::::::::::::::::

## Step 1: read the sensors

[Download ENV_BASE.ino](files/ENV_BASE.ino)

```C
/*
Environmental station demo. IOT-NSP, Session #3 
V0: 23 November 2026.
Author: Leone Magliocchetti Lombi

Example sketch to demonstrate the use of 2 environmental sensors
using i2c communication protocol.
Sensors:
- SHT31 (Air Temprature, Air Humidity)
- BH1750 (Light instensity)

Wiring: 
Sensors   5V  GND SCL SDA
Arduino   5V  GND SCL SDA
*/

#include "Wire.h"           //import i2C library
#include "SHT31.h"          //import SHT31 library by Rob Tllart
#include <BH1750.h>         //import BH1750 library by Christopher Laws

//#define SHT31_ADDRESS     //define sht31 address - necessary to use the library

SHT31 sht;                  //create an SHT31 instance and name it sht

BH1750 lightMeter;          //create an BH1750 instance and name it lightMeter

//declare variables
float humidity = 0;
float temperature = 0;
float lux = 0;
float dew_point = 0;

void setup() {
  Serial.begin(9600);       //open the Serial port
  Wire.begin();             //open the i2c communication port
  sht.begin();              //open and start the SHT sensor 
  lightMeter.begin();
}

void loop() {
  delay(2000);
  sht.read();
  humidity = sht.getHumidity();
  temperature = sht.getTemperature();
  lux = lightMeter.readLightLevel();
  dew_point = calculate_dewPoint(temperature, humidity);

  Serial.print("Air temperature: ");  Serial.print(temperature);  Serial.println("°C");
  Serial.print("Air humidity: ");     Serial.print(humidity);     Serial.println("%");
  Serial.print("Light intensity: ");  Serial.print(lux);          Serial.println("lx");
  Serial.print("Dew Point: ");        Serial.print(dew_point);    Serial.println("°C");
  Serial.println("----------");

}

float calculate_dewPoint(float temperature, float rh) {
  float t_dew_point = temperature - ((100 - rh)/5);
  return t_dew_point; 
}
```

Open the Serial Monitor. Every 2 seconds you should see something like:

```output
Air temperature: 24.50°C
Air humidity: 60.00%
Light intensity: 350.00lx
Dew Point: 16.50°C
----------
```

::::::::::::::::::::::::::::::::: callout

### The dew point: calculated, not measured

- No sensor measures the dew point here. The function `calculate_dewPoint()`
  calculates it from temperature and humidity: instead of asking a sensor,
  the sketch asks a function.
- It matters in horticulture: when leaves, greenhouse glass or a box of
  electronics cool down to the dew point, water condenses on them. Wet
  leaves favour fungal diseases, and water inside a box damages electronics
  (see [From prototype to product](prototype-to-product.md)).
- The formula, temperature − (100 − humidity) ÷ 5, is a simple
  approximation: accurate to about 1 °C when the humidity is above 50 %.

:::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: breathe on it

Breathe gently on the SHT31, then cover the BH1750 with your hand. What
happens to each value, and why does the dew point change too?

:::::::::::::::::::::::: solution

Your breath is warm and full of water vapour: temperature and especially
humidity rise. The dew point rises too, because it depends on how much water
vapour is in the air. Covering the BH1750 makes the light intensity drop
towards 0 lx, while the other values do not change.

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

### Testing without sensors: dummy values

No sensors with you, or working on the train? You can still test everything
else (the logic, the printing, the connection to the internet) by letting the
board **invent** values that pretend to come from sensors. In your copy of
the sketch, replace the four reading lines in `loop()` (from `sht.read();` to
`lux = lightMeter.readLightLevel();`) with:

<!-- nocheck -->
```C
  // sht.read();                  // sensors switched off for this test
  humidity = random(30, 95);      // dummy humidity: 30 to 94 %
  temperature = random(15, 36);   // dummy temperature: 15 to 35 °C
  lux = random(0, 100);           // dummy light: 0 to 99 lx
```

`random(a, b)` returns a whole number from `a` up to `b - 1`. The dew point
line stays as it is: it now works with the dummy values. When the sensors are
connected, put the original lines back.

## Step 2: log your data to a Google Sheet

### How the board goes online

The board does what your web browser does behind the scenes: it connects to
the Wi-Fi network, reaches a server on the internet, sends a **request**, and
reads the **answer**.

See it first with an example that comes with the Wi-Fi library:

- UNO R4 WiFi: **File → Examples → WiFiS3 → WiFiWebClient**
- ESP32: **File → Examples → HTTPClient → BasicHttpClient**

Enter your network name and password, upload, and open the Serial Monitor:
it fills with the raw web page sent back by the server. In the UNO R4 WiFi
example, the board searches Google for "arduino". Change the search word in
the line `client.println("GET /search?q=arduino HTTP/1.1");`, upload again,
and the answer changes.

::::::::::::::::::::::::::::::::: callout

### Client and server: a restaurant

- Your board is the **client**: a customer in a restaurant. It does not cook;
  it places an order, the **request**.
- The **server** is the waiter. It takes the order to the kitchen, where a
  program prepares the dish with ingredients from the fridge (the stored
  data). Then the waiter brings back the dish: the **answer**.
- One waiter serves many tables: one server answers many boards at the same
  time.

You can picture a server as a big Arduino that is very good at receiving many
calls. On the board, a program reads the sensors and sends the data. On the
server, another program receives the data and does something with it: here,
it writes a row in the sheet.

:::::::::::::::::::::::::::::::::::::::::

### Building the request with String

The request is a web address with the readings attached. In C, a text is an
array of characters (`char`), and two arrays cannot simply be added:

<!-- nocheck -->
```C
char word1[] = "Station";
char word2[] = " one";
// word1 + word2   does not compile: two arrays cannot be added
```

The Arduino **`String`** object (with a capital S) can do it. With `+` and
`+=`, you glue together pieces of text and numbers:

```C
void setup() {
  Serial.begin(9600);

  String message = "Station ";
  message += 1;                      // numbers become text...
  message += ": temperature ";
  message += 24.5;                   // ...decimals too
  Serial.println(message);           // Station 1: temperature 24.50
}

void loop() {
}
```

This is exactly what `sendData()` does in the sketches below: it starts from
the address of the script, and adds the token, your name and the three
readings, piece by piece. The result is one long address; here it is shown
with one piece per line, in the order the sketch adds them:

```output
https://script.google.com/macros/s/.../exec
?token=...
&student=your_name
&light=350.00
&temperature=24.50
&humidity=60.00
```

| Part | Meaning |
|------|---------|
| `https://script.google.com/.../exec` | the address of the program on the server |
| `?` | the parameters start here |
| `student=your_name` | a parameter: a name, `=`, and its value |
| `&` | separates two parameters |

A web address cannot contain spaces: that is why your name must not have any.

::::::::::::::::::::::::::::::::: caution

### `String` is convenient, but uses memory

Behind the scenes, `String` keeps creating and resizing arrays, so the
compiler cannot check in advance how much memory it will need. For short
messages like ours this is fine: we are not sending entire books through an
Arduino. But a sketch that builds very long or very many `String`s can run
out of memory on a small board.

:::::::::::::::::::::::::::::::::::::::::

### A little web vocabulary

- **GET** is the simplest kind of request: the data travels inside the
  address, readable by anyone who sees it. (A **POST** request carries the
  data in a separate body.)
- **https** is encrypted and uses port 443; plain **http** uses port 80. On
  the ESP32, `WiFiClientSecure` speaks https: for an `http://` address, use
  `WiFiClient` instead.
- The **token** is a password for the call: the server accepts only requests
  that carry the right token.
- Every answer starts with a **status code**:

| Code | Meaning |
|------|---------|
| 200 | OK |
| 302 | redirect: "the answer is at another address" (Google does this) |
| 400 | bad request: the address is malformed, often because of a typo |
| 401, 403 | not allowed: wrong token or key |
| 404 | not found: wrong address |
| 429 | too many requests: slow down |
| 500 and above | a problem on the server |
| negative number | the board itself could not reach the server (ESP32) |

### Edit the connection settings

In the block marked `EACH STUDENT TO EDIT THESE`, change:

| Line | What to write |
|------|---------------|
| `WIFI_SSID` | the name of the Wi-Fi network |
| `WIFI_PASS` | its password |
| `STUDENT` | your name, **without spaces** (for example `maria_rossi`) |
| `TOKEN` | only if the instructor gives you a new token |

Keep the quotation marks around each value. Leave `INTERVAL_MS` at 30
seconds or more: with a whole class sending data, more frequent calls
overload the sheet.

::::::::::::::::::::::::::::::::: caution

### Keep your password private

Once you have typed your Wi-Fi password into a sketch, do not share or
publish that sketch without removing the password first.

:::::::::::::::::::::::::::::::::::::::::

### UNO R4 WiFi

[Download R4WiFi_ENV_BASE_google_log.ino](files/R4WiFi_ENV_BASE_google_log.ino)

```C
/*
Environmental station demo. IOT-NSP, Session #3
V0: 26 November 2026.
Author: Leone Magliocchetti Lombi
For Arduino UNO R4 WiFi
 
Example sketch to demonstrate the use of 2 environmental sensors using i2c communication protocol,
and log their values to a google sheet.
Sensors:
- SHT31 (Air Temprature, Air Humidity)
- BH1750 (Light instensity)
 
Wiring pins:
Sensors      VCC  GND SCL SDA
UNO R4 WiFi  5V   GND SCL SDA
 
Updates:
26 November: now the data are logged to an online google sheet.
The loop function does three things:
1: read the value from the sensors
2: delay waiting the time to send data
3: call the function that sends the data
 
Custom functions are:
calculate_dewPoint()  -> receives float values temperature and humidity and return temperature of dew point. Type float.
sendData()            -> receives the variables values and sends them to the google sheet through wifiClient. Void.
printResult()         -> receives the server answer and print the result of the call to the serial port. Void.
 
This version differs from the one for the ESP32 (wifi library and behaviour on redirects)
*/
 
//import wifi related libraries
#include <WiFiS3.h>         //WiFi library of the UNO R4 WiFi (includes WiFiSSLClient)
//import sensors related libraries
#include "Wire.h"           //import i2C library
#include "SHT31.h"          //import SHT31 library by Rob Tllart
#include <BH1750.h>         //import BH1750 library by Christopher Laws
 
//#define SHT31_ADDRESS     //define sht31 address only when needed.
SHT31 sht;                  //create an SHT31 instance and name it sht
BH1750 lightMeter;          //create an BH1750 instance and name it lightMeter
 
//declare variables
float humidity = 0;
float temperature = 0;
float lux = 0;
float dew_point = 0;
 
// ---- EACH STUDENT TO EDIT THESE to handle the connection ----
const char* WIFI_SSID  = "your-wifi-network";
const char* WIFI_PASS  = "your-wifi-password";
//script url is specific to the google sheet project and owner
//(in this case Leone :) for the sake of the demo)
//for your own project you will set this link up through your google account.
//On this board the URL is split in two: the server (HOST) and the rest (SCRIPT_PATH).
const char* HOST        = "script.google.com";
const char* SCRIPT_PATH = "/macros/s/AKfycbzKh9zmajSR-xS1C4m5aRB4BpUt6UVkTUvaiOb3HMtxXVQ47mf3I191yXk4VSm4hDEt/exec";
const char* TOKEN      = "iot2026";       //token id for today
const char* STUDENT    = "Leone";         // your name without space
// --------------------
 
const unsigned long INTERVAL_MS = 30000;  // one reading every 30 s (keep at 30 s or more)
unsigned long last_submission = 0;
 
void setup() {
  Serial.begin(9600);
  Serial.print("Connecting to WiFi");
  while (WiFi.begin(WIFI_SSID, WIFI_PASS) != WL_CONNECTED) {
    delay(500);
    Serial.println("...");
  }
  delay(1000);              //give the board a moment to receive its IP address
  Serial.println();
  Serial.print("Connected, IP: ");
  Serial.println(WiFi.localIP());
 
  Wire.begin();             //open the i2c communication port: default SDA/SCL pins of the UNO R4
  sht.begin();              //open and start com with the SHT sensor
  lightMeter.begin();       //open and start com with the BHT sensor
}
 
void loop() {
  // Step 1: Read the sensors
  sht.read();
  humidity = sht.getHumidity();
  temperature = sht.getTemperature();
  lux = lightMeter.readLightLevel();
  dew_point = calculate_dewPoint(temperature, humidity);
 
  Serial.print("Air temperature: ");  Serial.print(temperature);  Serial.println("°C");
  Serial.print("Air humidity: ");     Serial.print(humidity);     Serial.println("%");
  Serial.print("Light intensity: ");  Serial.print(lux);          Serial.println("lx");
  Serial.print("Dew Point: ");        Serial.print(dew_point);    Serial.println("°C");
  Serial.println("----------");
 
  // Step 2: check if the delay time between subission is past
  if ((millis() - last_submission) >= INTERVAL_MS){
    //Step 3: Send sensors variable tover the internet
    sendData(lux, temperature, humidity);
    last_submission = millis();
  }
 
  delay(1000);
}
 
 
 
  /*
  sendData()
  This function receives the value from the sensors and
  sends them to the selected web service.
  */
void sendData(float light, float temperature, float humidity) {
 
  if (WiFi.status() != WL_CONNECTED) {
    printResult(-1, "WiFi not connected");
    return;
  }
  //Concatenate all the pieces to build for the fulll request (path only, the server is HOST)
  String request = SCRIPT_PATH;
  request += "?token=";
  request += TOKEN;
  request += "&student=";
  request += STUDENT;
  request += "&light=";
  request += light;
  request += "&temperature=";
  request += temperature;
  request += "&humidity=";
  request += humidity;
 
  WiFiSSLClient client;                   // secure (https) client of the UNO R4
 
  if (!client.connect(HOST, 443)) {       // open the connection to Google on the https port
    printResult(-1, "connection to server failed");
    return;
  }
 
  // write the http request line by line, as a browser would
  client.println("GET " + request + " HTTP/1.1");
  client.print("Host: ");
  client.println(HOST);
  client.println("Connection: close");
  client.println();                       // empty line = end of the request
 
  // wait up to 10 s for the first line of the answer, e.g. "HTTP/1.1 302 Moved Temporarily"
  unsigned long start = millis();
  while (!client.available() && millis() - start < 10000) {
    delay(10);
  }
  String status = client.readStringUntil('\n');
  client.stop();
 
  int code = -1;                        //create an int variable to store the code received.
  if (status.startsWith("HTTP/")) {
    code = status.substring(9, 12).toInt();   // the 3 digits after "HTTP/1.1 "
  }
  if (code == -1) status = "no answer from server";
 
  printResult(code, status);
}
 
// Prints success, or "error" followed by what went wrong
// On the UNO R4, 302 (redirect) means the row has been written
void printResult(int code, String message) {
  if (code == 302 || code == 200) {
    Serial.println("Successfully sent data");
  } else {
    Serial.print("Error (");
    Serial.print(code);
    Serial.print("): ");
    Serial.println(message);
  }
}
 
float calculate_dewPoint(float temperature, float rh) {
  float t_dew_point = temperature - ((100 - rh)/5);
  return t_dew_point;
}
```

### ESP32-C3 SuperMini

[Download ESP32_ENV_BASE_google_log.ino](files/ESP32_ENV_BASE_google_log.ino)

```C
/*
Environmental station demo. IOT-NSP, Session #3 
V0: 26 November 2026.
Author: Leone Magliocchetti Lombi
Tested on ESP32-C3 Super mini

Example sketch to demonstrate the use of 2 environmental sensors
using i2c communication protocol.
Sensors:
- SHT31 (Air Temprature, Air Humidity)
- BH1750 (Light instensity)

Wiring: 
Sensors VCC GND SCL SDA
ESP32S3 3V  GND SCL SDA

Updates:
26 November: now the data are logged to an online google shee.
The loop function does three things:
1: read the value from the sensors
2: delay waiting the time to send data
3: call the function that sends the data

Custom functions are:
calculate_dewPoint()  -> receives float values temperature and humidity and return temperature of dew point. Type float.
sendData()            -> receives the variables values and sends them to the google sheet through wifiClient. Void.
printResult()         -> receives the server answer and print the result of the call to the serial port. Void.
*/

//import wifi related libraries
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <HTTPClient.h>
//import sensors related libraries
#include "Wire.h"           //import i2C library
#include "SHT31.h"          //import SHT31 library by Rob Tillart
#include <BH1750.h>         //import BH1750 library by Christopher Laws

//#define SHT31_ADDRESS     //define sht31 address only when needed.
SHT31 sht;                  //create an SHT31 instance and name it sht
BH1750 lightMeter;          //create an BH1750 instance and name it lightMeter

//declare variables
float humidity = 0;
float temperature = 0;
float lux = 0;
float dew_point = 0;

// ---- EACH STUDENT TO EDIT THESE to handle the connection ----
const char* WIFI_SSID  = "your-wifi-network";
const char* WIFI_PASS  = "your-wifi-pwd";
//script url is specific to the google sheet project and owner
//(in this case Leone :) for the sake of the demo)
//for your own project you will set this link up through your google account.
const char* SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzKh9zmajSR-xS1C4m5aRB4BpUt6UVkTUvaiOb3HMtxXVQ47mf3I191yXk4VSm4hDEt/exec";
const char* TOKEN      = "iot2026";       //token id for today
const char* STUDENT    = "Lorenz";          // your name without space
// --------------------

const unsigned long INTERVAL_MS = 30000;  // one reading every 30 s (keep at 30 s or more)
unsigned long last_submission = 0;

void setup() {
  Serial.begin(9600);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println("...");
  }
  Serial.println();
  Serial.print("Connected, IP: ");
  Serial.println(WiFi.localIP());
  
  //Wire.begin(8,9);        //open the i2c communication on specified pins
  Wire.begin();             //open the i2c communication on default pins
  sht.begin();              //open and start the SHT sensor 
  lightMeter.begin();       //open and start the BHT sensor 
}

void loop() {
  // Step 1: Read the sensors
  sht.read();
  humidity = sht.getHumidity();
  temperature = sht.getTemperature();
  lux = lightMeter.readLightLevel();
  dew_point = calculate_dewPoint(temperature, humidity);

  Serial.print("Air temperature: ");  Serial.print(temperature);  Serial.println("°C");
  Serial.print("Air humidity: ");     Serial.print(humidity);     Serial.println("%");
  Serial.print("Light intensity: ");  Serial.print(lux);          Serial.println("lx");
  Serial.print("Dew Point: ");        Serial.print(dew_point);    Serial.println("°C");
  Serial.println("----------");

  // Step 2: check if the delay time between subission is past
  if ((millis() - last_submission) >= INTERVAL_MS){   
    //Step 3: Send sensors variable tover the internet
    sendData(lux, temperature, humidity);
    last_submission = millis();
  }

  delay(1000);
}

  /*
  sendData()
  This function receives the value from the sensors and
  sends them to the selected web service.
  */
void sendData(float light, float temperature, float humidity) {

  if (WiFi.status() != WL_CONNECTED) {
    printResult(-1, "WiFi not connected");
    return;
  }
  //Concatenate all the pieces to build for the fulll request
  String request = SCRIPT_URL;
  request += "?token=";
  request += TOKEN;
  request += "&student=";
  request += STUDENT;
  request += "&light=";
  request += light;
  request += "&temperature=";
  request += temperature;
  request += "&humidity=";
  request += humidity;

  WiFiClientSecure client;                // create a new client instance, and name it... "client"?
  client.setInsecure();                   // skip certificate check (fine for a class demo)

  HTTPClient http;
  http.setFollowRedirects(HTTPC_STRICT_FOLLOW_REDIRECTS);   // to ensure we follow thegoogles redirect
  http.begin(client, request);                              // send the http request using the client instance and the request
  int code = http.GET();                                    //this array will store the server's application reply

  String reply;
  if (code > 0) reply = http.getString();          // text sent back by the server
  else          reply = http.errorToString(code);  // network problem, no reply
  http.end();

  printResult(code, reply);
}

// Prints success, or "error" followed by what went wrong
void printResult(int code, String message) {
  if (code == 200 && message == "OK") {
    Serial.println("Successfully sent data");
  } else {
    Serial.print("Error (");
    Serial.print(code);
    Serial.print("): ");
    Serial.println(message);
  }
}

float calculate_dewPoint(float temperature, float rh) {
  float t_dew_point = temperature - ((100 - rh)/5);
  return t_dew_point; 
}
```

### What you should see

```output
Connecting to WiFi...
...

Connected, IP: 192.168.1.50
Air temperature: 24.50°C
Air humidity: 60.00%
Light intensity: 350.00lx
Dew Point: 16.50°C
----------
Successfully sent data
```

The number of dots depends on how long the connection takes.
"Successfully sent data" appears about once every 30 seconds. Then look for
your name in the shared sheet.

::::::::::::::::::::::::::::::::: callout

### How this sketch was built

The logging sketch was made the way we recommend working: first make sure
the sensors work (Step 1), then make sure the board can reach the internet
(the library example), and only then combine the two into one bigger sketch.
When you build in small steps and something breaks, you know where to look
(see [Good coding practices](good-coding-practices.md)).

:::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::: callout

### Why are there two versions?

The two boards use different Wi-Fi libraries. Google answers each request
with a *redirect* (code 302): "the result is at another address".

- On the **ESP32**, the `HTTPClient` library follows the redirect and reads
  the script's answer. It reports success only when the script replies "OK".
- On the **UNO R4 WiFi**, the sketch writes the request line by line and only
  reads the first line of the answer. Code 302 means the script was reached,
  but not whether it accepted the data. Check the sheet to see your row.

:::::::::::::::::::::::::::::::::::::::::

## See your data: charts in the sheet

The sheet is more than a list of numbers:

- **Live chart**: select a column of readings (for example the temperature
  column, from row 2 to row 1000), then **Insert → Chart → Line chart**. New
  rows appear in the chart as they arrive: a live dashboard.
- **Only your data**: **Data → Create a filter**, then filter the student
  column by your name.
- **Summaries**: formulas such as `=MAX(...)`, `=MIN(...)` and
  `=AVERAGE(...)` over a column.

A small competition: who can blow the warmest and most humid air onto the
SHT31? Watch the chart.

## Make your own logging sheet

The class sheet belongs to the instructor. For your own project, you set up
your own sheet in about ten minutes, with your Google account.

1. Create a new **Google Sheet**. In the first row, write the column titles,
   for example: time, student, light, temperature, humidity.
2. Open **Extensions → Apps Script**. This is a small coding environment,
   similar to the Arduino IDE, where you write in JavaScript.
3. Write a function called `doGet(e)`. Google runs it every time a board (or
   a browser) opens the address of your script. It must:
   - read the values from the address: `e.parameter.token`,
     `e.parameter.student`, and so on. The names must match those that the
     sketch puts in the address;
   - check that the token is correct;
   - add a new row to the sheet with the date, the time and the values;
   - answer with the text `OK`: the ESP32 sketch reports success only when
     the answer is exactly OK.

   An AI assistant can write this short script for you if you give it these
   four points. Read it before using it.
4. Click **Deploy → New deployment**, choose the type **Web app**, set
   **Execute as: Me** and **Who has access: Anyone**, and click **Deploy**.
   Google asks you to authorise the script to edit your sheet. Because the
   script is your own and not verified by Google, a warning appears: open
   **Advanced** and continue.
5. Copy the **Web app URL**, which ends in `/exec`. Paste it into
   `SCRIPT_URL` (ESP32), or split it into `HOST` and `SCRIPT_PATH` (UNO R4
   WiFi).
6. Test it first in a browser: paste the address with parameters, such as
   `.../exec?token=...&student=test&light=1&temperature=2&humidity=3`. You
   should see `OK`, and a new row in the sheet.

::::::::::::::::::::::::::::::::: caution

### After changing the script

- **Deploy → New deployment** creates a **new** address, so your boards would
  keep calling the old one. To update the script and keep the address, use
  **Deploy → Manage deployments**, edit the deployment, and choose
  **Version: New version**.
- Anyone who knows the address can call it: the token is the only lock. Use
  this kind of sheet for sensor data, not for anything confidential.

:::::::::::::::::::::::::::::::::::::::::

## Reading from the sheet: a remote control

Logging sends data **from** the board **to** the sheet. The same path also
works the other way round. Write `ON` or `OFF` in a cell of the sheet, and let
the board ask for it regularly, for example every minute:

1. In the script, add a way to **read** instead of write: for example, when
   the address contains `action=read`, the script answers with the content of
   the cell, `ON` or `OFF`, instead of adding a row.
2. In the sketch, read the answer and act on it: if the answer is `ON`,
   switch the relay on (see [Relays](relays.md)), otherwise switch it off. Ask
   again at a fixed interval with `millis()`
   (see [Keeping time with millis()](millis-direction.md)).
3. On the ESP32, `http.getString()` already gives you the answer. On the
   UNO R4 WiFi, the answer is behind Google's redirect, so the sketch must
   follow it with a second request: more work, but possible.

From anywhere in the world, you now switch a pump or a lamp by typing in a
cell: a quick, cheap and dirty remote control. In the same way, one board can
log a measurement and another board, somewhere else, can read it and act on
it: the sensor and the actuator are connected through the internet instead
of a wire.

::::::::::::::::::::::::::::::::: caution

### What if the internet goes down?

A relay controlled from the internet must have a safe default. Decide what
the board does when it gets no answer: usually, switch everything **off**
(see "Plan for failure" in [From prototype to product](prototype-to-product.md)).

:::::::::::::::::::::::::::::::::::::::::

## A thought experiment: the LED matrix game

To understand what happens when many boards talk to one server, imagine a
game. A server controls a grid of 5 × 5 LEDs, shown on a screen. Each board
plays by sending requests like the logging sketch, with a few different
parameters: a key to enter the match, your name, your team, a row, a column
and a value (1 = on, 0 = off). The rules:

- switch **on** an LED that is off: **+10 points**;
- ask to switch on an LED that is **already on**: **−10 points**;
- switch **off** an LED that an opponent switched on: you win points, and
  they lose some;
- the score never goes below 0;
- **one request every 300 ms** at most, per player;
- a new match has a new key; team members add up their points.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: think it through

1. Your sketch calls `sendData()` in `loop()`, every second, always with the
   same row and column. What happens to your score?
2. Where would you call `sendData()` to play exactly **one** move?
3. Row and column change from one move to the next. Should they be `const`?
   How would you give them to `sendData()`?
4. Why does the server refuse more than one request every 300 ms?
5. How could your board play **smarter**?
6. Your board prints `Error (400)`. What do you do first?

:::::::::::::::::::::::: solution

1. The first request earns 10 points. Every repetition asks to switch on an
   LED that is already on: −10 each time, down to 0. A board that fires the
   same request in a fast loop can touch many LEDs and still end with
   **zero** points.
2. In `setup()`, which runs once. Or in `loop()`, protected by a condition,
   for example a `bool moveDone` that becomes `true` after the first call.
3. No: values that change must be **variables** (`int row`, `int column`).
   Only fixed things, such as the names of the parameters, can be `const`.
   Pass the values as arguments, `sendData(3, 4, 1)`, as in
   [Functions](functions.md).
4. To protect the server. Too many requests from one client slow it down, or
   block it for everyone; this is how "denial of service" attacks work. Many
   servers answer `429 Too many requests`.
5. **Read before you write.** The server can also answer which LEDs are on,
   and who switched them on. A smart board first asks for the state of the
   grid, then chooses a free LED or an opponent's LED, never its own. A team
   can split the grid between its members.
6. Print the request with `Serial.println(request);`, copy it from the
   Serial Monitor, and paste it into a browser: you see the server's answer
   directly. Then check every `=` and `&`: a missing `=` in `&team=1` is
   enough to break the request. Most programming errors are typos.

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::: callout

### From the desk to the field

The breadboard station is a prototype. A field version of the same station
can look like this:

- the SHT31 in a waterproof housing with a **breathable membrane**: air gets
  in, water does not;
- the BH1750 under a small **transparent dome**;
- a custom **circuit board** that holds an ESP32 in a socket, so that a
  burnt board can be swapped in seconds;
- power from a USB phone charger, or a battery with a solar panel.

It looks simple, almost like a toy, but it is the result of a long time of
prototyping. Once a circuit board is printed, a mistake costs weeks; on a
breadboard, you swap two jumper wires.

Build or buy? In the course example, a bare SHT31 module cost about 2.50 €
(in a pack of five), while the same sensor in a ready-made housing cost
20–30 €. Ready-made sensors are convenient, but read their technical sheets:
many use RS485 instead of I2C. See [From prototype to product](prototype-to-product.md).

:::::::::::::::::::::::::::::::::::::::::

## Troubleshooting

A first habit for every connection problem: in your copy of the sketch,
print the request just before it is sent (`Serial.println(request);`), and
paste it into a browser. You see the server's answer directly.

| What you see | What to check |
|--------------|---------------|
| Nothing at all in the Serial Monitor (ESP32-C3) | **Tools → USB CDC On Boot → Enabled**, then upload again |
| Strange characters | Serial Monitor speed: 9600 baud |
| `-45.00°C`, `0.00%` and a dew point of `-65.00°C` | the SHT31 does not answer, and these are the library's empty values (−45 − 100 ÷ 5 = −65). Check VCC, GND, and that SDA and SCL are not swapped. In the course, a participant had exactly these values: the power wire was on the wrong pin of the module. |
| Light intensity `-1.00` or `-2.00` | the BH1750 does not answer: same checks |
| "Connecting to WiFi" and dots that never stop | network name and password (capitals count); the network must be 2.4 GHz |
| The same, on an ESP32-C3 SuperMini, with the right password | add the line `WiFi.setTxPower(WIFI_POWER_8_5dBm);` just below `WiFi.begin(WIFI_SSID, WIFI_PASS);`: it lowers the radio power, which fixes many of these boards |
| `Error (-1): connection to server failed` (UNO R4 WiFi) | update the Wi-Fi firmware: **Tools → Firmware Updater**, select the board, install the update, then upload the sketch again |
| No connection to an `http://` address (ESP32) | `WiFiClientSecure` only speaks https: use `WiFiClient` |
| `Error (-1): WiFi not connected` | the connection dropped: press the reset button |
| `Error (200): ...` followed by a message (ESP32) | the script refused the data: check `TOKEN` and `STUDENT` |
| Success, but no row in the sheet (UNO R4 WiFi) | check `TOKEN` and `STUDENT` |

::::::::::::::::::::::::::::::::::::: instructor

The Google Sheet and its Apps Script belong to the instructor. The script
address and the token of the day are both public on this page: change the
token in the Apps Script after the session.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Several I2C sensors share the same two wires (SDA and SCL); the board calls each one by its address.
- Read the pin labels on your module, not the wire colours in a drawing.
- Install the exact libraries the sketch names: libraries for the same sensor can use different commands.
- Dummy values from `random()` let you test a sketch without sensors.
- A board online is a client: it sends a request, such as a web address with its readings, and a server answers.
- `String` glues text and numbers into a request; print the request to find typos.
- A Google Sheet with an Apps Script can log data from boards, and send instructions back to them.

::::::::::::::::::::::::::::::::::::::::::::::::
