# MQTT Client

MQTT is a lightweight publish and subscribe protocol. A PLC connects to an MQTT broker, publishes messages to topics, and receives the messages other clients publish to the topics it subscribes to. The OpenPLC Editor and the OpenPLC Web editor ship an **MQTT** library of four function blocks that turn your PLC program into an MQTT 3.1.1 client.

The PLC is always a client. You need an external broker (Mosquitto, EMQX, HiveMQ, a cloud IoT service, or similar) that both the PLC and the other clients can reach.

Your program decides what to publish, when, and in which format. There is no screen that selects variables to publish: you call the blocks from your logic, in any IEC 61131-3 language (ST, IL, LD, FBD, and SFC actions and transitions written in them).

![The Library panel with the MQTT library expanded to its four blocks, MQTT_CLIENT selected and its help text shown below the tree, next to an ST program that uses MQTT_CLIENT, MQTT_PUBLISH and MQTT_SUBSCRIBE](images/mqtt-library-blocks.png)

---

## The MQTT library

The **MQTT** library is a system library. It comes bundled with the compiler, is always on in every project, and cannot be uninstalled. You do not add it to a project.

To see it, click **+ Manage libraries…** under the **Library** section of the side panel and open the **System Libraries** tab. **MQTT** is listed as **bundled**, with **Bundled with strucpp** as its source and four POUs.

![Library Manager on the System Libraries tab with the MQTT library selected: Source "Bundled with strucpp" and the four function blocks MQTT_CLIENT, MQTT_PUBLISH, MQTT_SUBSCRIBE and MQTT_UNSUBSCRIBE](images/mqtt-system-library.png)

The library holds four function blocks:

| Block | What it does |
|---|---|
| **MQTT_CLIENT** | Holds one broker connection while its `ENABLE` input is TRUE and outputs `CONNECTION`, the handle the other three blocks use. |
| **MQTT_PUBLISH** | Publishes one message to a topic on a rising edge of `EXECUTE` while `BUSY` is FALSE. |
| **MQTT_SUBSCRIBE** | Subscribes to a topic or topic filter and hands each received message to the program, with the topic it was published to. |
| **MQTT_UNSUBSCRIBE** | Ends a subscription on a rising edge of `EXECUTE` while `BUSY` is FALSE. |

Click a block in the **Library** panel to read its help text in the box below the tree. The [MQTT function blocks](function-blocks) page describes every input, output and error code.

OpenPLC Runtime v3 cannot run the MQTT client: it does not offer the blocks, and a program that uses them does not build for it (the build names the block and the target). Every other target offers them.

---

## Before you start

You need:

