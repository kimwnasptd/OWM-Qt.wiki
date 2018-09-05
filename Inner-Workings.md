In this section I'll try to explain the logic and decisions I took while developing this tool and not dive too much at the code itself. This way I hope that it will be accessible to more people and advices for further development would be more meaningful.

# Structures and Slang

Before continuing I'll write down some of the slang I'll be using so that everyone will be in the same page:

| Table Name | Level | Contains | Entry Bytes |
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

Now that everyone has a good understanding of the ROM's structures lets write down the problems we have when editing an OW.

1. An OW Table can have up to 256 OWs. But in vanilla ROMs right after the pointers for the games original OWs there is other data. This means that we can't add more OWs to fill the slots in the first OW Table for these ROMs.

2. We can't know a priory how many frames an OW has. We have for each OW a pointer to the first Image and we know how big the image is, just that. Other editors like NSE and OWE Rebirth have hard-coded the number of frames for each OW. This is clearly not the way to go about this.

3. We have to remember the animation pointer for every different ROM. Also there is a different animation pointer for every different size of frame. This means that the hero OW has a different animation pointer from the hero riding his bike. And of course these pointers are different in a ROM with different language.

3. We need to know for each ROM where is the OW Tables so we can edit that data.

3. <s>It is a very repetitive and boring task to do by hand. In order to just delete an OW we must clear all the images, the frames pointers, the ow data and the ow pointer.</s>

These are the main issues that we need to deal with.

# Brainstorm Possible Solutions

### 1. Number of OWs in vanilla ROMs
Only one way. Repoint the OW Table. Although this creates another question. How do we know when to repoint the table?

### 2. Number of OW Frames
The best I could think of was to write a special word at the end of the image data of an OW (this requires that the images' data is serialized and all in one block). Now we know where the image data starts (Frames Pointer), where it ends (count until the special word) and also how big one image is (from the Size in Frames Pointer). So the number of images for each OW is given from: `( end_address - start_addr ) / image_size`

### 3. Animation and other Pointers
The first thought that comes in mind is: lets have a <i>database</i> that remembers this kind of information for each ROM. This is a very clean solution and in order to implement one we will need two things.

1. A way(function) to distinguish between different ROMs, our key. Different ROMs for Fire Red's case are the Squirrels version, the 1.1 and of course all the multilingual iterations of the previous.

2. A way(function) to add information about new ROMs to this database.

One thing that we could sure use for generating a key for each ROM is the four bytes at 0xAC (BPRE, BPRS, BPEE...). The only issue with this is Squirrels and 1.1 for example both have BPRE.

### 4. OW Table Address
One way we could solve this is with our database idea. For every key(ROM) we will write down the address of the OW Tables Pointers Table (Table 0).

### Summing it up towards an Implementation

This time I'll start dealing with the issues in a reversed order. 