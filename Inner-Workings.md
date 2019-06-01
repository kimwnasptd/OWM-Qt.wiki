In this section I'll try to explain the logic and decisions I took while developing this tool and not dive too much at the code itself. This way I hope that it will be accessible to more people and advices for further development would be more meaningful.

# Structures and Slang

Before continuing I'll write down some of the slang I'll be using so that everyone will be in the same page:

| Table Name | Level | Contains | Entry Bytes |
| --- | --- | --- | --- |
| OW Tables Pointers Table | Table 0 | Pointers to OW Data Pointers Tables | 4  bytes |
| OW Data Pointers Table   | Table 1 | Pointers to OW Data                 | 4  bytes |
| OW Data Table            | Table 2 | OW Data (inside is Frames-Pointers Pointer)  | 36 bytes |
| OW Frames Pointers Table | Table 3 | Pointers to the Frames' Data        | 8  bytes |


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
For each ROM in the end I chose as a key the info on 0xAC. Reason being that it is really simple and elegant. In case of ROMs with different versions then we will have two different `Profiles`, one for each. If you try to load your ROM with an incompatible profile then it just won't load any table. It also won't touch anything.

### Insert Function
The insert function is the `Open and Analyze`. Firstly it *finds all the Offsets that it needs, then it creates the `INI` and lastly the `Templates`. Both of them will have the same key, it will be BPREX (in case of Fire Red) where X is just a number.
After that you can just select the new Profile that was created and the ROM will be loaded just fine. Also note that each `Profile` will have its own `Templates` associated with it. The only thing we need to talk about is how it finds its offsets.

One of the core ideas I want to preserve is that an INI should nly have the addresses that are necessary. Here we only need the address of `Table 0`. And also the pointers for the `Palette Table`. But only these two. From there we can derive all the other addresses we need. So the question now is how do we find the address of `Table 1`?

This is a trickier than it seems. First of the `OW Data Pointers Table`(Table 1) will always be a table with pointers to OW Data Structures. The first thought I had was to search the ROM for the first pointer that points to an OW Data Struct. When we find it we know we've found the `OW Data Pointers Table`. The main issue here would be ROMs using JPAN's engine. These ROMs have also the initial `Table 0` but also another one which has more space. To start dealing with these we need to realize that I someone applied JPAN's scripts, then there is a routine somewhere that tells the game where the new `Table  0` is. This means that there should be a pointer to `Table 0` somewhere in the ROM. And in fact there is. Now, by using the previous info this is how we will move. Starting from 0x00000000 with a step of 4 we will check if the current address is a `Table 0` or if it is a pointer to a `Table 0`. If its the latte then we stop since we know that JPAN's scripts are applied and we know where our `Table 0` is. Else the search will continue until the end of the ROM and since in normal ROM there should be only one Table 0, we will have our pointer. 

Now that we have both our `OW Data-Pointers Pointers` and our `OW Data-Pointers Table` we can determine how many OWs are in our ROM by counting the pointers in the latter. At least that works in Fire Red. Ruby for some reason is different. With the above method I counted (in Ruby 1.1) 218 OWs. After that in the `OW Data Pointers Table` there still are pointers but they point in a struct that resembles an OW Data Structure but is a little bit different. To tell you the truth I have no idea what these are, but I remember that I had some issues in the hero's room if I only had 218 OWs. Currently I haven't done anything with those, I just inserted some blank new OWs in the end and the house issue was fixed. <i>But this needs more reaserch</i>. 

### Repointing

We need to talk also about our repointing strategies. And talking about them will help us deal with the first two problems. In order to to insert the special word in the end of the images' data we will sure need to repoint those, but we will also need to repopint the `OW Data Poionters Table` (Table 1) to be able to use all 256 OWs. Since we are goint to change these two tables I though it would be a good idea to repoint the other two tables to have full control.

I'd like to make a small parentheses here. Since we will repoint all the tables we will need to make sure that other apps won't interfere with the space that is <i>assigned</i> for them. To do that for each table I've padded the extra space with some special bytes. For Table 1 I put byte `0x11`, Table 2: `0x22`, Table 3: `0x33`. This way other tools won't be able to touch that space. OWM can can handle those bytes.

