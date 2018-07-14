## Chunks
Currently a chunk has size of 32x32x32 blocks, with infinite amounts of chunk in all directions
For accessing a chunks neighbors the following definitions are used:

* X+ = right
* X- = left
* Y+ = top
* Y- = bottom
* Z+ = front
* Z- = back

### Implementation
The same naming scheme is used for defining neighboring blocks. 
The implementation of Chunks and Blocks can be found in MainEngine/bsp
The blocks inside a chunk are implemented using a 3dArray class, which is class which encapsulates a 1d array and allows for lookups in 3d space such as get(x,y,z) or set(x,y,z,id) as well as the traditional arr[12] = 0 if

## Worlds
A world is a data type which is used to combine a string of chunks and entities in order to create a world that can be drawn. The world is broken up into 3 classes, the main class known as World which has access to functions such as deleting and removing blocks defined in world space by finding the chunk they're located in, translating the world space coordinates to a local space coordinate, and modifying the given block inside of the given chunk.

Furthermore, there is a nested class inside of the World known as drawaer, this class during each draw loops takes a list of objects and chunks and draws then using a given camera settings. This is the class responsible for calculating shadows, calculating lighting, and communicating with the GLSL shaders. Optimization such as HSR can be done here as well.

Lastly, there is the messenger class. The messenger class is responsible for sending and receiving messages from a given server. It is used to implement TCP socket programming, and is able to compile for both winsocks and unix soxkets
Using messenger.receiveAndDecodeMessage() attempts to read the current message from the server and returns a Message Struct. 

### Message
A message is a 20 byte class which contains the following information in this exact order
* opcode (1 byte)
* extra1 (1 byte)
* extra2 (1 byte)
* extra3 (1 byte)
* xpos   (4 bytes)
* ypos   (4 bytes)
* zpos   (4 bytes)
* length (4 bytes)
#### Definitions
* Opcode: the opcode for what ever the message is
* Extras: optional information that can be sent such as player Ids, block Ids, anything else that can fit in 1-3 bytes
* Positions: can be either a float value or a integer value, the opcode will define it
* Length: if the value is none zero, then that means a new message of size length is incoming, therefore it should be received immediately


### Opcode table
Opcodes are an unsigned char, and all values are in decimal
##### Client Receive Table
| Opcode | Description | Ext1 | Ext2 | Ext3 | Position | Length |
| :---:  | :---        |:--- | :---| :---| :---:    | :---: |
| 0      | A chunk at (x,y,z) is coming in with a size (Length) | n/a  | n/a  | n/a  | Integer  | Size of incoming Chunk Data |
| 1      | Deleting block at (x,y,z) | n/a | n/a | n/a | Integer | n/a |
| 2      | Placing block at (x,y,z) | id of block  | n/a | n/a | Integer | n/a |
| 90     | Add player at (x,y,z) | id of player | n/a | n/a | Float | n/a |
| 91     | Set player position to (x,y,z) | id of player | n/a | n/a | Float | n/a |
| 99     | Remove player from world | id of player | n/a | n/a | n/a | n/a |
| 255    | Disconnect from server | n/a | n/a | n/a | n/a | n/a | n/a |

##### Server Receive Table
