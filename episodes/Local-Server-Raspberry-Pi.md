---
title: 'Raspberry Pi: a server of our own'
teaching: 70
exercises: 110
---

:::::::::::::::::::::::::::::::::::::: questions

- What happens on the server side when a board sends its data?
- When is a microcontroller the right tool, and when a small computer like the Raspberry Pi?
- Should the data and the logic of a farm live on site or in the cloud, and what if there is no internet at all?
- How can sensors, rules, online services and actuators work together without much code?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Compare a microcontroller and a microcomputer, and choose one for a use case
- Weigh a local server against the cloud for a farm, and name ways to connect a field without internet
- Name the actors of an IoT system: client, server, broker, external service, actuator, dashboard
- Explain how MQTT topics let many boards talk through one broker
- Build a Node-RED flow that collects the data of every station and shows it on a shared dashboard
- Build a second flow that reacts to the data and switches actuators on every board
- Combine station data with a weather forecast to take a decision

::::::::::::::::::::::::::::::::::::::::::::::::

## Where we are

So far, our boards have read sensors, switched relays and, in the last
session, gone online: the environmental station sent its readings to a
Google Sheet. Something happened on the server, but it stayed a **black
box**.

Today we open it. We build our own server on a small
computer: a **Raspberry Pi**. Our environmental stations will send their data
to it, and on the server we decide what happens next: store the data, draw
charts, warn everyone in the room, switch on a fan, or ask an online service.

The Google Sheet showed that this can be done **in the cloud**, on someone
else's computer. Today shows **how and why to do it locally**, on a computer
of our own.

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
| **In agriculture** | battery soil-moisture node in a field; pump or valve controller; frost alarm; scale under a beehive | greenhouse gateway that collects data from many nodes; local database and dashboard; camera that recognises animals or insects with a small AI model, on site and without internet; irrigation logic that uses weather forecasts |

In practice the two **work together**: microcontrollers at the edge, where
something must be measured or switched, and a microcomputer in the middle,
where data is collected, stored and turned into decisions. A typical
greenhouse: all sensors report to a Raspberry Pi, which also drives ESP32
boards controlling, for example, the peristaltic pumps of the nutrient
solution and the switches of the grow lights. All the logic runs as
Node-RED flows on the Pi.

## Local or cloud?

Where should the data and the logic live? Picture a greenhouse at the edge of
a farm. It has electricity, but no internet, and a Wi-Fi hotspot covers
perhaps 50 m at most. The boards can still form a **local network**, with
repeaters if needed, and report to a local server: a Raspberry Pi. The Pi
keeps a first **database**, runs the logic, and sends a copy of the data to
the cloud whenever a connection is available, through a network cable or a
router.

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
unreliable; the cloud is easier to update and to reach from anywhere, and a
large provider spreads the cost of servers and maintenance over many
customers. Often the answer is a **mix**: logic on site, a copy in the cloud.
Choosing is part of your job as the designer of the system.

An example from our own team: **FieldPulse**,
a field-monitoring app developed by Leone. It runs in the cloud and
brings data from the field to the phone, and it is designed so that it can
also be installed on any server, including a local one: then it works on
the farm without going through the internet.

### No internet in the field?

Many farms, especially in remote areas, have no internet in their fields, and
not every farmer wants to pay for a new contract just to bring Wi-Fi to a
field. The nodes can still talk to each other **by radio**. With **LoRa**, a
radio technology made for small, rare messages, one antenna can reach several
kilometres in open country, on a battery that lasts months. All the nodes send
to one central hub: a Raspberry Pi. From there, three architectures are
possible:

1. **Hub with internet.** The Pi has a connection (cable, mobile router) and
   sends the data to an online application.
2. **Hub with a satellite.** There is no internet, but a satellite passes
   overhead a few times a day. The hub sends its data when the satellite is
   in view, and the satellite operator delivers it to the online server. This
   is a paid service. To save battery, devices can sleep and wake up only for
   the pass: prediction services such as N2YO calculate when it happens.
3. **Fully local.** Nothing goes to the cloud. The hub collects the data of
   your fields, and perhaps of your neighbours' fields, and everyone sees it on
   their phone, connected to the local network.

A related idea is the **community network**: neighbours build and share their
own Wi-Fi network. With directional antennas, point-to-point links cover
several kilometres; with open-source router software such as OpenWrt, many
routers form a **mesh**, in which every router relays the traffic of the
others. Ninux, in Italy, is one example of such a network.

