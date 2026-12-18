# MQTT Function Blocks

This page describes the four blocks of the **MQTT** library: their inputs, their outputs and the error codes they report. The same help text appears in the editor when you click a block in the **Library** panel.

For an overview and a first program, see [MQTT Client](README).

---

## MQTT_CLIENT

**MQTT_CLIENT** connects to an MQTT 3.1.1 broker while `ENABLE` is TRUE and keeps the connection that **MQTT_PUBLISH**, **MQTT_SUBSCRIBE** and **MQTT_UNSUBSCRIBE** use. It reads its configuration on the rising edge of `ENABLE`: to change the broker or any other setting, set `ENABLE` to FALSE and back to TRUE.

### Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `ENABLE` | BOOL | | Connects while TRUE and disconnects on its falling edge. |
| `BROKER` | STRING | | IP address or host name of the broker. Boards take an IPv4 address only. |
| `PORT` | UINT | 0 | Broker port; 0 means 8883 with TLS and 1883 without. |
| `CLIENT_ID` | STRING | | Client identifier; empty means one generated per device and per block instance. |
| `USERNAME` | STRING | | User name, empty for none. |
| `PASSWORD` | STRING | | Password, empty for none. A password needs a user name: a password with an empty `USERNAME` ends with error code 21. The debugger does not show it. |
| `TLS` | BOOL | TRUE | TRUE connects over TLS. |
| `CA_CERT` | STRING | | Name of the project certificate that verifies the broker. |
| `CLIENT_CERT` | STRING | | Name of the project certificate the client presents, empty for none. Runtime v4 only. |
| `CLIENT_KEY` | STRING | | Private key of the client certificate, as PEM text. Runtime v4 only. Up to 2,048 characters: a longer key is cut to 2,048 characters and fails the key check with error code 6, not 11. The debugger does not show it. |
| `KEEP_ALIVE` | TIME | T#30s | MQTT keep-alive interval. |
| `CONNECT_TIMEOUT` | TIME | T#10s | How long a connection attempt may take. |
| `WILL_TOPIC` | STRING | | Topic of the last-will message, empty for none. |
| `WILL_PAYLOAD` | STRING | | Payload of the last-will message. |
| `WILL_QOS` | USINT | 0 | QoS of the last-will message, 0 or 1. |
| `WILL_RETAIN` | BOOL | FALSE | The broker retains the last-will message. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `CONNECTED` | BOOL | TRUE while connected to the broker. |
| `BUSY` | BOOL | TRUE while a connection attempt runs, the first one or a retry. On Runtime v4 it is also TRUE for a single call that finds the runtime working on the connection, with `CONNECTED` unchanged; a change of `ENABLE` is then applied on a later call. Use `CONNECTED`, not `NOT BUSY`, to tell that the client is connected. |
| `ERROR` | BOOL | TRUE while the last failure stands, until the client connects or is disabled. |
| `ERROR_ID` | DINT | Error code of the last failure, 0 when there is none. |
| `CONNECTION` | MQTT_CONNECTION | The handle the other three blocks take on their `CLIENT` input. It holds no connection before the first connect and after a disable. |

> **Warning:** `TLS` defaults to TRUE. Set it to FALSE only on purpose, for a broker that does not offer TLS. Certificate checking on a TLS connection cannot be turned off. With `TLS` FALSE the user name, the password and every payload travel in clear text, so use plaintext MQTT only on an isolated network.

> **Warning:** `PASSWORD` and `CLIENT_KEY` written in the program travel with the project, with the upload to the device and, when the AI assistant is on, with the code context sent to the AI service. Deleting them from the project does not withdraw them: rotate a saved credential on the broker. The debugger shows neither `PASSWORD` nor `CLIENT_KEY`.

---

## MQTT_PUBLISH

**MQTT_PUBLISH** sends one message through `CLIENT` on a rising edge of `EXECUTE` while `BUSY` is FALSE.

| Input | Type | Default | Description |
|---|---|---|---|
| `CLIENT` | MQTT_CONNECTION | | The `CONNECTION` output of the **MQTT_CLIENT** whose connection the block uses. Left unbound, the block reports error code 10 (not connected). |
| `EXECUTE` | BOOL | | Publishes on its rising edge while `BUSY` is FALSE. |
| `TOPIC` | STRING | | Topic name, without wildcards. |
| `PAYLOAD` | STRING | | Message body. |
| `QOS` | USINT | 0 | QoS, 0 or 1. |
| `RETAIN_FLAG` | BOOL | FALSE | The broker retains the message. |

