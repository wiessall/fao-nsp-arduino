---
title: 'Rasberry Pi: a server of our own'
teaching: 70
exercises: 110
---

:::::::::::::::::::::::::::::::::::::: questions

- What happens on the server side when a board sends its data?
- When is a microcontroller the right tool, and when a small computer like the Raspberry Pi?
- Should the data and the logic of a farm live on site or in the cloud?
- How can sensors, rules, online services and actuators work together without much code?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Compare a microcontroller and a microcomputer, and choose one for a use case
- Weigh a local server against the cloud for a farm
- Name the actors of an IoT system: client, server, broker, external service, actuator
- Build Node-RED flows that receive data from the environmental station and react to it
- Combine sensor data with a weather service to take a decision

::::::::::::::::::::::::::::::::::::::::::::::::

## Where we are

So far, our boards have read sensors, switched relays and, in the last
session, gone online: the environmental station sent its readings to a
Google Sheet. Something happened on the server, but it stayed a **black
box**.

Today we open it. We build our own server on a small
computer: a **Raspberry Pi**. Our environmental stations will send their data
to it, and on the server we decide what happens next: store the data, draw
charts, switch a fan, or reach an online service.


:::::::::::::::::::::::::::::::::::::::::

## Microcontroller or microcomputer?

The Arduino and the ESP32 are **microcontrollers**: one chip that runs one
program, your sketch, over and over. The Raspberry Pi is a
**microcomputer**: a complete computer of small size, with an
operating system (Linux) that runs many programs at the same time.

| | Arduino, ESP32 (microcontroller) | Raspberry Pi (microcomputer) |
|---|---|---|
| **What runs on it** | one program, the sketch, in a loop | an operating system and many programs at once |
| **Start-up** | immediate | tens of seconds of booting |
| **Power** | a fraction of a watt; an ESP32 in deep sleep only microwatts | about 3 W when idle (Pi 5); needs a 5 V, 5 A (27 W) USB-C supply |
| **Power cut** | restarts and carries on | can damage the memory card: shut down properly, protect the power |
| **Analog sensors** | built-in analog inputs | none: needs an extra converter chip |
| **Timing** | precise and predictable | the operating system decides when your program runs |
| **Language** | C/C++ (Arduino) | almost any; Python is the most common |
| **Storage** | kilobytes to a few megabytes | gigabytes: databases, photos, logs |
| **Role in a network** | client: sends and receives small messages | can be a server: broker, flows, database, dashboard |
| **Screen, camera** | not really | HDMI, camera port, USB |

The Raspberry Pi also has pins to connect sensors and LEDs directly, like an
Arduino. You program them in **Python**. For people who already program, this
is a real advantage: the libraries they use on a laptop for data analysis,
image processing or AI run on the Pi too.

The price of all this power is **complexity**. An operating system needs
updates, security patches and passwords; a memory card wears out; a sudden
power cut can corrupt it. For a battery-powered node in the middle of a field,
or for a simple task such as "start the pump when the soil is dry", a
microcontroller is simpler, cheaper, more frugal and more robust.

### Use cases

| | Microcontroller | Microcomputer |
|---|---|---|
| **In general** | thermostat, washing machine, remote control, fitness band, sensor node | home server, media centre, information screen, robot "brain" with a camera |
| **In agriculture** | battery soil-moisture node in a field; pump or valve controller; frost alarm; scale under a beehive | greenhouse gateway that collects data from many nodes; local database and dashboard; camera for plant growth or insect traps; irrigation logic that uses weather forecasts |

In practice the two **work together**: microcontrollers at the edge, where
something must be measured or switched, and a microcomputer in the middle,
where data is collected, stored and turned into decisions. In this case, all sensors report to a Raspberry Pi,
which also drives ESP32 boards controlling for example the peristaltic pumps of the
nutrient solution and the switches of the grow lights. All the logic runs as
Node-RED flows on the Pi.

## Local or cloud?

Where should the data and the logic live? Picture a greenhouse at the edge of
a farm. It has electricity, but no internet, and a Wi-Fi hotspot covers
perhaps max 50 m. The boards can still form a **local network**, with repeaters if
needed, and report to a local server: a Raspberry Pi. The Pi keeps a first
**database**, runs the logic, and sends a copy of the data to the cloud
whenever a connection is available, through a network cable or a router.

