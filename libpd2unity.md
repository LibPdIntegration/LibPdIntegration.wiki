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