The same actors appear in all of these: a client, a server, perhaps an
external service, and an action. Only the roads between them change.

## The actors in a flow

Whatever we build today, the same actors appear. Keep this picture in mind:
for each project, ask who plays which role.

![Who is who in today's system](fig/server-flow-actors.png){alt='Diagram. On the left, the clients: the environmental stations of the participants, on ESP32 and UNO R4 WiFi boards. They publish their readings by MQTT to the local server in the middle: a Raspberry Pi with DietPi, containing an MQTT broker (Mosquitto), the notice board; Node-RED, the flows; and the memory of the farm, a database. On the right, other actors: an external weather service, which Node-RED asks and which answers; the actuators, an LED and a buzzer on every station, and one shared fan, which receive commands; and a dashboard on a phone or laptop, which shows the data of all the fields. Below the server, a dashed box: a cloud copy, sent when the internet is available.'}

- **Clients**: the sensor nodes. They measure and send.
- **Server**: receives the data, stores it and decides what to do.
- **Broker**: a "notice board" that passes messages between all the others
  (see MQTT below).
- **External services**: online services the server can ask, such as a
  weather forecast.
- **Actuators**: the boards that act on the world: LEDs, buzzers, fans, pumps.
- **Dashboard**: where people see what happens.

::::::::::::::::::::::::::::::::::::: instructor

The figure still shows an AI service and a four-output actuator board. It
needs redrawing to match this page: weather service only; an LED and a buzzer
on every station plus one shared fan.

::::::::::::::::::::::::::::::::::::::::::::::::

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
   starts ready-made packages, including the ones we need: **Node-RED** and
   the **Mosquitto** MQTT broker, and, if wanted, a database such as
   **InfluxDB** with **Grafana** charts, or **Home Assistant**.
3. **Automatic set-up**: the first start-up can be prepared in a text file,
   so the Pi configures itself without a screen or a keyboard.

The Pi arrives in class already set up, with Mosquitto, Node-RED and the
Node-RED Dashboard installed: configuring Linux is not the goal of this
course. If you want to set one up at home, see the links at the end of this
page.

## MQTT: a notice board for machines

With the Google Sheet, each board called one server and waited for its
answer. With many boards and many listeners (a database, a dashboard,
actuators), it is easier to use a **broker**, similar to a notice board in
the village square.

- A board **publishes** a message under a heading, the **topic**: for example
  `farm/field/Anna`.
- Anyone interested in that topic **subscribes** to it, and receives every new
  message, without knowing who sent it.
- Topics are organised like folders. `farm/field/+` means "every field", one
  level; `farm/#` means "everything on the farm".

The broker on our Pi is **Mosquitto**. The sender does not need to know who is
listening: adding a new dashboard or a new actuator does not change a single
line on the boards.

### The topics of our class farm

Today **every station plays one field of a farm**. The stations run a
ready-made sketch, the MQTT version of the environmental station (see
[MQTT station](mqtt-station.md)). You only enter the Wi-Fi, the address of
the Pi and your name.

| Topic | Who publishes | Who listens | Message |
|---|---|---|---|
| `farm/field/<your name>` | your station, every 30 s | Node-RED | `{"temperature":24.5,"humidity":48.2,"light":320}` |
| `farm/status/<your name>` | your station | Node-RED | `online`; the broker publishes `offline` for it if the station disappears |
| `farm/alert` | Node-RED | every station | `ON`: every LED blinks; `OFF`: quiet |
| `farm/alert/<your name>` | Node-RED | your station | `ON`: LED stays on and the buzzer beeps, so the hot field stands out; `OFF`: back to normal |
| `farm/fan` | Node-RED | the shared fan | `ON` or `OFF` |

The station also sends a `dew_point` value, which we do not need today.

The `offline` message is the station's **last will**: it leaves it with the
broker when it connects, and the broker publishes it if the station
disappears without saying goodbye. The dashboard can then show who is
connected.

Every station is now both a **client that publishes** and an **actuator
that listens**. The station does not decide anything: the decisions live on
the server, in one place.

## Node-RED: flows instead of code

**Node-RED** runs on the Pi and opens in any browser on the same network, at
the address of the Pi followed by `:1880`, for example
`http://192.168.1.20:1880`. Each service on a computer listens on its own
"door", the **port**: web pages usually use port 80, Node-RED uses 1880, and
the Mosquitto broker uses 1883.

In Node-RED you do not write a program line by line: you **drag nodes onto a
canvas and wire them together**. Messages travel along the wires from left to
right. A flow reads like a sentence: "when this arrives, check that, then do
this."

| Kind of node | Examples | What it does |
|---|---|---|
| Inputs | `mqtt in`, `inject` | a message arrives, or a timer fires |
| Logic | `switch`, `change`, `filter`, `function` | choose a path, change the message, let only changes through, compute |
| Outputs | `debug`, `mqtt out`, `http request` | show the message, send a command, call a service |
| Dashboard | gauge, chart, table, text | show data and control things from a phone |

Two habits help from the first minute:

- Press **Deploy** (top right) after every change: until then, nothing runs.
- Put **debug** nodes everywhere: they show, in the sidebar, exactly what
  travels on each wire.

Today we build **two flows**, as a real farm server would:

1. a **monitoring flow**: collect the data of every field, remember it and
   show it;
2. a **reaction flow**: watch the data and, when a field is in trouble, act.

## Exercises

::::::::::::::::::::::::::::::::::::: challenge

## Exercise 1: the farm on one screen

Your station is publishing. Now collect the data of **all** the fields.

1. Drag an `mqtt in` node, connect it to the broker on the Pi, and subscribe
   to `farm/field/+`. Set its output to "a parsed JSON object". Wire it to a
   `debug` node and press **Deploy**. Whose data arrives? How do you know
   which field sent which message?
2. Add a dashboard: a **gauge** for the temperature of your field, with
   coloured segments: green below 26 °C, orange up to 28 °C, red above. Add a
   **chart** with one line per field.
3. Breathe on your sensor, or hold it in your hand. Watch your field on the
   dashboard turn red.

The instructor's version shows every field as a coloured tile, and greys out
the stations that are offline.

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::: solution

`mqtt in` (`farm/field/+`, parsed JSON) → `switch` node that lets through
only your topic, `farm/field/<your name>` → `change` node that sets
`msg.payload` to `msg.payload.temperature` → gauge.

The field's name is in the **topic**: `msg.topic` is, for example,
`farm/field/Margherita`. A chart draws one line per **series**, and by default it
uses `msg.topic` as the series name: so every field gets its own line without
any extra work. A table can show all the fields at once.


To let the reaction flow see every field, the server must **remember** the
latest reading of each one. One `function` node does it, in the **global**
memory of Node-RED, which every flow can read:

```js
// remember the latest reading of every field
const fields = global.get("fields") || {};
const name = msg.topic.split("/")[2];   // "farm/field/Anna" -> "Anna"
fields[name] = msg.payload;
global.set("fields", fields);
return msg;
```

This is the simplest "database": it keeps only the latest reading of each
field, in the memory of Node-RED. That is all the alarm needs. After a
restart of the Pi the memory is empty, but it fills again within 30 seconds,
as soon as every station has sent once. What it cannot do is remember the
past: see "A real database" below.

:::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Exercise 2: one field is too hot, everyone knows

Build the reaction flow:

- when **any** field is above 28 °C, publish `ON` to `farm/alert` (every
  station's LED blinks) and to `farm/fan` (the shared fan starts);
- when all fields are cool again, publish `OFF`.

Then test it: one person warms their sensor. What happens in the room?

The shared fan sits on the relay of one station. To switch a **bigger
device**, such as a real fan, a heater or a pump, a certified **smart plug**
with MQTT can listen instead: nobody touches mains voltage. Its topic is
different from `farm/fan`, so Node-RED translates: one `mqtt in`, one
`change`, one `mqtt out`.

What happens when the temperature hovers around 28 °C? How would you avoid
the fan switching on and off every few seconds, and the broker being flooded
with the same `ON` every 30 seconds?

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::: solution

A `switch` node with two rules sends the message along one of two wires: one
to a `change` node that sets the payload to `ON`, the other to a `change`
node that sets it to `OFF`. Both go through a **`filter`** node, which lets a
message through only when it differs from the last one, and then to two
`mqtt out` nodes, `farm/alert` and `farm/fan`. Tick **retain** on them: the
broker then keeps the last command, and a station that restarts receives the
current state at once, instead of waiting for the next change.

To make the hot field stand out, a second branch publishes `ON` or `OFF` to
`farm/alert/<name>` for that field only, also with retain. The name comes from
the topic of the incoming message, as in Exercise 1.

Around 28 °C the fan would flicker. Use **two thresholds**: on above 28 °C,
off only below 26 °C, as with the pumps in [Functions](functions.md). In
between, send nothing: everything keeps its state.

To watch **all** the fields, not only the one that just sent, look at the
hottest of them. With the memory from Exercise 1:

```js
// alarm with two thresholds, over all the fields
const ON_ABOVE = 28;   // °C
const OFF_BELOW = 26;  // °C

const fields = global.get("fields") || {};
const temps = Object.values(fields).map(f => f.temperature);
const hottest = Math.max(...temps);

let alarm = flow.get("alarm") || false;
if (!alarm && hottest > ON_ABOVE) alarm = true;
if (alarm && hottest < OFF_BELOW) alarm = false;
flow.set("alarm", alarm);

msg.payload = alarm ? "ON" : "OFF";
return msg;
```

:::::::::::::::::::::::::::::::::

What if a station switches off while its field is hot? Its last reading
stays in memory, and the alarm would never end. The instructor's flow
listens to `farm/status/+` as well, and ignores the fields that are offline.

::::::::::::::::::::::::::::::::::::: discussion

### Why do we need a server for this?

"It's too hot, so I switch on my fan": a single microcontroller can do that
alone, with no server. So why bother?

- The thresholds now live in **one place**, the single source of truth.
  What is easier to change: one flow, or twenty sketches?
- What happens to the farm when the Pi is switched off? Is a central server
  also a single point of failure? What would you keep on the boards, just in
  case?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### Thought experiment: the neighbours

Imagine that the stations in the room are not fields of one farm, but farms
along a valley, all connected to the same local server. A fungal disease
appears in one of them, or a frost arrives from the top of the valley.

- What could the server tell the neighbours, before the problem reaches
  them?
- Which data would each farmer be willing to share, and which not?
- Who owns the server, who maintains it, and who decides the thresholds?

No single station can see the valley; a shared server can. This is the real
reason for a layer above the microcontrollers.

:::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: callout

### A real database

Our memory keeps only the latest reading of each field. A farm also wants
the **past**: how warm was the greenhouse last night, how much light did
the plants get this month? For that, every reading goes into a
**time-series database**, made for values with a time stamp, such as
**InfluxDB**, and **Grafana** draws the charts. DietPi installs both in a
few clicks, and Node-RED writes to InfluxDB with one extra node. The alarm
does not change: it still reacts to every new reading.

:::::::::::::::::::::::::::::::::::::::::

## Exercise 3: closing the circle with the weather

Until now, the server only used our own sensors. Now it also asks an **online
service**: the client sends, the server asks for help, and an actuator acts.

::::::::::::::::::::::::::::::::::::: challenge

## Frost or rain ahead?

1. Test the forecast in your browser first. **Open-Meteo** is free for
   non-commercial use and needs no key:
   `https://api.open-meteo.com/v1/forecast?latitude=41.88&longitude=12.49&daily=precipitation_sum,et0_fao_evapotranspiration,temperature_2m_min&timezone=auto`
   (change the latitude and longitude to your place).
2. In Node-RED, an `inject` node fires once an hour, and an `http request`
   node calls the same address, with the output set to "a parsed JSON
   object".
3. Combine the forecast with the readings of the stations, and choose **one**
   rule, for example:
   - **frost**: tonight's minimum is below 2 °C → alert the farmer and show
     "Close the greenhouse" on the dashboard;
   - **irrigation**: rain is forecast for tomorrow (more than 5 mm) → do not
     irrigate today, even if the field is dry; show the reason.
4. What does your flow do when Open-Meteo does not answer?

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::: solution

`inject` (every hour) → `http request` (Open-Meteo, parsed JSON) → `change`
node that saves the forecast in flow memory, for example `flow.forecast` =
`msg.payload.daily`. The daily values are lists, one value per day:
`flow.forecast.temperature_2m_min[0]` is tonight's minimum,
`flow.forecast.precipitation_sum[1]` is tomorrow's rain.

The reaction flow then checks the forecast as well as the stations, with a
`switch` node or a few lines in a `function` node. Always show the
**reason** of a decision on the dashboard: people trust a rule they can
read.

If the service does not answer, the `http request` node returns an error
code (`msg.statusCode` is not 200). A `catch` node, or a `switch` on the
status code, can keep the last good forecast and show "forecast not
available" instead of making a decision on nothing.

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### And artificial intelligence?

The next step could be to send the data to an AI service and ask for advice,
or to train a model on pictures from a camera above a sticky insect trap, to
count whiteflies every week. These are real and interesting uses, and they
need the same actors as today.

But they need care: an AI model needs a lot of good data (a forecast of a
harvest needs at least a few seasons of history), and its answers can be
wrong without warning. For decisions that switch real devices, prefer rules
you can read, and keep safety limits. We will come back to AI in a later
session.

:::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Exercise 4: your own flow (if time allows)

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
- Always decide what happens when a service, or a station, does not answer.

:::::::::::::::::::::::::::::::::::::::::

### Free services to explore

| Service | What it offers | Key |
|---|---|---|
| [Open-Meteo](https://open-meteo.com/en/docs) | weather forecasts, ET₀, soil temperature and moisture | none (non-commercial use) |
| [NASA POWER](https://power.larc.nasa.gov/) | solar and agroclimatology data, from 1981 onward | none |
| [Sunrise-Sunset](https://sunrise-sunset.org/api) | sunrise, sunset and day length for any place | none (a link to the site is required) |
| [N2YO](https://www.n2yo.com/api/) | satellite pass predictions | free key |
| [Public APIs list](https://github.com/public-apis/public-apis) | a long list of free services, by theme | varies |

::::::::::::::::::::::::::::::::::::: instructor

### Preparing the session

- **Prepare everything in advance.** When we switched from the Google Sheet
  sketch to the game in session 3, changing code in class cost a lot of time.
  The stations get the ready-made MQTT sketch; participants only edit Wi-Fi,
  the Pi's address and their name. The goal is to understand the concepts,
  not to type them.
- The file `farm-flows.json` has the instructor's flows for Exercises 1 to
  3, one tab each, with the dashboard at `http://<pi>:1880/dashboard`. Import
  it with **Menu → Import**. It needs Node-RED Dashboard 2.0
  (`@flowfuse/node-red-dashboard`). A group that gets stuck can import it and
  carry on. The smart-plug nodes in Exercise 2 are disabled until a plug is
  set up.
- One LED (and optionally a buzzer) on every station, and one shared fan on
  the relay of one station. Optionally, a smart plug (Shelly or Tasmota) for a
  bigger device, driven by Node-RED from `farm/fan`. See the wiring on the
  [MQTT station](mqtt-station.md) page.
- A suggested timing for the 3 hours: 15 min where we are and
  microcontroller vs microcomputer; 15 min local vs cloud and connectivity;
  15 min actors, DietPi, MQTT; 15 min Node-RED tour; 10 min stations
  connected. Then Exercise 1 (35 min), break, Exercise 2 and the discussion
  (40 min), Exercise 3 (25 min), Exercise 4 or questions (10 min).

::::::::::::::::::::::::::::::::::::::::::::::::

## More material

- Raspberry Pi: [Getting started](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- DietPi: [Installation](https://dietpi.com/docs/install/) and
  [software list](https://dietpi.com/docs/software/)
- Node-RED: [Running on a Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)
- Node-RED Dashboard 2.0: [documentation](https://dashboard.flowfuse.com/)
- MQTT: [mqtt.org](https://mqtt.org/), and the Mosquitto broker:
  [mosquitto.org](https://mosquitto.org/)
- LoRa and LoRaWAN: [The Things Network documentation](https://www.thethingsnetwork.org/docs/lorawan/)
- OpenWrt, open-source router software: [openwrt.org](https://openwrt.org/)
- FAO Irrigation and Drainage Paper 56, *Crop evapotranspiration*:
  [online edition](https://www.fao.org/3/X0490E/x0490e00.htm)

::::::::::::::::::::::::::::::::::::: keypoints

- A microcontroller runs one program, starts at once and uses little power; a microcomputer runs an operating system and can act as a server, at the price of more complexity.
- The two work together: microcontrollers measure and switch at the edge, a microcomputer collects, stores and decides in the middle.
- A local server keeps working without internet; the cloud is easier to maintain and reach. Often the answer is both.
- Without internet in the field, nodes can still reach a local hub by radio (LoRa) or through a community network; the hub can then go online, use a satellite, or stay fully local.
- Every IoT system has the same actors: clients, a server, often a broker, external services, actuators and a dashboard.
- With MQTT, boards publish to topics on a broker, and anyone can subscribe, without changing the boards.
- A server typically runs two flows: one collects and shows the data, the other watches it and reacts, here warning every field at once.
- Online services such as Open-Meteo extend what the server knows; for decisions that switch real devices, prefer transparent rules and keep safety limits.

::::::::::::::::::::::::::::::::::::::::::::::::

