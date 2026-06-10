# ESP32 LoRa RYLR890 - Sender Node

This node acts as the **Sender** in a reliable LoRa communication pair. It is responsible for initiating messages, managing a retry queue, and awaiting acknowledgments (ACKs) from the receiver.

## Role: Sender Node
* **Address:** 100
* **Target Address:** 200
* **Responsibilities:**
    * Maintaining a `messageQueue` of up to 10 outbound packets.
    * Implementing a "Stop-and-Wait" protocol with an ACK handshake.
    * Retrying transmissions automatically upon timeout.
    * Providing visual feedback via a status LED.

## Communication Logic (Sender Side)
The sender does not simply "fire and forget." It follows a strict handshake:
1. **Send:** Transmits `MSG:[ID]:[Payload]`.
2. **Wait:** Enters `waitingForAck` state and starts an `ACK_TIMEOUT` timer (2.5s).
3. **Verify:** If an `ACK:[ID]` is received from the receiver, the message is removed from the queue.
4. **Retry:** If the timer expires before an ACK arrives, the sender increments `retryCount` and resends the message (up to 3 times).



## How to use
1. **Initiate:** Power on the node and open the Serial Monitor (115200 baud).
2. **Send:**
    * **Serial Input:** Type your message and hit Enter.
    * **Button Input:** Press the physical button on Pin 4 to trigger a default "Ping" message.
3. **Monitor:** Watch the serial output to see ` -> Packet transmitted` and confirm whether the `[ACK Received back successfully!]` message appears.

## Hardware Setup
| Component | Pin |
| :--- | :--- |
| LoRa RX | 16 |
| LoRa TX | 17 |
| Trigger Button | 4 (Internal Pull-up) |
| Status LED | 2 |