And now comes another issue about repointing. Since we will repoint the `Frames Pointers` for each OW this means that we need to know how many frames each OW has(we might want to delete that one or change the number of the frames it has). So are we back from where we started? Not exactly. By making only one assumption that all `Frame Pointers` that exist in the ROM are valid(meaning they are pointing to a frame that corresponds to an OW) we can dynamically calculate the number of frames for each OW. Also, we need to know the address of the `OW Data Table`(Table 2) as well as `Frames Pointers`(Table 3) but this is already done from previously. Firstly we go to the first Frame Pointer from the first OW Data Pointer (this is always true if the ROM's OWs aren't touched). From there we move one Frame Pointer at a time (8 bytes). In each step we check if an `OW Data Pointer` points to that `Frame Pointer`. If not then this frame is also for the current OW. If it does point to it, then it is the first frame of another OW and the process continues. Although we need to be cautious as for the final frame of the last OW no OW Data Pointer will point to it but we have to stop. But this is easily dealt with since after the `Frames Pointers` in a clean ROM the data is not a `Frame Pointer`(well duh :P). 

This approach can calculate correctly the frames for all the OWs in a vanilla ROM, but struggles a little bit with custom ROM Hacks. Sometime it calculated up to 67 frames for an OW in Adventures Red. But this is kind of expected since the poor soul editing these would have to write down the places of the frames pointers and change them manually if any repoint would happen. This can very easily resort to hanging frames pointers. To improve the situation for these ROMs we will need to use another bit ;) of info from the `Frames Pointers`. The size. In the previous algorithm while iterating the `Frames Pointer` now we will also check the size in the current pointer. If it is different than the size of the previous one, then that frame doesn't belong to the one we are counting for. This might not seem like too big of a deal but the 67 frames from before were reduced to 18. Again we are not 100% sure that we have the correct number of frames, but we sure won't have less than intended and maybe a couple more. So now we can calculate the number of frames with very respectable accuracy even on ROM Hacks!  

Up to now, we have the addresses of the frames for each OW and how many frames it has. Right now we can just copy the `OW Data` for each OW, repoint our frames(add the special word at the end for counting the frames), create the `Frames Pointers` and just change the value of <i>Sprite-Pointer Pointer</i> or Frames Pointer Pointer to the newly created ones in the `OW Data` of each OW. And this is exactly how OWM repoints a table. This way the `OW Data` for each OW remains intact and nothing breaks. Although, how do we know <i>when</i> to repoint a table? For this I decided that whenever OWM repoints a table it will add three pointers at the end of the `OW Data Pointers`. The first one is the address of the OW Data Table, the second one for the `Frames Pointers Table` and one for the `Frames Address`. This way, when OWM finds a new table it will go to the end of the `OW Data Pointers` and check if these three pointers exist. If they don't then the table needs to be repointed. Note that since the `OW Data` has a very specific struct it is very easy to check if a pointer points to one. Also to be completely on the safe side, when the first `OW Data-Pointers Table`(Table 1) gets repointed  we search the ROM for all the pointers that point to it and change them as well. This step wasn't needed in all ROMs and ROM Hacks I encountered, except for Pokemon Gaia.

This adds another functionality in our repertoire. We can safely repoint a table from any ROM and also check if a table needs to be repointed. With these we can open any ROM and look at its OWs. But we will need to be a little cautious if we want to be also able to edit these OWs. What we have to be cautious about are the special pointers and bytes in the `OW Data` of each OW. We must determine which of those we have to change when we are resizing an OW and what values to use when we insert one. In order to be sure about this I did a surface level research.

# Special Pointers in OW Data
The results below shouldn't not at all be treated as facts since I didn't look at the routines using these in order to backup this research. I only printed the values of these for all the OWs in Fire Red and Emerald and by comparing them I came to these conclusions:

