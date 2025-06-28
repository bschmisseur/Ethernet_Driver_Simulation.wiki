# RFD: Design and Implementation of a Simulated Ethernet Driver with Embedded Video Streaming

## 1. Overview

This RFD outlines the design and implementation of a simulated Ethernet communication system between a host and an embedded device using C++. The project is a software-only simulation that models Ethernet packet construction, parsing, transmission, and reception in a multi-threaded environment.

The simulation centers around a host device sending commands over Ethernet to a simulated embedded device. In response to a lighthearted suggestion from Dirk, the simulation also includes a more complex use case: the embedded device will simulate capturing a video which will then be compressed using the H.264 codec, and finally sent back to the host over simulated Ethernet.

Threading is used throughout the application to enhance the simulation of an asynchronous environment — mimicking real-world behavior in embedded systems where packet transmission, reception, and device actions occur independently. Both the host and device communicate using a shared, custom protocol that defines how Ethernet frames are structured, validated, and processed.

---

## 2. Goals and Limitations

### Goals

- Simulate Ethernet communication between a host (user interface) and a virtual embedded device.
- Simulate the embedded device capturing video, compressing it using H.264, and transmitting it back to the host.
- Recreate an asynchronous environment using threads to simulate real-world, parallel communication.

### Limitations

- No actual network I/O is performed; communication is entirely simulated in memory.
- The custom protocol does not conform to any standard (e.g., TCP/IP, UDP, HTTP).
- Instead of standard IP addressing, the simulation uses the memory location of internal buffers to represent source and destination addresses.
- No real embedded hardware is used in this simulation.

---

## 3. Design Overview

### High-Level System Design

The system is composed of three primary components:

- **Host:** Accepts user input and initiates communication by constructing Ethernet frames and sending them through the driver.
- **Ethernet Driver:** Acts as a bridge between the host and the device, simulating network transmission. It routes Ethernet frames between parties using shared queues.
- **Device:** Simulates an embedded device. It receives frames from the host, processes them via the protocol, and sends responses or data (e.g., compressed video).

Additional helper components include:

- **Ethernet Frame:** Encapsulates frame construction, header management, and validation.
- **Protocol Handler:** Parses commands, interprets frame contents, and generates appropriate responses or errors.

> [!IMPORTANT]  
> INSERT PICTURE

---

## 4. Detailed Component Design

### Class Diagram

> [!IMPORTANT]  
> INSERT PICTURE

### Ethernet Frame Structure

Each Ethernet frame includes the following structure:

- **Destination Address**
- **Source Address**
- **EtherType (Type field)**
- **Delimiter**
- **Payload (Data)**

The delimiter is used to identify where the header ends and the payload begins. The protocol relies on correctly placed delimiters to parse frames accurately.

> [!IMPORTANT]  
> INSERT PICTURE

### Sequence Diagram

> [!IMPORTANT]  
> INSERT PICTURE

---

## 5. Error Handling

Robust error handling is an essential part of the simulation. The following checks are implemented:

- Ensure that incoming packets are not malformed.
- Validate that the header (including delimiter and type) conforms to protocol expectations.
- Introduce tests where frames are purposely malformed:
  - Frames with excessive bytes in the header to test incorrect delimiter placement.
  - Frames with incorrect type fields to ensure type-based validation triggers error responses.

The protocol handler will generate error responses as Ethernet frames containing an appropriate error code when such conditions are detected.

---

## 6. Testing Strategy

The simulation will be verified using manual regression testing, with the following test cases serving as acceptance criteria:

1. **Handshake Test:** Sending a handshake packet from host to device should result in a valid confirmation response.
2. **Malformed Packet Test:** A malformed frame sent to the device should cause the device to respond with an error frame indicating a protocol violation.
3. **Header Type Error Test:** Sending a frame with an incorrect header type should also result in an error frame.
4. **Video Streaming Test:** A host request for video capture will cause the device to simulate video capture, compress the video using H.264, break it into frames, and send them to the host. The host should parse the incoming frames, decompress the video stream, and display the result.

---

## 7. Application Use Instructions

The application is built and managed using a Makefile. The Makefile supports conditional logic to work on both Windows and Linux platforms. All commands should be run from the root directory of the repository.

### Available Makefile Targets:

- `make all` — Builds the entire application.
- `make run` — Runs the simulation executable.
- `make release` — Creates a release directory and copies the final binary there.

This setup ensures a consistent and portable development experience across environments.

---

## 8. Future Considerations

Several potential enhancements were identified during development but left out due to time constraints or scope:

- **CRC Checksum:** Adding CRC-based integrity checks to frame headers would improve error detection and validation.
- **Larger Video Support:** Buffer sizes could be increased to support streaming of longer or higher-resolution video clips.
- **Real Addressing:** Replace simulated memory-location-based addressing with actual IP-like addressing for more realistic simulation.
- **Hardware Integration:** A future iteration could involve deploying the simulation to an actual embedded system and using real Ethernet hardware for communication.

---
