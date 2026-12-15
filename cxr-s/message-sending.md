# Message Sending

> **SDK v1.1+ note:** `CXRServiceBridge` now requires a `Context` argument in its constructor (`CXRServiceBridge(context)`, shown below), replacing the no-argument constructor from SDK v1.0. The Caps-only `sendMessage(String, Caps)` in §1 is unchanged from v1.0 through the current v1.13. The binary overload in §2 is unchanged through v1.5 but gained a trailing `int` parameter in v1.6 (see the note in §2) — see [release-notes.md](release-notes.md) for the full binary-diff changelog.

The CXR-S SDK provides two message-sending methods, allowing glasses-side applications to send data to connected mobile devices:

Basic Message Sending: Sending structured data (in Caps format)
Binary Message Sending: Sending structured data + binary content

## 1. Basic Message Sending

### 1.1 Interface Definition

```kotlin
int sendMessage(String name, Caps args);
```

Parameter Descriptions:

name: Message name (must be agreed upon with the mobile end)
args: Structured message parameters (Caps object)
Return Values:

0: Sending successful
-1: Parameter error
-3: Internal error

### 1.2 Example Code

```kotlin
// Assuming CXRServiceBridge is initialized and available
val cxrServiceBridge = CXRServiceBridge(context)
 
fun sendExampleMessage() {
    // 1. Create a Caps object and populate it with data
    val args = Caps()
    args.write("send_message")  // Write a string message
    args.writeUInt32(5)        // Write an unsigned 32-bit integer parameter (example value)
 
    // 2. Call sendMessage to send the message (simplified interface)
    val result = cxrServiceBridge.sendMessage(
        "message_channel",  // Message channel name (defined according to the actual protocol)
        args                // Parameter object
    )
 
    // 3. Handle the sending result
    if (result == 0) {
        Log.d("send_message", "Send message successful")
    } else {
        Log.d("send_message", "Send message error: $result")
    }
}
```

## 2. Binary Message Sending

### 2.1 Interface Definition

```kotlin
int sendMessage(String name, Caps args, byte[] data, int offset, int size);
```

Parameter Descriptions:

name: Message name (must be agreed upon with the mobile end)
args: Structured message parameters (Caps object)
data: Binary data array
offset: Starting offset of the data
size: Length of the data to be sent

> **SDK v1.6+ note (reverse engineered, `cxr-service-bridge` 1.6–1.13; no official documentation):** the signature above is the v1.0–v1.5 form. From v1.6 the class declares `public native int sendMessage(String, Caps, byte[], int, int, int)` — one more trailing `int` after `size` — and the convenience overload `sendMessage(String, Caps, byte[])` (not covered in this document) became `sendMessage(String, Caps, byte[], int)`. The meaning of the added `int` is not documented by Rokid and could not be recovered from the artifact, so it is not described here and the example in §2.2 is left in its v1.0–v1.5 form; it will not compile unchanged against v1.6+. Details are in [release-notes.md](release-notes.md).

Return Values:

0: Sending successful
-1: Parameter error
-3: Internal error

### 2.2 Example Code

```kotlin
// Assuming CXRServiceBridge is initialized and available
val cxrServiceBridge = CXRServiceBridge(context)
 
fun sendExampleMessage() {
    // 1. Create a Caps object and populate it with data
    val args = Caps()
    args.write("send_message")  // Write a string message
    args.writeUInt32(5)        // Write an unsigned 32-bit integer parameter (example value)
 
    // 2. Prepare binary data to be sent (example: empty data)
    val data = byteArrayOf()  // Replace with the data to be sent in actual scenarios
    val offset = 0            // Data offset
    val size = data.size      // Data size
     
    // 3. Call sendMessage to send the data
    val result = cxrServiceBridge.sendMessage(
        "message_channel",  // Message channel name (defined according to the actual protocol)
        args,               // Parameter object
        data,               // Binary data
        offset,             // Starting offset of the data
        size                // Data length
    )
     
    // 4. Handle the sending result
    if (result == 0) { 
        Log.d("send_message", "Send message successful")
    } else {
        Log.d("send_message", "Send message error: $result")
    }
}
```