| Name | bytes from start | Description |
| ---- | ----- | ----------- |
| Unknown | 6 | This has the same value as the size in the Frames Pointer for each OW |
| ??? | 13 | I couldn't catch any pattern in this one |
| Pointer1 | 16 | This is completely dependent from the OWs dimensions. All OWs with the same dimensions had the same pointer.|
| Size-draw Pointer | 20 | Again dependent from the OWs dimensions. All OWs with the same dimensions had the same pointer. |
| Shift-redraw Pointer | 24 | Just as JPAN said, this is the animation pointer |
| Pointer2 | 32 | The same for all the OWs |

For the Animation Pointer and the (???) here's a list of what OWs have which values for Fire Red:

### Animation Pointer

|Value | OWs |
|----- | --- |
| Running | 0, 7 |
| Bike |  1,8, 14-64, 65-91, 91-144, 146-151 |
| Surf | 2, 9 |
| Fly - VS Seeker 1 | 3, 10 |
| Fishing | 4, 11 |
| Fly - VS Seeker 2 | 5, 12 |
| Bike VS Seeker | 6, 13 |
| Ground Items | 92-94, 97-107 |
| Cut | 95 |
| Rock Smash | 96 |
| Ho oH | 145 |

### Thirteenth Byte (???)

|Value | OWs |
|----- | --- |
| 0x0 | 92 - 108 |
| 0x2 | 1, 8, 53, 91 |
| 0x1 | All the others |

From the above Pointer1 and Size-draw Pointer are specific for each Dimension Type, Pointer2 is always the same, we have no idea about the thirteenth byte (???) and Animation Pointer changes depending from the OW. Taking these under consideration I created a `Template` for each Dimension Type([16x16], [16x32]...) since they are not more than 8 which is the `OW Data` of the first OW I found with that Dimension. So Template1 is the OW Data of OW 1, Template2 from OW 2 etc. So when we create a new OW based on its dimensions we just use the corresponding template. 

BUT when resizing an OW we preserve the thirteenth byte (???) and the Animation Pointer. This means that if you want to resize your Hero's bike sprite with more frames for some reason, it will still use the correct animation function. 

Since OWM is designed to work with any kind of ROM I can't hardcode for each ROM which OW has what Animation Pointer, as I can't be sure that this will be accurate with any ROM. That's why I haven't added an option to edit this address. But if you want OWM shows you the `OW Data Address` for any OW so just change any value you want by hand. It will also preserve this value when you resize your OW.

# Palette Table
OWM also handles the palettes so lets spend some time here. The `Palette Table` is a really simple struct. It has pointers of the form PP PP PP PP DD DD 00 00, where PP is the Pointer, DD = palette Id, 00 = padding. To find it we search for pointers of that form. At the end of the table there is 0x0 0x0 0x0 0x0 0xFF 0xFF 0x0 0x0. So trying to either find the previous bytes or checking when we don't have a pointer every 8 bytes in the table will give us the number of palettes. Now we can just repoint that table, change all the pointers pointing at it and we are good to go. The only tricky part is when you want to clean up the ROM of unused
palettes. The algorithm is to loop through all the OWs in all tables and create a set of the IDs of their palettes. Then loop through the palettes in the ROM and delete those that aren't in the set. The only catch is that all the ROMs have som palettes that no OW is using them, but they are still ingame. Again to be on the safe side, we just won't be touching the first original palettes of the ROM. Well then we need a way to know how many these palettes are. We can't count them since they don't have any distinct change from the others. I think that this time we can't avoid the hard-coding of information any more. But we have to find something that can work on vanilla, custom and multilingual ROMs. The answer for the time lies in address 0xA8, the word before BPRE|AXVE|BPEE etc. This word in any ROM from any language is either FIRE|LEAF|RUBY|SAPP|EMER, even in multilingual ROMs. So for now based on these words I will hard-code the needed information. 

| ROM | Original Palettes |
| --- | --- |
| FIRE / LEAF | 18 |
| RUBY / SAPP | 27 |
| EMER | 35 |


