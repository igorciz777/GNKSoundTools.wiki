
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

### 3. Extract VAG files

You can extract the BGM files into the Sony VAG format by using the `-ev` command

Main use is for playback (MFAudio doesn't support stereo VAGi files, so you will need to manually change the interleave to 1000 or 2000)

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

**Note:** When you switch settings and files in MFAudio around it sometimes generates garbage; if imported music doesn't play ingame than that could be why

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

# Extracting Sound Effects
### TODO
# Importing Sound Effects
### TODO