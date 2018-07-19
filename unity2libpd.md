# Communicating from Unity to libpd

There are 2 main ways of communicating with a Pure Data patch from Unity: using Pure Data **`receive`** objects, and using MIDI objects. With **`receive`** objects, you can send a variety of different signals to any named **`receive`** object in your patch. With MIDI, you can use the functions below to send MIDI signals to any relevant **`notein`**, **`ctlin`**, etc. objects in your patch.

In most cases, **`receive`** objects provide more flexibility, but MIDI may prove useful if you're integrating your work with existing musical applications/patches.

## LibPdInstance Member Functions

Communicating with Receive Objects:
- **`void `[`SendBang`](#void-sendbangstring-receiver)`(string receiver)`**
- **`void `[`SendFloat`](#void-sendfloatstring-receiver-float-val)`(string receiver, float val)`**
- **`void `[`SendSymbol`](#void-sendsymbolstring-receiver-string-symbol)`(string receiver, string symbol)`**
- **`void `[`SendList`](#void-sendliststring-receiver-params-object-args)`(string receiver, params object[] args)`**
- **`void `[`SendMessage`](#void-sendmessagestring-receiver-string-symbol-params-object-args)`(string receiver, string symbol, params object[] args)`**

Communicating with MIDI Objects:
- **`void `[`SendMidiNoteOn`](#void-sendmidinoteonint-channel-int-pitch-int-velocity)`(int channel, int pitch, int velocity)`**

***

### **`void SendBang(string receiver)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|receiver        |**`string`**    |Name of the **`receive`** object to send to.                                    |

Send a **`bang`** to the named **`receive`** object.

***

### **`void SendFloat(string receiver, float val)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|receiver        |**`string`**    |Name of the **`receive`** object to send to.                                    |
|val             |**`float`**     |The float value to send.                                                        |

Send a float value to the named **`receive`** object.

***

### **`void SendSymbol(string receiver, string symbol)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|receiver        |**`string`**    |Name of the **`receive`** object to send to.                                    |
|symbol          |**`string`**    |The symbol (string) to send.                                                    |

Send a symbol (string) to the named **`receive`** object.

***

### **`void SendList(string receiver, params object[] args)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|receiver        |**`string`**    |Name of the **`receive`** object to send to.                                    |
|args            |**`object[]`**  |Array of values to send (can be any combination of floats and strings).         |

Send a list of values to the named **`receive`** object.

***

### **`void SendMessage(string receiver, string symbol, params object[] args)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|receiver        |**`string`**    |Name of the **`receive`** object to send to.                                    |
|symbol          |**`string`**    |The message keyword to send.                                                    |
|args            |**`object[]`**  |Array of values to send (can be any combination of floats and strings).         |

Send a Pure Data message to the named **`receive`** object (a message is something similar to the **`;pd dsp 1`** construct you see in some patches; in that case **`pd`** would be the receiver, **`dsp`** the symbol, and it would have a single argument of **`1`**).

***
***

### **`void SendMidiNoteOn(int channel, int pitch, int velocity)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |The MIDI channel to send to (libpd expects channels in the range 0-15).         |
|pitch           |**`int`**       |The MIDI note number (0-127).                                                   |
|velocity        |**`int`**       |The velocity of the note (0-127). Sending a 0 will be interpreted as a note off.|

Send a MIDI Note On/Off message.