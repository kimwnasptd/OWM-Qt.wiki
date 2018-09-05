In this section I'll try to explain the logic and decisions I took while developing this tool and not dive too much at the code itself. This way I hope that it will be accessible to more people and advices for further development would be more meaningful.

# Structures and Slang

Before continuing I'll write down some of the slang I'll be using so that everyone will be in the same page:

| Table Name | Table Level | Contains | Entry Bytes |
| --- | --- | --- | --- |
| OW Tables Pointers Table | Table 0 | Pointers to OW Tables              | 4  bytes |
| OW Data Pointers Table   | Table 1 | Pointers to OW Data                | 4  bytes |
| OW Data Table            | Table 2 | OW Data (inside is Frames Pointer) | 36 bytes |
| OW Frames Pointers Table | Table 3 | Pointers to the Frames' Data       | 8  bytes |


More specifically:

`Table 0`: Contains Pointers to the OW Tables. In vanilla ROMs this isn't actually a table rather than a pointer. There is other data just after that pointer. This is why we can't add more OW Tables to these ROMs. In JPAN this is at 0x1A2000 and he has put more space there so we can put extra tables.

`Table 1`: Contains Pointers to OW Data.

`Table 2`: Contains the OW Data for each OW. A more detailed summary of it is presented bellow. An important element of it is the second from the end pointer, the Frames Pointer (or Sprite pointer). Also note that the previous pointer (Frames P) corresponds only to the sprite's first image. 

`Table 3`: Contains a pointer to the image data as well as the size of one frame. Note that for each frame there exists one Frame Pointer. The OW Data has a pointer only to the first image of the sprite. This means that there is no way to know how many frames an OW has.

More precisely, taken from JPAN's doc explaining his patch: 

### OW Data
| Name | bytes | Description |
| ---- | ----- | ----------- |
|Starter bytes | 2 | Pair of FFs used to mark the start of the sprite. Also used to determine shift and possible animation for the byte, calculated by a complex function at 0x08007190 |
| OW Palette | 2 | Number of the 16 color palette for this sprite |
| Replacement Palette | 2 | A second palette for a switch up, but never used. |
| Unknown | 2 | Interesting halfword, responsible for synchronization of all sprites of the same kind. Need more research |
| Width (pixels) | 2 | Horizontal size of the sprite |
| Height (pixels) | 2 | Vertical size of the sprite |
| Palette slot + ??? | 1 | The lower half chooses the sprite slot to load the palette to. The upper half is a mystery to me |
| ??? | 1 | One of its functions is to tell if the palette overwrites some other or not if its slot is already occupied. |
| Filler | 2 | To align the pointers that come |
| Pointer 1 | 4 | Points to a set of 64 bits that have a say in the starting distribution of the images (but don’t know what exactly) |
| Size-draw Pointer | 4 | Related to the size of the sprite. Not required to be accurate. |
| Shift-redraw pointer | 4 | Points to an address and some data that allow for the drawing of moving animations, that is, the movement frames. |
| **Sprite-pointer pointer** | 4 | The pointer that tells where your sprite image data begins. (This is the Frames Pointer). Sprite-pointer (first in a series, continues afterward with no frame limiter) |
| Pointer 2 | 4 | Always the same for all sprites, used to calculate the starting location to store this data in the RAM |

### OW Frames Pointers (Sprite Pointer)
| Name | bytes | Description |
| ---- | ----- | ----------- |
| Image Offset | 4 | The offset of the image for the sprite’s first frame |
| Size | 2 | The size of the image pointed at divided by 2. This is used to check how much room this sprite will take on the VRAM |
| Ending Bytes | 2 | Two 0 bytes for padding |

These are the structures the ROM uses for the OWs. This is most of the theory (I believe :P ) that you need to know.

# The Problems

First off I'd like to give a list of the issues that exists with editing OWs by hand in a vanilla ROM.

1. An OW Table can have up to 