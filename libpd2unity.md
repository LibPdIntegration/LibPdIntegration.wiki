# Communicating from libpd to Unity

### Note: at the time of writing, communication from libpd → Unity is broken when you have multiple LibPdInstances in your scene. I'm working on a fix.

- [Summary](#summary)
- [Example](#example)
- [LibPdInstance Member Functions](#libpdinstance-member-functions)
- [UnityEvents](#unityevents)

## Summary
As with communication in the opposite direction, you can either receive signals from Pure Data via named **`send`** objects, or any of Pure Data's MIDI output objects. That said, communicating from a Pure Data patch to Unity is a little more involved than communication in the other direction. It requires the following steps:

- **Editor:** Set up a callback to your own code using one of LibPdInstance's **libpd -> Unity Events** fields. This will get called whenever your patch sends that particular signal.
- **Script Initialisation:** [Bind](#void-bindstring-symbol) to the named **`send`** object in the patch (not necessary if you're only interested in MIDI).

[Bind()](#void-bindstring-symbol) is a libpd function, and is required if you're using Pure Data **`send`** objects for communication. If you do not bind to a named **`send`** object, libpd will never make that data available outside of the patch itself.

LibPdIntegration implements [UnityEvents](https://docs.unity3d.com/Manual/UnityEvents.html) for every signal that libpd may send from a patch. In order to listen to those signals, you will need to create a Component with a member function that has the desired signature, and hook it up to the appropriate event in LibPdIntegration.

## Example

The following example demonstrates a Unity Component that listens for bangs from a **`send`** object named _"BangTest"_ in the linked Pure Data patch.

**LibPd2UnityExample.cs:**
```C#
class LibPd2UnityExample : public MonoBehaviour {
    //The Pure Data patch we will listen to.
    public LibPdInstance pdPatch;

    //Setup the Component to listen to the specified send object when the
    //Component is created.
    void Start() {
        //Bind to the named send object.
        pdPatch.Bind("BangTest");
    }

    //Our receive function. Will be called whenever we receive a bang from the
    //"BangTest" send object in the PD patch. Note that this function has to
    //match the function signature of LibPdInstance's Bang event.
    void BangReceive(string name) {
        //Note that BangReceive will actually get called for every send object
        //that we have Bind()-ed to which sends a bang. With more complicated
        //patches you will need to use the passed-in name string to determine
        //which object sent this bang.
        Debug.Log("Received a bang from: " + name);
    }
}
```

**LibPdInstance Inspector:**

![LibPdInstance Inspector panel for BangTest example](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/bangtest-libpdinstance.png)

(note that when selecting your function in the UnityEvent Inspector, the menu will display your function twice; first under a _dynamic_ header, and second under a _static_ header. You will need to select the _dynamic_ version, like [this](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/bangtest-libpdinstance2.png))

**LibPd2UnityExample Inspector:**

![LibPd2UnityExample Inspector panel for BangTest example](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/bangtest-libpd2unityexample.png)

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

## UnityEvents

**`send`** object Events:
- **[`Bang`](#bang)**
- **[`Float`](#float)**
- **[`Symbol`](#symbol)**
- **[`List`](#list)**
- **[`Message`](#message)**

MIDI object Events:
- **[`MidiNoteOn`](#midinoteon)**
- **[`MidiControlChange`](#midicontrolchange)**
- **[`MidiProgramChange`](#midiprogramchange)**
- **[`MidiPitchBend`](#midipitchbend)**
- **[`MidiAftertouch`](#midiaftertouch)**
- **[`MidiPolyAftertouch`](#midipolyaftertouch)**
- **[`MidiByte`](#midibyte)**

***

### **`Bang`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this Bang Event.                  |

UnityEvent called when a [bound](#void-bindstring-symbol) Pure Data **`send`** object sends a **bang** signal.

***

### **`Float`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this Float Event.                 |
|value           |**`float`**     |Float value sent from the aforementioned **`send`** object.                     |

UnityEvent called when a [bound](#void-bindstring-symbol) Pure Data **`send`** object sends a **float** signal.

***

### **`Symbol`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this Symbol Event.                |
|value           |**`string`**    |Symbol(string) value sent from the aforementioned **`send`** object.            |

UnityEvent called when a [bound](#void-bindstring-symbol) Pure Data **`send`** object sends a **symbol** signal.

***

### **`List`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this List Event.                  |
|args            |**`object[]`**  |Array of values sent from the aforementioned **`send`** object. May be any combination of floats and strings.|

UnityEvent called when a [bound](#void-bindstring-symbol) Pure Data **`send`** object sends a **list** signal.

***

### **`Message`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|sender          |**`string`**    |Name of the **`send`** object which triggered this Message Event.               |
|symbol          |**`string`**    |The message keyword sent by the aforementioned **`send`** object.               |
|args            |**`object[]`**  |Array of values sent from the aforementioned **`send`** object. May be any combination of floats and strings.|

UnityEvent called when a [bound](#void-bindstring-symbol) Pure Data **`send`** object sends a **message** signal. Pure Data Messages consist of a keyword and any number of arguments, e.g. the **`; dsp 1`** command found in various example patches.

***
***

### **`MidiNoteOn`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|pitch           |**`int`**       |MIDI note number (0 - 127).                                                     |
|velocity        |**`int`**       |Velocity of the note (0 - 127). Any Note Offs will appear as Note Ons with a velocity of 0.|

UnityEvent called when a Pure Data **`noteout`** object sends a **MIDI Note** signal.

***

### **`MidiControlChange`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|controller      |**`int`**       |MIDI controller number (0 - 127).                                               |
|value           |**`int`**       |MIDI controller value (0 - 127).                                                |

UnityEvent called when a Pure Data **`ctlout`** object sends a **MIDI CC** signal.

***

### **`MidiProgramChange`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|program         |**`int`**       |The MIDI program to change to (0 - 127).                                        |

UnityEvent called when a Pure Data **`pgmout`** object sends a **MIDI Program Change** signal.

***

### **`MidiPitchBend`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|value           |**`int`**       |MIDI pitch bend value (-8196 - +8196).                                          |

UnityEvent called when a Pure Data **`bendout`** object sends a **MIDI Pitch Bend** signal.

***

### **`MidiAftertouch`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|value           |**`int`**       |MIDI aftertouch value (0 - 127).                                                |

UnityEvent called when a Pure Data **`touchout`** object sends a **MIDI Aftertouch** signal.

***

### **`MidiPolyAftertouch`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|channel         |**`int`**       |Channel of the MIDI message (0 - 15).                                           |
|pitch           |**`int`**       |MIDI note to apply aftertouch to (0 - 127).                                     |
|value           |**`int`**       |MIDI aftertouch value (0 - 127).                                                |

UnityEvent called when a Pure Data **`polytouchout`** object sends a **MIDI polyphonic Aftertouch** signal.

***

### **`MidiByte`**
Event arguments:

|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|port            |**`int`**       |Pure Data MIDI port.                                                            |
|value           |**`int`**       |A single MIDI byte.                                                             |

UnityEvent called when a Pure Data **`midiout`** object sends a **MIDI byte** signal.