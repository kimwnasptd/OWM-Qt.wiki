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

3. In the game there are OWs that don't walk but have 9 frames (like mom). These have image data for only the first 3 frames and then for the other 6 the Frames Pointers point to the same images. But this is an issue if we want to make these OWs have walking frames. (Other editors haven't touched that)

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

# Summing it up towards an Implementation

This time I'll start dealing with the issues in a reversed order. To deal with the OW Table Address I chose the INI way and for the Animation Pointers I created the `Templates`, the files under the `Files/` directory. Truth is that there is no good reason why I treated them differently rather than putting the info from the templates to the INI. It works non the less but it's kind of bad design. So we have our database mechanism, now we need the key and a function to add entries. 

### Key
For each ROM in the end I chose as a key the info on 0xAC. Reason being that it is really simple and elegant and we just need to deal with the corner case of Fire Red, Ruby etc. And here's how we deal with it... we don't. Let me explain. In the INI I added the info for the basic ROMs, Fire Red Squirrels, Ruby, Leaf Green, Emerald, Sapphire and JPAN(more on that later). If someone would try to open a Fire Red 1.1 ROM then the OW Table Address would be wrong and it just wouldn't load any table. How this gets fixed will be clear after I tell you a little bit more about our insert function.

### Insert Function
The insert function is the `Open and Analyze`. Firstly it *finds all the Offsets that it needs, then it creates the `INI` and lastly the `Templates`. Both of them will have the same key, it will be BPREX (in case of Fire Red) where X is just a number.
After that you can just select the new Profile that was created and the ROM will be loaded just fine. Also note that each `Profile` will have its own `Templates` associated with it. The only thing we need to talk about is how it finds its offsets.

The sure thing is that we will need to work backwards. First off we can't try to find `Table 1` (OW Data Pointers Table) since its just pointers. Also their addresses doesn't have to necessarily point to adjacent addresses (in the general case). We could search for OW Data Pointers as they have a very unique struct and then find a pointer that points to the Data Pointer we found and if its in a table then go to its beginning. I choose a little different approach. Instead I copied the first 740 bytes of the hero's frame of each of the ROMs (Fire Red, Ruby, Emerald) and tried to find them in the ROM. Once we find the address we can then look backwards and find the table. Truth be told now that I write this down the first way seems more modular and could work with both clean and edited ROMs. But we also need to talk about our repointing strategies.

### Repointing

And talking about them will help us deal with the first two problems. In order to to insert the special word in the end of the images' data we will sure need to repoint those, but we will also need to repopint the `OW Data Poionters Table` (Table 1) to be able to use all 256 OWs. Since we are goint to change these two tables I though it would be a good idea to repoint the other two tables to have full control.

I'd like to make a small parentheses here. Since we will repoint all the tables we will need to make sure that other apps won't interfere with the space that is <i>assigned</i> for them. To do that for each table I've padded the extra space with some special bytes. For Table 1 I put byte `0x11`, Table 2: `0x22`, Table 3: `0x33`. This way other tools won't be able to touch that space. OWM can can handle those bytes.

And now comes another issue about repointing. Since we will repoint the `Frames Pointers` for each OW this means that we need to know how many frames each OW has(we might want to delete that one or change the number of the frames it has). So are we back from where we started? Dealing with this without any constraint is very difficult. In the general case where someone might have edited things with another tool or by hand we can assume too little. The Frames Pointers could be anywhere, followed or following any data pattern. Again the difficult part is not to find the OW Pointers but to have the number of Frames per OW. As of right now OWM cannot use 'Open and Analyze' with any ROM, it has to be a one that the OWs haven't been touched. In this case it is easier to dynamically find the number of frames for each OW. Although this is one of the features I'd like to improve and if anyone would have any suggestions they would be really appreciated. To finish the explanation, the way we can find the number of frames is this. We need to know the address of the `OW Data Table`(Table 2) as well as `Frames Pointers`(Table 3) but this is already done from previously. Firstly we go to the first Frame Pointer from the first OW Data Pointer (this is always true if the ROM's OWs aren't touched). From there we move one Frame Pointer at a time (8 bytes). In each step we check if an `OW Data Pointer` points to that `Frame Pointer`. If not then this frame is also for the current OW. If it does point to it, then it is the first frame of the next OW and the process continues. Although we need to be cautious as for the final frame of the last OW no OW Data Pointer will point to it but we have to stop. But this is easily dealt with since after the `Frames Pointers` in a clean ROM the data is not a `Frame Pointer`(well duh :P). 