- A broker the PLC can reach on the network, with its address and port.
- The broker's user name and password, if it asks for them.
- When the broker uses TLS with a certificate signed by a private CA, that CA certificate as a PEM file. See [MQTT certificates](certificates).
- A target that runs the MQTT client: OpenPLC Runtime v4, or a microcontroller board with a network interface and enough memory (see [Targets and limits](#targets-and-limits)).

> **Warning:** A broker password or a client private key is an input of **MQTT_CLIENT**, so it is part of the program. It travels with the project file, the upload to the device and, when the AI assistant is on, the code context sent to the AI service. Treat such a project as a secret. The debugger shows neither `PASSWORD` nor `CLIENT_KEY`.
>
> Deleting a password or key from the project does not withdraw it: copies remain in earlier project files, uploads and devices. When a saved credential is no longer wanted or may have leaked, change it on the broker (rotate it), then update the program.

> **Warning:** With `TLS` set to FALSE, the user name, the password and every payload travel over the network in clear text, readable by anyone on the path. Use plaintext MQTT only on an isolated network.

> **Warning:** A received payload is untrusted input. Any client the broker lets publish to your topic can send it, so your program must check each payload (length, format, range) before acting on it. Who may connect, publish and subscribe is decided on the broker: its authentication, its access control lists (ACLs) and TLS are your controls as integrator, and the PLC does not replace them.

---

## A first program

This example connects to a broker over TLS, publishes a state message on a rising edge of `send`, and reads commands from another topic.

1. Open **Device > Certificates** and add the CA certificate of your broker under the name `plant-ca`. See [MQTT certificates](certificates).
2. Open your program and declare the variables:

   | Name | Type | Initial value |
   |---|---|---|
   | `connect` | BOOL | TRUE |
   | `send` | BOOL | |
   | `run` | BOOL | |
   | `client1` | MQTT_CLIENT | |
   | `pub` | MQTT_PUBLISH | |
   | `sub` | MQTT_SUBSCRIBE | |

3. Write the body:

   ```
   client1(ENABLE := connect, BROKER := 'broker.plant.local', CA_CERT := 'plant-ca');
   pub(CLIENT := client1.CONNECTION, EXECUTE := send, TOPIC := 'plant/line1/state', PAYLOAD := '{"run":true}', QOS := 1);
   sub(CLIENT := client1.CONNECTION, EXECUTE := client1.CONNECTED, TOPIC_FILTER := 'plant/line1/cmd', QOS := 1);
   IF sub.RECEIVED THEN
     run := sub.PAYLOAD = 'start';
   END_IF;
   ```

4. Open **Build options** in the toolbar and choose **Build only**, or upload the program to your device as usual.

The job blocks take the connection on their `CLIENT` input, wired from the client's `CONNECTION` output: `CLIENT := client1.CONNECTION` in ST and IL, a wire from **CONNECTION** to **CLIENT** in FBD and LD. Several blocks can share one connection.

`TLS` is left at its default, TRUE, so the client connects on port 8883 and checks the broker's certificate against `plant-ca`. Wiring `EXECUTE` of **MQTT_SUBSCRIBE** to the client's `CONNECTED` output subscribes again each time the client connects.

The console shows the build. On a Runtime v4 target it reports the certificate list the build carries to the device.

![Build only of the MQTT program on an OpenPLC Runtime v4 target: the console reports the generated certificate table with 1 certificate and ends with "Compilation complete"](images/mqtt-build-only-console.png)

> **Tip:** The program builds the payload text itself. Building and parsing JSON or any other format is up to your logic; the blocks send and receive the STRING exactly as given.

---

## How the blocks behave

- **Nothing waits on the network inside the scan.** An operation starts on one call and reports its result on later calls through `BUSY`, `DONE`, `ERROR` and `ERROR_ID`. A broker that is down, slow or refusing never stops the PLC.
- **Reconnection is automatic.** While `ENABLE` stays TRUE, a client that loses or fails its connection retries after 1, 2, 4, 8 and 16 seconds, then every 30 seconds, and restores its subscriptions with no action from the program. Setting `ENABLE` to FALSE closes the connection and stops the retries.
- **MQTT 3.1.1, QoS 0 and 1.** QoS 2 is not offered. Every connection starts a clean session. Keep-alive is 30 seconds and the connection timeout 10 seconds unless you set them. A last-will message is optional.
- **Nothing is cut silently.** A topic, text or payload longer than the target's limit is refused with error code 11 (too long), never cut and sent. A received message that does not fit is reported the same way. The client private key is the exception: on Runtime v4 a key over 2,048 characters fails the key check with error code 6.
- **One list of error codes on every target.** What a target cannot do is reported with an error code, never by a different block interface, so one program builds for every supported target.
- Connection state shows only through the block outputs and the runtime log. No screen shows it.

---

## Targets and limits

### OpenPLC Runtime v4

Runtime v4 on Linux and on Windows runs the MQTT client with TLS. It checks the broker's host name, chain and validity against a public CA or a CA certificate of the project list, and supports client certificates.

| Limit | Value |
|---|---|
| Connections | 16 |
| Subscriptions per connection | 16 |
| Queued messages per subscription | 16 |
| Payload | 1,024 bytes |
| Topic, topic filter, broker, client ID, user name, password and certificate names | 254 characters |
| Client private key | 2,048 characters (a longer key fails the key check with error code 6) |

The MQTT blocks need Runtime v4 4.4.2 or later. The editor reads the runtime version of the device and refuses to build or upload a program that uses the MQTT blocks to an older Runtime v4, naming that minimum version. Update the device to Runtime v4 4.4.2 or later.

### Simulator

In the simulator the MQTT blocks build and run but never connect: they report error code 18 (not available in the simulator), and the rest of the program simulates normally. To test against a broker, run the program on Runtime v4 on your computer, or on a board.

### Microcontroller boards

Every microcontroller board offers the MQTT blocks. The editor sets each board's size class, limits and TLS support itself; values a board package declares for MQTT have no effect. Bare-metal programs are built and uploaded from the OpenPLC Editor desktop app; the web editor does not build bare-metal firmware.

On every board:

- The broker is an IPv4 address. A host name or an IPv6 address ends with error code 9 (host name not supported).
- Client certificates and client keys are not supported: a non-empty `CLIENT_CERT` or `CLIENT_KEY` ends with error code 17. On a board the `CLIENT_KEY` input holds at most 64 characters.
- At most one connection attempt starts per scan pass, shared by MQTT and the Modbus TCP master.
- `TLS` defaults to TRUE. A board without TLS reports error code 17 (not supported on this target) and sends nothing until the program sets `TLS := FALSE`. A connection never falls back to plain TCP on its own.

On the Wi-Fi of the ESP8266 boards and of the Raspberry Pico W and Pico 2 W, and on ENC28J60 Ethernet, a connection attempt can hold the PLC loop for up to 500 ms between two scans. On the other boards no MQTT operation holds the loop.

> **Note:** On an ESP32 board over Wi-Fi, the time between two scans varies even without MQTT. On ESP32 WROOM, a 10 ms task reached about 12.3 ms between two scans with no MQTT client, and MQTT with TLS handshakes running added about 0.4 ms to that. Allow for this margin in time-critical programs.

#### Size classes

The editor gives each board a size class from the RAM the board has for program data: class L from 256 KiB, class M from 64 KiB, and class S below. A board the editor does not list takes class S. The class sets the limits:

| Class | Connections | Subscriptions per connection | Queued messages per subscription | Payload |
|---|---|---|---|---|
| L | 2 | 4 | 4 | 1,024 bytes |
| M | 1 | 4 | 2 | 512 bytes |
| S | 1 | 2 | 1 | 256 bytes |

Text inputs take up to 254 characters on every class.

#### Boards with TLS

TLS is available only on these dual-core ESP32 boards:

| Board | Class | TLS connections |
|---|---|---|
| ESP32 WROOM, ESP32 Generic, ESP32 WROVER, ESP32-DOIT DEVKIT V1, SEQUENT-ESP32-PI | M | 1 |
| ESP32-S3, Arduino Nano ESP32 | L | 2, one handshake at a time |

A board of this list whose package also offers Ethernet has no TLS. Every other board connects over plain TCP only, so its program sets `TLS := FALSE`.

On the boards with TLS:

- The broker's certificate is checked against a CA certificate of the project list only, named in `CA_CERT`. An empty `CA_CERT` with TLS on ends with error code 4 (certificate invalid).
- The broker's certificate must list the broker's IPv4 address as an IP subject alternative name. A certificate that lists only a host name is refused with error code 4.
- A board has no network time, so it checks certificate expiry against the time the firmware was built. A certificate that expired before the build is refused; a certificate renewed after the build is accepted. Expiry after the build and revocation are not detected.
- The build carries the project certificate list to the device. After you add, replace or remove a certificate, build and upload the program again.
- A board keeps the CA certificates of its last build until it is rebuilt, and it does not check revocation. If a broker's private key is compromised, the board keeps accepting that broker certificate until it is rebuilt with a CA that does not certify it. To retire such a CA, replace or remove that CA certificate in every project that names it, then rebuild and upload each board built from those projects.

#### When the build stops

A bare-metal build of a program that uses the MQTT blocks stops with a message in the console, naming MQTT and the board, when:

- **The board has no network interface.** The message says the board cannot run the MQTT blocks.
- **The board's network is off.** Turn it on in the board's **Network** settings and build again.
- **The program does not fit in the board's RAM.** The message gives the number of bytes over when the board's toolchain reports it; some toolchains do not, and the message then gives no number. Use fewer MQTT blocks, or a board with more memory.
- **The program leaves too little RAM free.** On a board with less than 128 KiB of RAM for program data, at least a quarter of that RAM, and at least 8 KiB (8,192 bytes), must stay free for the stack and heap. The message gives the bytes left free and the bytes needed. This check runs only when the build reports the board's RAM use.

On the classic ESP32 boards (ESP32 WROOM, ESP32 Generic, ESP32 WROVER, ESP32-DOIT DEVKIT V1, SEQUENT-ESP32-PI and the Industrial Shields ESP32 PLC family), the editor counts 124,580 bytes of RAM for program data, less than the build reports, so at least 31,145 bytes must stay free.

The ESP32-S2 is class S, although its RAM would place it higher: a program at the class M limits does not fit in it. Only the RAM overflow check applies to it. Its build reports more RAM than the board holds for program data, so a large MQTT program can build and still leave little RAM free.

> **Warning:** A build that passes these checks shows that the program fits in the board's memory. It does not prove how the program behaves when it runs.

#### Board results

A program at the class limits builds for these boards of the official packages:

| Board | Class | TLS |
|---|---|---|
| ESP32 WROOM | M | Yes, 1 TLS connection |
| ESP32 Generic, ESP32 WROVER, ESP32-DOIT DEVKIT V1, SEQUENT-ESP32-PI | M | Yes, 1 TLS connection |
| ESP32-S3, Arduino Nano ESP32 | L | Yes, 2 TLS connections, one handshake at a time |
| ESP32-C3, ESP32-C6-DevKitC-1 V1.2 | L | No |
| ESP32-S2 | S | No |
| ESP8266 NodeMCU, ESP8266 D1-mini | S | No |
| Arduino Giga, Nano 33 BLE, Arduino Opta, Portenta Machine Control H7 | L | No |
| Arduino Uno R4, Arduino Zero (both ports), Mkr Zero | S | No |
| AutomationDirect P1AM-200 | L | No |
| AutomationDirect P1AM-100 | S | No |
| Raspberry Pico, Pico 2, Pico 2 (RISCV), Pico W, Pico 2 W | L | No |
| Blackpill STM32-F411CE (all upload methods), NUCLEO STM32-F446ZET, WS3U-14Mx | M | No |
| Siemens LOGO! 8 | M | No |
| FX3U-14M / LE3U-14M, FX3U-24MR / DollaTek | S | No |

> **Note:** ESP32 WROOM, TLS included, is the only board verified on hardware. Every other board in the table is **supported, not verified on hardware**: it is checked by builds and automated tests.

These boards offer the MQTT blocks, but a program that uses them does not build:

- **Arduino Uno R4 WiFi.** Over Wi-Fi, the build stops with "MQTT: this board's network library waits when it closes a connection, so it cannot run the MQTT client". Over Ethernet, a program at the class S limits does not fit in its RAM, and the message gives no byte count; a smaller program may fit.
- **Arduino Edge Control.** Over Wi-Fi, the build stops with the same message as the Uno R4 WiFi.
- **Mkr WiFi, Nano 33 IoT and Nano RP2040 Connect.** The build fails inside the board's Wi-Fi library.
- **Industrial Shields ESP32 PLC family** (14, 19R, 21, 38R, 38AR, 42, 50RRA, 53ARR, 54ARA, 57AAR, 57R, 58). These boards are class M without TLS, but their network builds currently fail, with or without MQTT.
- **Arduino Uno, Arduino Nano, Arduino Mega, Nano Every and Bluepill STM32-F103CB.** A program at the class S limits does not fit in their RAM.
- **Boards with no network interface**, such as Arduino Leonardo, Arduino Micro, Arduino Due, Arduino Uno Q and SL-EDU. The build stops because the board has no network interface.

---

## Related pages

- [MQTT function blocks](function-blocks): inputs, outputs, error codes, and moving from the OpenPLC v3 blocks.
- [MQTT certificates](certificates): the project certificate list and how the broker is verified.
- [Library Manager](../../library-manager/overview)
