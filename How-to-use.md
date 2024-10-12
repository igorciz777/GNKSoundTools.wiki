
***

1. [Extracting BGM](#extracting-bgm)
2. [Importing BGM](#importing-bgm)
3. [Extracting Sound Effects](#extracting-sound-effects)
4. [Importing Sound Effects](#importing-sound-effects)

***

# Extracting BGM

### 1. Find BGM files

To find the BGM files, extract all of the BUILD.DAT contents with [GUT Archive Tools](https://github.com/igorciz777/GUTArchiveTools) and sort the extracted files by size.

![sound1](https://github.com/user-attachments/assets/92c77625-78fd-4b28-8ebb-1e38de7e4552)

This file size ranges from 600mb-1100mb; that is the .bd file that contains music data (in this case `00000001.bd`)

You will also need the BGM info file, which is always one ID lower than the BGM content file (in this case `00000000.bin`)

![sound2](https://github.com/user-attachments/assets/36422f31-2450-4847-bc8b-6cb3c965ece8)

Now you can use GNK Sound Tools to extract the BGM files

### 2. Extract RAW files

You can extract the BGM files into the RAW format by using the `-er` command

Extracting all music files into the RAW format allows to swap music between games without any additional conversion

### 3. Extract VAGi files

You can extract the BGM files into the Sony VAG format by using the `-ev` command

Main use is for playback (MFAudio doesn't support stereo VAGi files, so you will need to manually change the interleave to 1000 or 2000)
***
# Importing BGM

You can go to Step 3 if you're importing .RAW file music from another game

### 1. Prepare a .wav 16bit PCM music file

You can easily do this with Audacity

![auda1](https://github.com/user-attachments/assets/05cd76ff-e17a-4a58-b2ee-cc5bbeeb3788)
![auda2](https://github.com/user-attachments/assets/e1c3f845-b490-4dbf-a912-de3e43a5a38f)

Any other converter will _**probably**_ work fine

### 2. Convert your music file with MFAudio

[MFAudio](https://www.zophar.net/utilities/ps2util/mfaudio-1-1.html) is quite old, but it's the only thing I found that works 

Open your .wav file as the input file and select RAW Compressed ADPCM as the output file

![mfaud](https://github.com/user-attachments/assets/efae7b8b-d930-4256-ab8e-899f965f69cf)

Remember to set the Interleave to 1000 bytes ( very rarely 2000 bytes + frequency at 48000Hz )

Save and process the file.

**Note:** When you switch settings and files in MFAudio around it sometimes generates garbage; if imported music doesn't play ingame then that could be why

### 3. Import it with GNK Sound Tools

You will need to name your file the same way as the file you want to replace.

You can list all track names with the `-l` command

![powershell1](https://github.com/user-attachments/assets/298ca66f-9c02-44a6-a04f-5dd465e00e71)

Let's replace the CARSHOP track; name the file `<ID4>_<name>.RAW`, where `<ID4>` is the 4-digit ID and `<name>` the track name

![in](https://github.com/user-attachments/assets/692f0063-6163-4162-8873-238599da8d4c)

Now import it into the BGM info + BGM content files using the -i command (How to find those two files is explained @ [Extracting BGM](#extracting-bgm))

![carshoip](https://github.com/user-attachments/assets/982de8ac-779c-4858-87de-892ecd6b60f2)

Import the `.bin` and `.bd` file with [GUT Archive Tools](https://github.com/igorciz777/GUTArchiveTools) and rebuild the game ISO (ImgBurn is messy but works, look up iml2iso for proper correct iso rebuilding)

![gut](https://github.com/user-attachments/assets/f5c8f04d-0103-4e5b-b3a4-2e38fa58c7ee)
***
# Extracting Sound Effects

### 1. Find HD/BD soundbank files

Sound effects are located in files which are always a pair of hd (header data) and bd (ADPCM data) files.

In some games it's a block of hd's then a block of bd's which makes finding the pairs a bit difficult (for example Kaido Racer)

![hdbd1](https://github.com/user-attachments/assets/154a7c8a-f555-4e30-88bb-498c1526d7a5)

In that case it's most likely going to be file 1 from hd block & file 1 from bd block, file 2 from hd block & file 2 from bd block and so on...
***
Other games have it neatly organized where it will always be a file_index.hd & file_index+1.bd (for example TXR 3)

![hdbd2](https://github.com/user-attachments/assets/3d36beb8-8dbf-4aaf-9ed9-31708a62827b)

### 2. Extract VAGp files

After choosing a pair, run the `-sv` command to extract sound files from them

![sv](https://github.com/user-attachments/assets/8f9bbfae-90e3-4b95-a685-130928acdfe9)

![sndout](https://github.com/user-attachments/assets/1553ea24-26ea-498e-9855-90bb33e1514d)
***
# Importing Sound Effects

### 1. Prepare a MONO .wav 16bit PCM sound effect file

> [!CAUTION]
> Sound effects which are longer/bigger than the original tend to break the music playback in-game.

You can easily do this with Audacity

![auda1](https://github.com/user-attachments/assets/05cd76ff-e17a-4a58-b2ee-cc5bbeeb3788)
![auda2](https://github.com/user-attachments/assets/e1c3f845-b490-4dbf-a912-de3e43a5a38f)
![mono](https://github.com/user-attachments/assets/6e8582a0-64b2-46ca-b78a-f1ec045d1d40)

Any other converter will _**probably**_ work fine

### 2. Create a VAG file with [AIFF2VAG](https://github.com/eurotools/es-ps2-vag-tool)

Read the AIFF2VAG readme to learn how to use it

Before converting your new sound to .VAG, check if it requires looping encoding with the `-sl` command

![list](https://github.com/user-attachments/assets/50a3ebeb-2ef5-4395-a31c-79f70a9495cd)

If it says looping, use the `-L` flag in AIFF2VAG

![new_horn](https://github.com/user-attachments/assets/c82019e1-356c-467d-9747-04d7254d7ec3)

### 3. Import the VAG back into the hd/bd files

Rename your new .VAG file according to the file you want to replace, for example `0004.VAG` to replace the 5th sound (index starts from 0)

Import it back to the same hd/bd files using the `-si` command

![si](https://github.com/user-attachments/assets/7b2b419c-588e-49f0-81f4-b290e3c3690c)

Import the `.hd` and `.bd` file with [GUT Archive Tools](https://github.com/igorciz777/GUTArchiveTools) and rebuild the game ISO (ImgBurn is messy but works, look up iml2iso for proper correct iso rebuilding)

![s_in](https://github.com/user-attachments/assets/f144761e-a5e0-46ce-839e-127c0490158a)

***