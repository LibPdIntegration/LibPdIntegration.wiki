# Communicating from Unity to libpd

There are 2 main ways of communicating with a Pure Data patch from Unity: using Pure Data **`receive`** objects, and using MIDI objects. With **`receive`** objects, you can send a variety of different signals to any named **`receive`** object in your patch. With MIDI, you can use the functions below to send MIDI signals to any relevant **`notein`**, **`ctlin`**, etc. objects in your patch.

In most cases, **`receive`** objects provide more flexibility, but MIDI may prove useful if you're integrating your work with existing musical applications/patches.

## LibPdInstance Member Functions

Communicating with Receive Objects:
- **`void `[`SendBang`](#void-sendbangstring-receiver)`(string receiver)`**
- **`void `[`SendFloat`](#void-sendfloatstring-receiver-float-value)`(string receiver, float value)`**
- **`void `[`SendSymbol`](#void-sendsymbolstring-receiver-string-symbol)`(string receiver, string symbol)`**
- **`void `[`SendList`](#void-sendliststring-receiver-params-object-args)`(string receiver, params object[] args)`**
- **`void `[`SendMessage`](#void-sendmessagestring-receiver-string-symbol-params-object-args)`(string receiver, string symbol, params object[] args)`**

Communicating with MIDI Objects:
- **`void `[`SendMidiNoteOn`](#void-sendmidinoteonint-channel-int-pitch-int-velocity)`(int channel, int pitch, int velocity)`**
- **`void `[`SendMidiCc`](#void-sendmidiccint-channel-int-controller-int-value)`(int channel, int controller, int value)`**
- **`void `[`SendMidiProgramChange`](#void-sendmidiprogramchangeint-channel-int-value)`(int channel, int value)`**
- **`void `[`SendMidiPitchBend`](#void-sendmidipitchbendint-channel-int-value)`(int channel, int value)`**
- **`void `[`SendMidiAftertouch`](#void-sendmidiaftertouchint-channel-int-value)`(int channel, int value)`**
- **`void `[`SendMidiPolyAftertouch`](#void-sendmidipolyaftertouchint-channel-int-pitch-int-value)`(int channel, int pitch, int value)`**
- **`void `[`SendMidiByte`](#void-sendmidibyteint-port-int-value)`(int port, int value)`**
- **`void `[`SendMidiSysex`](#void-sendmidisysexint-port-int-value)`(int port, int value)`**
- **`void `[`SendMidiSysRealtime`](#void-sendmidisysrealtimeint-port-int-value)`(int port, int value)`**

***

### **`void SendBang(string receiver)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|receiver        |**`string`**    |Name of the **`receive`** object to send to.                                    |

Send a **`bang`** to the named **`receive`** object.

***

### **`void SendFloat(string receiver, float value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|receiver        |**`string`**    |Name of the **`receive`** object to send to.                                    |
|value           |**`float`**     |The float value to send.                                                        |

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
|channel         |**`int`**       |The MIDI channel to send to (libpd expects channels in the range 0 - 15).       |
|pitch           |**`int`**       |The MIDI note number (0 - 127).                                                 |
|velocity        |**`int`**       |The velocity of the note (0 - 127). Sending a 0 will be interpreted as a note off.|

Send a MIDI Note On/Off message. This will be received by **`notein`** and **`midiin`** objects.

***

### **`void SendMidiCc(int channel, int controller, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |The MIDI channel to send to (libpd expects channels in the range 0 - 15).       |
|controller      |**`int`**       |The MIDI controller number (0 - 127).                                           |
|value           |**`int`**       |The MIDI controller value (0 - 127).                                            |

Send a MIDI Control Change message. This will be received by **`ctlin`** and **`midiin`** objects.

***

### **`void SendMidiProgramChange(int channel, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |The MIDI channel to send to (libpd expects channels in the range 0 - 15).       |
|value           |**`int`**       |The MIDI program to change to (0 - 127).                                        |

Send a MIDI Program Change message. This will be received by **`pgmin`** and **`midiin`** objects.

***

### **`void SendMidiPitchBend(int channel, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |The MIDI channel to send to (libpd expects channels in the range 0 - 15).       |
|value           |**`int`**       |The MIDI bend value to send (range: -8196 - +8196).                             |

Send a MIDI Pitch Bend message. This will be received by **`bendin`** and **`midiin`** objects.

***

### **`void SendMidiAftertouch(int channel, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |The MIDI channel to send to (libpd expects channels in the range 0 - 15).       |
|value           |**`int`**       |The MIDI aftertouch value to send (0 - 127).                                    |

Send a MIDI Aftertouch message. This will be received by **`touchin`** and **`midiin`** objects.

***

### **`void SendMidiPolyAftertouch(int channel, int pitch, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |The MIDI channel to send to (libpd expects channels in the range 0 - 15).       |
|pitch           |**`int`**       |The MIDI note number (0 - 127).                                                 |
|value           |**`int`**       |The MIDI aftertouch value to send (0 - 127).                                    |

Send a polyphonic MIDI Aftertouch message, directed at the passed in note number. This will be received by **`polytouchin`** and **`midiin`** objects.

***

### **`void SendMidiByte(int port, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|port            |**`int`**       |The Pure Data MIDI port to send to.                                             |
|value           |**`int`**       |The MIDI byte to send.                                                          |

Send a single MIDI byte. This will be received by **`midiin`** objects.

***

### **`void SendMidiSysex(int port, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|port            |**`int`**       |The Pure Data MIDI port to send to.                                             |
|value           |**`int`**       |The MIDI sysex byte to send.                                                    |

Send a single MIDI sysex byte. This will be received by **`sysexin`** and **`midiin`** objects.

***

### **`void SendMidiSysRealtime(int port, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|port            |**`int`**       |The Pure Data MIDI port to send to.                                             |
|value           |**`int`**       |The MIDI sysrealtime byte to send.                                              |

Send a single MIDI sysrealtime byte. This will be received by **`midirealtimein`** objects.