# Communicating from libpd to Unity

- [Summary](#summary)
- [LibPdInstance Member Functions](#libpdinstance-member-functions)
- [Events](#events)
- [Delegates](#delegates)

## Summary
As with communication in the opposite direction, you can either receive signals from Pure Data via named **`send`** objects, or MIDI objects. That said, communicating from a Pure Data patch to Unity is a little more involved than communication in the other direction. It requires the following steps:

**Initialisation:**
1. Bind to the named **`send`** object in the patch (not necessary if you're only interested in MIDI).
2. Declare a function that matches the signature of the delegate for the specific type of signal you want to receive (bang, float, etc.).
3. Attach that function to its associated C# Event.

**Cleanup:**
1. Detach the previous function from its associated C# Event.
2. UnBind from the named **`send`** object in the patch (not necessary if you're only interested in MIDI).

[Bind()](#void-bindstring-symbol) and [UnBind()](#void-unbindstring-symbol) are libpd functions, and are required if you're using Pure Data **`send`** objects for communication. If you do not bind to a named **`send`** object, libpd will never make that data available outside of the patch itself.

LibPdIntegration implements C# [Events](#events) for every signal that libpd may send from a patch. In order to listen to those signals, LibPdIntegration provides a set of [Delegates](#delegates). After implementing a function based on the signature of one of these delegates, you can then attach it to its associated Event to be informed whenever libpd sends that particular signal.

A simplified example follows. This demonstrates a Unity Component that listens for bangs from a **`send`** object named _"BangTest"_ in the linked Pure Data patch.

```C#
class LibPd2UnityExample : public MonoBehaviour {
    //The Pure Data patch we will listen to.
    public LibPdInstance pdPatch;

    //Setup the Component to listen to the specified send object when the
    //Component is created.
    void Start() {
        //Bind to the named send object.
        pdPatch.Bind("BangTest");

        //Add our receive function (below) to LibPdInstance's Bang Event.
        LibPdInstance.Bang += BangReceive;
    }

    //Clean up after ourselves when the Component is destroyed.
    void OnApplicationQuit() {
        //Remove our receive function from LibPdInstance's Bang Event.
        LibPdInstance.Bang -= BangReceive;

        //Unbind from the named send object.
        pdPatch.UnBind("BangTest");
    }

    //Our receive function. Will be called whenever we receive a bang from the
    //"BangTest" send object in the PD patch. Note that this function matches
    //the LibPdBang delegate function signature.
    void BangReceive(string name) {
        //Note that BangReceive will actually get called for every send object
        //that we have Bind()-ed to which sends a bang. With more complicated
        //patches you will need to use the passed-in name string to determine
        //which object sent this bang.
        Debug.Log("Received a bang from: " + name);
    }
}
```

***

## LibPdInstance Member Functions

- **`void `[`Bind`](#void-bindstring-symbol)`(string symbol)`**
- **`void `[`UnBind`](#void-unbindstring-symbol)`(string symbol)`**

***

### **`void Bind(string symbol)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|symbol          |**`string`**    |Name of the **`send`** object to listen to.                                     |

Bind to the named **`send`** object in a Pure Data patch (necessary in order to listen to that object).

***

### **`void UnBind(string symbol)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|symbol          |**`string`**    |Name of the **`send`** object to stop listening to.                             |

Un-bind from a previously bound named **`send`** object.

***

## Events

**`send`** object Events:
- **`static event `[`LibPdInstance.Bang`](#static-event-libpdinstancebang)**
- **`static event `[`LibPdInstance.Float`](#static-event-libpdinstancefloat)**
- **`static event `[`LibPdInstance.Symbol`](#static-event-libpdinstancesymbol)**
- **`static event `[`LibPdInstance.List`](#static-event-libpdinstancelist)**
- **`static event `[`LibPdInstance.Message`](#static-event-libpdinstancemessage)**

MIDI object Events:
- **`static event `[`LibPdInstance.MidiNoteOn`](#static-event-libpdinstancemidinoteon)**
- **`static event `[`LibPdInstance.MidiControlChange`](#static-event-libpdinstancemidicontrolchange)**
- **`static event `[`LibPdInstance.MidiProgramChange`](#static-event-libpdinstancemidiprogramchange)**
- **`static event `[`LibPdInstance.MidiPitchBend`](#static-event-libpdinstancemidipitchbend)**
- **`static event `[`LibPdInstance.MidiAftertouch`](#static-event-libpdinstancemidiaftertouch)**
- **`static event `[`LibPdInstance.MidiPolyAftertouch`](#static-event-libpdinstancemidipolyaftertouch)**
- **`static event `[`LibPdInstance.MidiByte`](#static-event-libpdinstancemidibyte)**

***

### **`static event LibPdInstance.Bang`**
Event for listening to Pure Data bang signals from **`send`** objects. See the [LibPdBang](#delegate-void-libpdbangstring-sender) delegate.

***

### **`static event LibPdInstance.Float`**
Event for listening to Pure Data float signals **`send`** objects. See the [LibPdFloat](#delegate-void-libpdfloatstring-sender-float-value) delegate.

***

### **`static event LibPdInstance.Symbol`**
Event for listening to Pure Data symbol (string) signals **`send`** objects. See the [LibPdSymbol](#delegate-void-libpdsymbolstring-sender-string-value) delegate.

***

### **`static event LibPdInstance.List`**
Event for listening to Pure Data list signals **`send`** objects. See the [LibPdList](#delegate-void-libpdliststring-sender-object-args) delegate.

***

### **`static event LibPdInstance.Message`**
Event for listening to Pure Data messages **`send`** objects. See the [LibPdMessage](#delegate-void-libpdmessagestring-sender-string-symbol-object-args) delegate.

***
***

### **`static event LibPdInstance.MidiNoteOn`**
Event for listening to Pure Data MIDI Note On signals. Listens to the output of Pure Data's **`noteout`** object. See the [LibPdMidiNoteOn](#delegate-void-libpdmidinoteonint-channel-int-pitch-int-velocity) delegate.

***

### **`static event LibPdInstance.MidiControlChange`**
Event for listening to Pure Data MIDI CC signals. Listens to the output of Pure Data's **`ctlout`** object. See the [LibPdMidiControlChange](#delegate-void-libpdmidicontrolchangeint-channel-int-controller-int-value) delegate.

***

### **`static event LibPdInstance.MidiProgramChange`**
Event for listening to Pure Data MIDI Program Change signals. Listens to the output of Pure Data's **`pgmout`** object. See the [LibPdMidiProgramChange](#delegate-void-libpdmidiprogramchangeint-channel-int-program) delegate.

***

### **`static event LibPdInstance.MidiPitchBend`**
Event for listening to Pure Data MIDI Pitch Bend signals. Listens to the output of Pure Data's **`bendout`** object. See the [LibPdMidiPitchBend](#delegate-void-libpdmidipitchbendint-channel-int-value) delegate.

***

### **`static event LibPdInstance.MidiAftertouch`**
Event for listening to Pure Data MIDI Aftertouch signals. Listens to the output of Pure Data's **`touchout`** object. See the [LibPdMidiAftertouch](#delegate-void-libpdmidiaftertouchint-channel-int-value) delegate.

***

### **`static event LibPdInstance.MidiPolyAftertouch`**
Event for listening to polyphonic Pure Data MIDI Aftertouch signals. Listens to the output of Pure Data's **`polytouchout`** object. See the [LibPdMidiPolyAftertouch](#delegate-void-libpdmidipolyaftertouchint-channel-int-pitch-int-value) delegate.

***

### **`static event LibPdInstance.MidiByte`**
Event for listening to Pure Data MIDI Byte signals. Listens to the output of Pure Data's **`midiout`** object. See the [LibPdMidiByte](#delegate-void-libpdmidibyteint-port-int-value) delegate.

***

## Delegates

**`send`** object Delegates:
- **`delegate void `[`LibPdBang`](#delegate-void-libpdbangstring-sender)`(string sender)`**
- **`delegate void `[`LibPdFloat`](#delegate-void-libpdfloatstring-sender-float-value)`(string sender, float value)`**
- **`delegate void `[`LibPdSymbol`](#delegate-void-libpdsymbolstring-sender-string-value)`(string sender, string value)`**
- **`delegate void `[`LibPdList`](#delegate-void-libpdliststring-sender-object-args)`(string sender, object[] args)`**
- **`delegate void `[`LibPdMessage`](#delegate-void-libpdmessagestring-sender-string-symbol-object-args)`(string sender, string symbol, object[] args)`**

MIDI object Delegates:
- **`delegate void `[`LibPdMidiNoteOn`](#delegate-void-libpdmidinoteonint-channel-int-pitch-int-velocity)`(int channel, int pitch, int velocity)`**
- **`delegate void `[`LibPdMidiControlChange`](#delegate-void-libpdmidicontrolchangeint-channel-int-controller-int-value)`(int channel, int controller, int value)`**
- **`delegate void `[`LibPdMidiProgramChange`](#delegate-void-libpdmidiprogramchangeint-channel-int-program)`(int channel, int program)`**
- **`delegate void `[`LibPdMidiPitchBend`](#delegate-void-libpdmidipitchbendint-channel-int-value)`(int channel, int value)`**
- **`delegate void `[`LibPdMidiAftertouch`](#delegate-void-libpdmidiaftertouchint-channel-int-value)`(int channel, int value)`**
- **`delegate void `[`LibPdMidiPolyAftertouch`](#delegate-void-libpdmidipolyaftertouchint-channel-int-pitch-int-value)`(int channel, int pitch, int value)`**
- **`delegate void `[`LibPdMidiByte`](#delegate-void-libpdmidibyteint-port-int-value)`(int port, int value)`**

***

### **`delegate void LibPdBang(string sender)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this [Bang](#static-event-libpdinstancebang) Event.|

Delegate function signature for functions that listen to Pure Data bang signals sent from **`send`** objects. See the [Bang](#static-event-libpdinstancebang) Event.

***

### **`delegate void LibPdFloat(string sender, float value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this [Float](#static-event-libpdinstancefloat) Event.|
|value           |**`float`**     |Float value sent from the aforementioned **`send`** object.                     |

Delegate function signature for functions that listen to Pure Data float signals sent from **`send`** objects. See the [Float](#static-event-libpdinstancefloat) Event.

***

### **`delegate void LibPdSymbol(string sender, string value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this [Symbol](#static-event-libpdinstancesymbol) Event.|
|value           |**`string`**    |Symbol(string) value sent from the aforementioned **`send`** object.            |

Delegate function signature for functions that listen to Pure Data symbol(string) signals sent from **`send`** objects. See the [Symbol](#static-event-libpdinstancesymbol) Event.

***

### **`delegate void LibPdList(string sender, object[] args)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this [List](#static-event-libpdinstancelist) Event.|
|args            |**`object[]`**  |Array of values sent from the aforementioned **`send`** object. May be any combination of floats and strings.|

Delegate function signature for functions that listen to Pure Data list signals sent from **`send`** objects. See the [List](#static-event-libpdinstancelist) Event.

***

### **`delegate void LibPdMessage(string sender, string symbol, object[] args)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this [Message](#static-event-libpdinstancemessage) Event.|
|symbol          |**`string`**    |The message keyword sent by the aforementioned **`send`** object.               |
|args            |**`object[]`**  |Array of values sent from the aforementioned **`send`** object. May be any combination of floats and strings.|

Delegate function signature for functions that listen to Pure Data message signals sent from **`send`** objects. See the [Message](#static-event-libpdinstancemessage) Event.

***
***

### **`delegate void LibPdMidiNoteOn(int channel, int pitch, int velocity)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|pitch           |**`int`**       |MIDI note number (0 - 127).                                                     |
|velocity        |**`int`**       |Velocity of the note (0 - 127). Any Note Offs will appear as Note Ons with a velocity of 0.|

Delegate function signature for functions that listen to Pure Data MIDI Note On messages. See the [MidiNoteOn](#static-event-libpdinstancemidinoteon) Event.

***

### **`delegate void LibPdMidiControlChange(int channel, int controller, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|controller      |**`int`**       |MIDI controller number (0 - 127).                                               |
|value           |**`int`**       |MIDI controller value (0 - 127).                                                |

Delegate function signature for functions that listen to Pure Data MIDI CC messages. See the [MidiControlChange](#static-event-libpdinstancemidicontrolchange) Event.

***

### **`delegate void LibPdMidiProgramChange(int channel, int program)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|program         |**`int`**       |The MIDI program to change to (0 - 127).                                        |

Delegate function signature for functions that listen to Pure Data MIDI Program Change messages. See the [MidiProgramChange](#static-event-libpdinstancemidiprogramchange) Event.

***

### **`delegate void LibPdMidiPitchBend(int channel, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|value           |**`int`**       |MIDI pitch bend value (-8196 - +8196).                                          |

Delegate function signature for functions that listen to Pure Data MIDI Pitch Bend messages. See the [MidiPitchBend](#static-event-libpdinstancemidipitchbend) Event.

***

### **`delegate void LibPdMidiAftertouch(int channel, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|value           |**`int`**       |MIDI aftertouch value (0 - 127).                                                |

Delegate function signature for functions that listen to Pure Data MIDI Aftertouch messages. See the [MidiAftertouch](#static-event-libpdinstancemidiaftertouch) Event.

***

### **`delegate void LibPdMidiPolyAftertouch(int channel, int pitch int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|pitch           |**`int`**       |MIDI note to apply aftertouch to (0 - 127).                                     |
|value           |**`int`**       |MIDI aftertouch value (0 - 127).                                                |

Delegate function signature for functions that listen to polyphonic Pure Data MIDI Aftertouch messages. See the [MidiPolyAftertouch](#static-event-libpdinstancemidipolyaftertouch) Event.

***

### **`delegate void LibPdMidiByte(int port, int value)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|port            |**`int`**       |Pure Data MIDI port.                                                            |
|value           |**`int`**       |A single MIDI byte.                                                             |

Delegate function signature for functions that listen to Pure Data MIDI Byte messages. See the [MidiByte](#static-event-libpdinstancemidibyte) Event.