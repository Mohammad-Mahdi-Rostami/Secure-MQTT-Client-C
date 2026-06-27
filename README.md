# Secure MQTT Pub/Sub Client in C

This repository contains a lightweight, secure MQTT publisher and subscriber written in standard C. I built this project to get hands-on experience with low-level network communication and to practically implement TLS encryption for IoT messaging.

Instead of relying on the default, unencrypted MQTT communication (port 1883), this project enforces secure data transmission over port 8883 using the Eclipse Paho library and OpenSSL.

## What's Inside
* `publisher.c`: A client that securely connects to the broker, encrypts a payload (simulated sensor data), and publishes it to a specific topic.
* `subscriber.c`: A listener that authenticates the broker's identity, maintains a persistent encrypted connection, and receives messages in real-time.

## Tech Stack
* **Language:** C
* **Library:** Eclipse Paho MQTT C Client (`paho-mqtt3cs`)
* **Security:** OpenSSL (TLS v1.3 cipher suites)
* **Environment:** Compiled and tested using GCC on MSYS2 (UCRT64)

## Note on Security Certificates
For obvious security reasons, I have excluded the certificate files (`ca.crt`, `server.crt`, `server.key`) from this repository. To run this project on your local machine, you will need to act as your own local Certificate Authority (CA) and generate these files using OpenSSL. 

Once generated, update the `ssl_opts.trustStore` path in both `.c` files to point to your local `ca.crt` file, and configure your Mosquitto broker's `.conf` file to listen on port 8883.

## How to Compile
If you have the dependencies installed (Paho and OpenSSL), you can compile the code using:

```bash
gcc publisher.c -o publisher.exe -lpaho-mqtt3cs -lcrypto -lssl
gcc subscriber.c -o subscriber.exe -lpaho-mqtt3cs -lcrypto -lssl
