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
    //"BangTest" send object in the PD patch.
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
- [**`static event LibPdInstance.Bang`**](#static-event-libpdinstancebang)
- [**`static event LibPdInstance.Float`**](#static-event-libpdinstancefloat)
- [**`static event LibPdInstance.Symbol`**](#static-event-libpdinstancesymbol)
- [**`static event LibPdInstance.List`**](#static-event-libpdinstancelist)
- [**`static event LibPdInstance.Message`**](#static-event-libpdinstancemessage)

MIDI object Events:
- [**`static event LibPdInstance.MidiNoteOn`**](#static-event-libpdinstancemidinoteon)
- [**`static event LibPdInstance.MidiControlChange`**](#static-event-libpdinstancemidicontrolchange)
- [**`static event LibPdInstance.MidiProgramChange`**](#static-event-libpdinstancemidiprogramchange)
- [**`static event LibPdInstance.MidiPitchBend`**](#static-event-libpdinstancemidipitchbend)
- [**`static event LibPdInstance.MidiAftertouch`**](#static-event-libpdinstancemidiaftertouch)
- [**`static event LibPdInstance.MidiPolyAftertouch`**](#static-event-libpdinstancemidipolyaftertouch)
- [**`static event LibPdInstance.MidiByte`**](#static-event-libpdinstancemidibyte)

***

### **`static event LibPdInstance.Bang`**
Event for listening to Pure Data bang signals from **`send`** objects. See the [LibPdBang](#void-libpdbangstring-receiver) delegate.

***

### **`static event LibPdInstance.Float`**
Event for listening to Pure Data float signals **`send`** objects. See the [LibPdFloat](#void-libpdfloatstring-receiver-float-value) delegate.

***

### **`static event LibPdInstance.Symbol`**
Event for listening to Pure Data symbol (string) signals **`send`** objects. See the [LibPdSymbol](#void-libpdsymbolstring-receiver-string-value) delegate.

***

### **`static event LibPdInstance.List`**
Event for listening to Pure Data list signals **`send`** objects. See the [LibPdList](#void-libpdliststring-receiver-object-args) delegate.

***

### **`static event LibPdInstance.Message`**
Event for listening to Pure Data messages **`send`** objects. See the [LibPdMessage](#void-libpdmessagestring-receiver-string-symbol-object-args) delegate.

***
***

### **`static event LibPdInstance.MidiNoteOn`**
Event for listening to Pure Data MIDI Note On signals. Listens to the output of Pure Data's **`noteout`** object. See the [LibPdMidiNoteOn](#void-libpdmidinoteonint-channel-int-pitch-int-velocity) delegate.

***

### **`static event LibPdInstance.MidiControlChange`**
Event for listening to Pure Data MIDI CC signals. Listens to the output of Pure Data's **`ctlout`** object. See the [LibPdMidiControlChange](#void-libpdmidicontrolchangeint-channel-int-controller-int-value) delegate.

***

### **`static event LibPdInstance.MidiProgramChange`**
Event for listening to Pure Data MIDI Program Change signals. Listens to the output of Pure Data's **`pgmout`** object. See the [LibPdMidiProgramChange](#void-libpdmidiprogramchangeint-channel-int-program) delegate.

***

### **`static event LibPdInstance.MidiPitchBend`**
Event for listening to Pure Data MIDI Pitch Bend signals. Listens to the output of Pure Data's **`bendout`** object. See the [LibPdMidiPitchBend](#void-libpdmidipitchbendint-channel-int-value) delegate.

***

### **`static event LibPdInstance.MidiAftertouch`**
Event for listening to Pure Data MIDI Aftertouch signals. Listens to the output of Pure Data's **`touchout`** object. See the [LibPdMidiAftertouch](#void-libpdmidiaftertouchint-channel-int-value) delegate.

***

### **`static event LibPdInstance.MidiPolyAftertouch`**
Event for listening to polyphonic Pure Data MIDI Aftertouch signals. Listens to the output of Pure Data's **`polytouchout`** object. See the [LibPdMidiPolyAftertouch](#void-libpdmidipolyaftertouchint-channel-int-pitch-int-value) delegate.

***

### **`static event LibPdInstance.MidiByte`**
Event for listening to Pure Data MIDI Byte signals. Listens to the output of Pure Data's **`midiout`** object. See the [LibPdMidiByte](#void-libpdmidibyteint-channel-int-value) delegate.