| Output | Type | Description |
|---|---|---|
| `DONE` | BOOL | TRUE when the job ended without error. |
| `BUSY` | BOOL | TRUE while the job runs. |
| `ERROR` | BOOL | TRUE when the last request failed. |
| `ERROR_ID` | DINT | Error code of the failure, 0 when there is none. |

`DONE` or `ERROR` is set when the job ends and stays set while `EXECUTE` stays TRUE, for at least one call. A QoS 1 message the broker does not acknowledge within 10 seconds ends with error code 15. A publish while the client is not connected ends at once with error code 10; it is not sent later.

A rising edge of `EXECUTE` while `BUSY` is TRUE is ignored: nothing is sent and no error is set. Wait for `DONE` or `ERROR` before the next rising edge.

### Jobs in flight

Each connection holds a limited number of publish and unsubscribe requests that have started and not yet ended: 32 on Runtime v4 and 4 on microcontroller boards. A finished request no longer counts. One more publish or unsubscribe while the limit is reached ends at once with error code 13 (limit reached). Subscriptions do not count against this limit; they have their own limit per connection (see [Targets and limits](README#targets-and-limits)).

---

## MQTT_SUBSCRIBE

**MQTT_SUBSCRIBE** subscribes through `CLIENT` on a rising edge of `EXECUTE`, then hands over one received message per call, with `RECEIVED` TRUE for that call only.

| Input | Type | Default | Description |
|---|---|---|---|
| `CLIENT` | MQTT_CONNECTION | | The `CONNECTION` output of the **MQTT_CLIENT** whose connection the block uses. Left unbound, the block reports error code 10. |
| `EXECUTE` | BOOL | | Subscribes on its rising edge when the block holds no subscription. |
| `TOPIC_FILTER` | STRING | | Topic filter; the wildcards `+` (one level) and `#` (all remaining levels) are allowed. |
| `QOS` | USINT | 0 | Highest QoS requested, 0 or 1. |

| Output | Type | Description |
|---|---|---|
| `SUBSCRIBED` | BOOL | TRUE while the broker holds the subscription. |
| `RECEIVED` | BOOL | TRUE for the call that hands over a message. |
| `TOPIC` | STRING | Topic the message was published to. |
| `PAYLOAD` | STRING | Payload of the message. |
| `LOST_COUNT` | UDINT | Messages dropped because the receive queue was full. |
| `ERROR` | BOOL | TRUE on the call that reports a failure. |
| `ERROR_ID` | DINT | Error code of the failure, 0 when there is none. |

How a subscription lives:

- Each block instance holds one subscription, with its own queue of received messages. A rising edge of `EXECUTE` while the instance holds a subscription is ignored.
- The subscription ends with code 14 (refused), 15 (acknowledgement timeout), 19 (connection lost) or 21 (invalid input). `ERROR` and `ERROR_ID` keep that code until the next rising edge subscribes again.
- After a lost connection, the client restores the subscription on its own when it reconnects.
- To change `TOPIC_FILTER`, set the client's `ENABLE` to FALSE and back to TRUE, then give `EXECUTE` a new rising edge. Wiring `EXECUTE` to the client's `CONNECTED` output does this on each connection.
- When the queue is full, a new message is acknowledged to the broker, dropped and counted in `LOST_COUNT`, and the call reports error code 12. A received topic or payload over the target's limit is reported with error code 11 on the next call. Both clear on the following call.

> **Warning:** A received `PAYLOAD` is untrusted input: check it before your program acts on it. Broker authentication, access control lists and TLS decide who may publish to the topic.

> **Tip:** Read the queue on every scan. Each call hands over at most one message, so a program that calls the block once per scan reads one message per scan.

---

## MQTT_UNSUBSCRIBE

**MQTT_UNSUBSCRIBE** drops a subscription of `CLIENT` on a rising edge of `EXECUTE` while `BUSY` is FALSE. The broker then stops sending the messages of that filter.

| Input | Type | Default | Description |
|---|---|---|---|
| `CLIENT` | MQTT_CONNECTION | | The `CONNECTION` output of the **MQTT_CLIENT** whose connection the block uses. |
| `EXECUTE` | BOOL | | Unsubscribes on its rising edge while `BUSY` is FALSE. |
| `TOPIC_FILTER` | STRING | | The topic filter to drop, exactly as it was subscribed. |

Its outputs are the same as those of **MQTT_PUBLISH**: `DONE`, `BUSY`, `ERROR` and `ERROR_ID`.

As with **MQTT_PUBLISH**, a rising edge of `EXECUTE` while `BUSY` is TRUE is ignored, with nothing sent and no error set, so wait for `DONE` or `ERROR` before the next rising edge. An unsubscribe counts against the [jobs in flight](#jobs-in-flight) of its connection.

---

## Text lengths

Every STRING input and output has a fixed length set by the target (see [Targets and limits](README#targets-and-limits)). A value over the target's limit is refused with error code 11, never cut and sent. `CLIENT_KEY` is the exception: on Runtime v4 a key over 2,048 characters is cut and fails the key check with error code 6 (see [MQTT_CLIENT](#inputs)).

> **Warning:** Assigning a block output, such as `PAYLOAD`, to a shorter STRING variable of your program cuts the text, as IEC 61131-3 assignment does. Declare your variables long enough for the messages you expect.

---

## Error codes

`ERROR_ID` holds the same codes on every target.

| Code | Meaning | Reported by |
|---|---|---|
| 1 | Name resolution failed | MQTT_CLIENT |
| 2 | Broker unreachable | MQTT_CLIENT |
| 3 | Authentication refused (user name or password) | MQTT_CLIENT |
| 4 | Certificate invalid | MQTT_CLIENT |
| 5 | Certificate name unknown: `CA_CERT` or `CLIENT_CERT` names no certificate of the project list | MQTT_CLIENT |
| 6 | Client key does not match the client certificate, also for a key over 2,048 characters on Runtime v4 | MQTT_CLIENT |
| 7 | A client certificate requires TLS | MQTT_CLIENT |
| 8 | TLS handshake failed | MQTT_CLIENT |
| 9 | Host name not supported (boards take an IPv4 address) | MQTT_CLIENT |
| 10 | Not connected | MQTT_PUBLISH, MQTT_SUBSCRIBE, MQTT_UNSUBSCRIBE |
| 11 | Too long | All blocks |
| 12 | Queue overflow | MQTT_SUBSCRIBE |
| 13 | Connection, subscription or jobs-in-flight limit reached | All blocks |
| 14 | Subscription refused by the broker | MQTT_SUBSCRIBE |
| 15 | Acknowledgement timeout | MQTT_PUBLISH, MQTT_SUBSCRIBE, MQTT_UNSUBSCRIBE |
| 16 | Protocol violation by the broker | MQTT_CLIENT |
| 17 | Not supported on this target | All blocks |
| 18 | Not available in the simulator | All blocks |
| 19 | Connection lost | All blocks |
| 20 | Connection refused by the broker | MQTT_CLIENT |
| 21 | Invalid input: empty broker or topic, QoS above 1, wildcard in a publish topic, malformed filter, or a password without a user name | All blocks |

Broker, network and certificate failures never stop the PLC. They show only on the block outputs and in the runtime log, and passwords and private keys never appear in either.

---

## Moving from the OpenPLC v3 MQTT blocks

The OpenPLC v3 blocks are not provided, so a program written for them does not build. Replace each one as follows:

| OpenPLC v3 block | Replacement |
|---|---|
| MQTT_CONNECT | **MQTT_CLIENT** with `ENABLE` TRUE. Set `TLS := FALSE` if the broker does not offer TLS. |
| MQTT_CONNECT_AUTH | **MQTT_CLIENT** with `USERNAME` and `PASSWORD`. |
| MQTT_SEND | **MQTT_PUBLISH**, with `CLIENT := client1.CONNECTION`. |
| MQTT_RECEIVE | **MQTT_SUBSCRIBE**: read `RECEIVED`, `TOPIC` and `PAYLOAD` on each call. |
| MQTT_SUBSCRIBE | The new **MQTT_SUBSCRIBE**, which takes the connection on `CLIENT` and also hands over the messages. |
| MQTT_UNSUBSCRIBE | The new **MQTT_UNSUBSCRIBE**, which takes the connection on `CLIENT`. |
| MQTT_DISCONNECT | Set `ENABLE` of **MQTT_CLIENT** to FALSE. |
