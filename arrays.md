# Dealing with Pure Data Arrays
Reading and manipulating Pure Data arrays uses a different interface to that used for **`send`**/**`receive`** objects and MIDI. Unlike those interfaces, libpd does not provide any callbacks to inform you when an array changes in a patch.

## LibPdInstance Member Functions

- **`int `[`ArraySize`](#int-arraysizestring-name)`(string name)`**
- **`void `[`ReadArray`](#void-readarrayfloat-dest-string-src-int-offset-int-count)`(float[] dest, string src, int offset, int count)`**
- **`void `[`WriteArray`](#void-writearraystring-dest-int-offset-float-src-int-count)`(string dest, int offset, float[] src, int count)`**

***

### **`int ArraySize(string name)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|name            |**`string`**    |Name of the array to query.                                                     |
|**Return**      |**`int`**       |The size of the array. Will return a negative value if the array does not exist.|

Returns the size of the named array.

***

### **`void ReadArray(float[] dest, string src, int offset, int count)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|dest            |**`float[]`**   |C# array to write the values of the Pure Data array into. NOTE: make sure you allocate the array before you call this method. And make sure its size is >= **`count`**.|
|src             |**`string`**    |The name of the Pure Data array to read from.                                   |
|offset          |**`int`**       |Offset into the Pure Data array at which to start reading.                      |
|count           |**`int`**       |Number of elements to read from the Pure Data array.                            |

Reads a set of float values from the named array.

***

### **`void WriteArray(string dest, int offset, float[] src, int count)`**
|Parameter       |Type            |Description                                                                     |
|----------------|----------------|--------------------------------------------------------------------------------|
|dest            |**`string`**    |Name of the Pure Data array to write into.                                      |
|offset          |**`int`**       |Offset into the Pure Data array at which to start writing.                      |
|src             |**`float[]`**   |The C# array of values to write into the Pure Data array. Make sure this contains >= **`count`** values.|
|count           |**`int`**       |Number of elements to write into the Pure Data array.                            |

Writes an array of C# floats into the named Pd array.