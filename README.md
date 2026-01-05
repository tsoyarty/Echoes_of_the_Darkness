# Echoes of the Darkness - MQTT C&C Bot

This project implements a covert Command & Control (C&C) channel over MQTT for the "Echoes of the Darkness" CTF challenge (Stage 7).

## 1. Requirements
The project requires **Python 3** and the following external libraries:
* `paho-mqtt` (for MQTT communication)
* `cryptography` (for AES payload encryption)

To install the dependencies, run:
```bash
pip install -r requirements.txt
```

## 2. How to Run

### Part A: The Bot ("Infected Machine")
The bot is designed to run inside the victim environment (e.g., the provided CTF Docker container via SSH).

1.  **Deploy:** Transfer `bot.py` and `requirements.txt` to the target machine (e.g., `147.32.80.40`).
2.  **Install:** Run `pip install -r requirements.txt` on the target.
3.  **Execute:**
    ```bash
    python bot.py
    ```
    *Note: The bot runs silently. It connects to the public broker `147.32.82.209` and subscribes to the `sensors` topic, waiting for hidden commands.*

### Part B: The Controller
The controller runs on your local machine (or attacker machine) to issue commands.

1.  **Setup:** Ensure you have the requirements installed locally.
2.  **Execute:**
    ```bash
    python controller.py
    ```
3.  **Usage:** When the prompt `Command >` appears, type one of the supported commands:
    * `PING` : Check if bot is online and get user info.
    * `W` : List currently logged-in users.
    * `LS <dir>` : List contents of a directory (e.g., `LS /tmp`).
    * `ID` : Get the current user ID.
    * `EXEC <bin>` : Execute a specific binary (e.g., `EXEC /usr/bin/ps`).
    * `COPY <file>` : Exfiltrate a file from the bot to your machine.

## 3. Custom C&C Protocol Description
This malware uses a **Steganographic MQTT Protocol** to hide C&C traffic within a public, shared topic.

### A. Communication Channel
* **Protocol:** MQTT
* **Broker:** `147.32.82.209` (Public Institute Broker)
* **Port:** `1883`
* **Topic:** `sensors` (A shared topic with high traffic volume)

### B. Stealth & Obfuscation Strategy
To satisfy the "hidden" requirement, the bot and controller do not use standard command structures. Instead, they mimic IoT sensor devices.

1.  **Traffic Camouflage:** Every message sent (Command or Response) is formatted as a valid JSON object resembling a temperature or humidity sensor reading.
    * *Example:* `{"sensor_id": "temp_55", "type": "temperature", "value": 24.5, ...}`
2.  **Payload Embedding:** The actual C&C data is encrypted and hidden inside the `calibration_token` field of the JSON. To an observer, this looks like a standard opaque configuration string.

### C. Encryption & Security
* **Algorithm:** AES-128 (Fernet) in CBC mode.
* **Key Management:** A pre-shared symmetric key (`FIXED_KEY`) is hardcoded in both the bot and controller.
* **Traffic Filtering:**
    * The bot subscribes to `sensors` and attempts to decrypt the `calibration_token` of **every** message it sees.
    * If decryption fails (meaning the message is from a real sensor or a different user), the bot raises an exception and silently ignores the message.
    * This ensures the bot only responds to commands signed with the correct key, preventing accidental interaction with other users on the shared topic.