### Sum Up
At this point OWM can find the `Table 0` for <i>any</i> ROM, from there it can determine if a Table needs to be repointed and repoint it safely and also edit the OWs(and their palettes). By implementing these our editor can open, view and edit the OWs of any ROM. There is one last section I'd like to write about OWM but also for anyone who would like to create a tool that doesn't work with an `INI` file.

# Performance and Free Space
In this section I'll write down some of my thoughts on writing a tool that doesn't work with an `INI` file. When writing such a tool it boils down to the same old problem: the Space-Time tradeoff. In my case where I'm dealing with very specific structures I can find all offsets needed simply by searching for pointers that point to such structs. And that's the first requirement for making such an INI-less program. But doing this has a very annoying side effect that I hadn't talked about until now. It takes time. Searching for these offsets is both easy to write and definitely easier than reading from a text file. But it requires 2 seconds each time someone opens his ROM to find the same things it found the last 10 times. But the biggest issue here when evaluating performance is the Free Space.

A Free Space Address exists in most INI files and can lead to a really laggy experience if it's not planned well enough. The deal with free space is that you always need to know where to write your data. But for applications like a Map editor or this one that always insert more and more data this address always changes and most of the time this address just increases. The most basic solution, which I confess that I also used all this time, is to write a linear function that takes an address and a size as input and reads the ROM's content until it finds consecutive 0xFFs of the desired size. If your data won't grow as the user edits with your program, then this implementation is just fine since most of the time the free space you will need will be around the same region. Every time it will take a constant time to find the space you need given the initial Free Space Address. But if your program inserts more and more data then this function will take more and more time to find the free space needed. Of course, the most effective way to deal with this is to just update your Free Space Address to also increase when you write bytes. Although doing this would mean that most of the times the address you read from the INI is outdated or the user will need to constantly update it by hand. As a chain, to release the user from such duties we will have to search from free space again, starting from the given address. But if there is no space forward but many holes with 0xFFs backwards? Will we need to search the entire ROM for holes of 0xFFs?

These are issues one must consider when developing such a tool. In case of OWM the path I took was this: I wrote two functions, and aggressive search and a linear search. The linear is the one described above. The aggressive one tries to search for the needed space a lot faster, but might not always find a free space even if it exists. The way aggressive search works is each time it check if the current address is 0xFF, if the curr + size is 0xFF and if (curr + size) / 2 is 0xFF. If all of them are then it starts from (curr - size) up to (curr + size) and checks if there are indeed the needed consecutive 0xFFs. If not it adds the size to the current address and continues. Then in case it fails the linear search is called. This in conjunction with constantly updating the Free Space Address (in this case it increases) is more than enough, for OWM at least. 

# OWM's best Practices
I'd like to add some small tips for anyone that want's to use this tool.

### Its better to resize an OW rather than deleting it and inserting a new one
This is due to the Animation Pointer. Resizing will preserve it but if you just insert a new one it will have a running Animation Pointer. Although of course you can edit anything by hand.

### Don't insert big OWs with many 0xFFs
If you add lets say an [32x32] with 18 frames(and all of them have 0xFFs) and the insert one with [16x16] and 3 frames, then OWM could use the address inside the first one as free space and put the second one inside the first. The issue here is what to do if you want to delete the first OW. In this case, OWM will detect that collision but will only remove the ending special word from the first OW's frames. Now in case it only had 0xFFs its no big deal, but if it had other data then this will be left in the ROM.

### Make a backup here and there
Although I've put a lot of thought and time in this there is always the possibility of something going wrong.

### Profile names
For now when you load your ROM owm will check the first three letters in 0xAC and will use these to load profiles. We don't want Emerald profiles to appear for Fire Red. But its kind of strict at the time. Currently you can't edit the name of the `Profiles` so you'll have to remember that BPRE0 corresponds to this hack BPEE2 to that etc. But it's in my to do list to improve this one.

# Conclusion
Firstly thank you very much for using OWM as well as reading through all this. The reason I've written it is because I'd like more members of the community to be able to contribute to the tools we are all using. And to do that you don't always have to know programming. I hope that now the reader has a very good sense of how OWM works and anyone who would like to make a suggestion could now offer a more insightful point.