| | Local server (a Pi on site) | Cloud |
|---|---|---|
| **Without internet** | keeps working: the logic stays on site | stops, or waits |
| **Reaction time** | immediate | depends on the connection |
| **Maintenance** | yours: updates, backups, hardware | done by the provider |
| **Risks** | theft, flood, heat, a burnt board | connection loss, outages, provider changes |
| **Access from far away** | needs extra setup | built in |
| **Data** | stays on the farm | leaves the farm |
| **Costs** | hardware, once | often a subscription |

There is no single right answer. Local logic is safer when the connection is
unreliable; the cloud is easier to update and to reach from anywhere. Often
the answer is a **mix**: logic on site, a copy in the cloud. Choosing is part
of your job as the designer of the system.

An example from our own team: **FieldPulse**,
a field-monitoring app developed by Leone. It runs in the cloud and
brings data from the field to the phone, and it is designed so that it can
also be installed on any server, including a local one.

## The actors in a flow

Whatever we build today, the same actors appear. Keep this picture in mind:
for each project, ask who plays which role.

![Who is who in today's system](fig/server-flow-actors.png){alt='Diagram. On the left, two clients: sensor node 1, an environmental station on an ESP32, and sensor node 2, an environmental station on an UNO R4 WiFi. They send readings, by HTTP or MQTT, to the local server in the middle: a Raspberry Pi with DietPi, containing an MQTT broker (Mosquitto), the notice board; Node-RED, the flows; and a database, the memory of the farm. On the right, other actors: external services such as weather and AI, which Node-RED asks and which answer; an actuator node with four outputs (fan, pump, light, alarm), which receives commands; and a dashboard on a phone or laptop, which shows charts. Below the server, a dashed box: a cloud copy, sent when the internet is available.'}

- **Clients**: the sensor nodes. They measure and send.
- **Server**: receives the data, stores it and decides what to do.
- **Broker**: a "notice board" that passes messages between all the others
  (see MQTT below).
- **External services**: online services the server can ask, such as a
  weather forecast or an AI model.
- **Actuators**: the boards that act on the world: pumps, fans, lights.
- **Dashboard**: where people see what happens.

## Our server: a Raspberry Pi with DietPi

We use a **Raspberry Pi 5** with 4 GB of memory, powered by a
27 W supply. The first start-up is done from a memory card; an SSD can be
added for speed and durability.

A Raspberry Pi needs an operating system. The main options:

- **Raspberry Pi OS**: the official system, with or without a desktop. It has
  the largest community and the most tutorials, and it is installed with the
  Raspberry Pi Imager.
- **DietPi**: a lightweight system based on the same Linux family (Debian),
  designed for small servers.
- Others, such as Ubuntu Server, or systems dedicated to one application,
  such as Home Assistant OS.

For our application we chose **DietPi**, mainly for three reasons:

1. **Lightweight**: no desktop and little in the background, so the Pi's
   resources go to our services.
2. **IoT software in a few clicks**: its menu, `dietpi-software`, installs and
   starts ready-made packages, including the three we need: **Node-RED**, the
   **Mosquitto** MQTT broker, and, if wanted, **Home Assistant**.
3. **Automatic set-up**: the first start-up can be prepared in a text file,
   so the Pi configures itself without a screen or a keyboard.

The Pi arrives in class already set up: configuring Linux is not the goal of
this course. If you want to set one up at home you can find many tutorials online.

## MQTT: a notice board for machines

With the Google Sheet, each board called one server and waited for its
answer. With many boards and many listeners (a database, a dashboard, an
actuator), it is easier to use a **broker**, similar to a notice board in the village
square.

- A board **publishes** a message under a heading, the **topic**: for example
  `farm/greenhouse1/temperature`.
- Anyone interested in that topic **subscribes** to it, and receives every new
  message, without knowing who sent it.
- Topics are organised like folders. `farm/greenhouse1/#` means "everything
  from greenhouse 1".

The broker on our Pi is **Mosquitto**. The sender does not need to know who is
listening: adding a new dashboard or a new actuator does not change a single
line on the boards.

::::::::::::::::::::::::::::::::::::: instructor

### Open question for the teaching team: HTTP first, or straight to MQTT?

How should the environmental stations send their data to the Pi?

- **Option A, HTTP first.** Node-RED receives the same kind of request as the
  Google Script, with an `http in` node and an `http response` node. The
  sketch stays almost the same: a new address (the Pi's IP address, port
  1880, a path such as `/station`), and a plain client instead of a secure
  one (`WiFiClient` instead of `WiFiClientSecure` on the ESP32, or instead of
  `WiFiSSLClient` on the UNO R4 WiFi). Close to what participants already
  know.
- **Option B, straight to MQTT.** The sketch publishes to Mosquitto with an
  MQTT library (for example ArduinoMqttClient or PubSubClient). It takes a few
  more lines and a new library, but it is the standard way in IoT and it
  makes the broker part of the picture from the start.
- **Option C, both**: HTTP in the first half, MQTT in the second.

Please comment here.

::::::::::::::::::::::::::::::::::::::::::::::::

## Node-RED: flows instead of code

**Node-RED** runs on the Pi and opens in any browser on the same network, at
the address of the Pi followed by `:1880`, for example
`http://192.168.1.20:1880`. Each service on a computer listens on its own
"door", the **port**: web pages usually use port 80, Node-RED uses 1880.

In Node-RED you do not write a program line by line: you **drag nodes onto a
canvas and wire them together**. Messages travel along the wires from left to
right. A flow reads like a sentence: "when this arrives, check that, then do
this."

| Kind of node | Examples | What it does |
|---|---|---|
| Inputs | `mqtt in`, `http in`, `inject` | a message arrives, or a timer fires |
| Logic | `switch`, `change`, `function` | choose a path, change the message, compute |
| Outputs | `debug`, `mqtt out`, `http request` | show the message, send a command, call a service |
| Dashboard | gauge, chart, button, switch | show data and control things from a phone |

Two habits help from the first minute:

- Press **Deploy** (top right) after every change: until then, nothing runs.
- Put **debug** nodes everywhere: they show, in the sidebar, exactly what
  travels on each wire.


## Exercises

::::::::::::::::::::::::::::::::::::: instructor

### Open question for the teaching team: the actuator board

The plan is one board with **four outputs** (for example coloured LEDs, a
fan, a small pump), driven by Node-RED flows, ideally without changing its
Arduino code. Still to decide:

- one shared board in the room, or each participant's board also listening
  for commands?
- which four outputs?
- does the board receive commands by MQTT (it subscribes to topics such as
  `farm/actuator/fan`) or by HTTP?

Please comment here.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Exercise 1: see your data arrive

Connect your environmental station to the Pi. In Node-RED, build a flow that
receives its readings and shows them in a `debug` node. Then add a dashboard
with a gauge for the temperature and a chart for the humidity.

:::::::::::::::::::::::: solution

One possible flow: an input node (`mqtt in` subscribed to your station's
topic, or `http in`) → a `json` node, if the data arrives as text → a
`change` node that picks one value (`msg.payload.temperature`) → a gauge.
Wire a second branch to a chart for the humidity. Keep a `debug` node on the
input to see the raw message.

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Exercise 2: from a reading to an action

Build a flow that reacts to your station:

- temperature above 28 °C: switch on the **fan**;
- humidity above 85 %: switch on the **alarm light** (high humidity favours
  fungal diseases).

What happens when the temperature hovers around 28 °C? How would you avoid
the fan switching on and off every few seconds?

:::::::::::::::::::::::: solution

A `switch` node with two rules sends the message along one of two wires: one
to a `change` node that sets the payload to `ON`, the other to a `change`
node that sets it to `OFF`, both leading to the output (for example
`mqtt out` on the fan's topic).

Around 28 °C the fan would flicker. Use **two thresholds**: on above 28 °C,
off only below 26 °C, as with the pumps in [Functions](functions.md). In
between, send nothing: the fan keeps its state.

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

## Exercise 3: closing the circle

Until now, the server only used our own sensors. Now it also asks **online
services**: the client sends, the server asks for help, and an actuator acts.
Three variations on the same circle:

### A. Weather, AI, irrigation

The classic example that show every actor at once.

1. Node-RED asks **Open-Meteo** for the forecast. Open-Meteo is free for
   non-commercial use, and needs no key. Test it first in a browser, for
   example:
   `https://api.open-meteo.com/v1/forecast?latitude=41.88&longitude=12.49&daily=precipitation_sum,et0_fao_evapotranspiration,temperature_2m_min&timezone=auto`
2. It combines the forecast with the readings of the station.
3. It sends both to an **AI service** with a question such as: "Here are the
   forecast and the readings. Should we irrigate today? Answer YES or NO,
   then give one reason."
4. If the answer is YES, it switches on the pump, and shows the reason on the
   dashboard.

::::::::::::::::::::::::::::::::::::: instructor

### Open question for the teaching team: which AI service, whose key?

Which AI service do we call from Node-RED, and with whose API key? Options:
an online service with one class key kept on the Pi (never in the
participants' sketches), or a demonstration by the instructor only. Please
comment here.

::::::::::::::::::::::::::::::::::::::::::::::::

### B. Waiting for the satellite

Imagine a battery-powered sensor in the highlands of Kenya, far from any
mobile network. It sends its data through a satellite, which is overhead only
a few minutes at a time. To save battery, the device sleeps, and wakes up
only when a satellite passes. Prediction services such as N2YO (free, with a
key) calculate these passes; a server can turn the predictions into wake-up
times for the device. A completely different problem, but the same actors:
a client, a server, an external service, and an action.

::::::::::::::::::::::::::::::::::::: challenge

## Exercise 4: your own flow

Pick a problem from your own work, and design a flow for it.

1. On paper first: who is the **client**, who the **server**, which
   **external service**, which **actuator**, and what does the dashboard
   show?
2. Choose a free service from the list below, and test it in your browser.
3. Build the flow step by step, with a `debug` node after each new node.

:::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::: callout

### Tips for building flows

- Start from a flow that works, and change **one node at a time**.
- Copy and paste: export a working flow, import it, rearrange the pieces.
- Test every online service in the browser before using it in a flow, as we
  did with the Google Sheet.
- Give nodes clear names, and keep thresholds in one place.
- Always decide what happens when a service does not answer.

:::::::::::::::::::::::::::::::::::::::::

### Free services to explore

| Service | What it offers | Key |
|---|---|---|
| [Open-Meteo](https://open-meteo.com/en/docs) | weather forecasts, ET₀, soil temperature and moisture | none (non-commercial use) |
| [NASA POWER](https://power.larc.nasa.gov/) | solar and agroclimatology data, from 1981 onward | none |
| [Sunrise-Sunset](https://sunrise-sunset.org/api) | sunrise, sunset and day length for any place | none (a link to the site is required) |
| [N2YO](https://www.n2yo.com/api/) | satellite pass predictions | free key |
| [Public APIs list](https://github.com/public-apis/public-apis) | a long list of free services, by theme | varies |

## More material

- Raspberry Pi: [Getting started](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- DietPi: [Installation](https://dietpi.com/docs/install/) and
  [software list](https://dietpi.com/docs/software/)
- Node-RED: [Running on a Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)
- Node-RED Dashboard 2.0: [documentation](https://dashboard.flowfuse.com/)
- MQTT: [mqtt.org](https://mqtt.org/), and the Mosquitto broker:
  [mosquitto.org](https://mosquitto.org/)
- FAO Irrigation and Drainage Paper 56, *Crop evapotranspiration*:
  [online edition](https://www.fao.org/3/X0490E/x0490e00.htm)

::::::::::::::::::::::::::::::::::::: keypoints

- A microcontroller runs one program, starts at once and uses little power; a microcomputer runs an operating system and can act as a server, at the price of more complexity.
- The two work together: microcontrollers measure and switch at the edge, a microcomputer collects, stores and decides in the middle.
- A local server keeps working without internet; the cloud is easier to maintain and reach. Often the answer is both.
- Every IoT system has the same actors: clients, a server, often a broker, external services, actuators and a dashboard.
- With MQTT, boards publish to topics on a broker, and anyone can subscribe, without changing the boards.
- Node-RED builds the server logic by wiring nodes: "when this arrives, check that, then do this".
- Online services such as Open-Meteo extend what the server knows; for decisions that switch real devices, prefer transparent rules and keep safety limits.

::::::::::::::::::::::::::::::::::::::::::::::::
