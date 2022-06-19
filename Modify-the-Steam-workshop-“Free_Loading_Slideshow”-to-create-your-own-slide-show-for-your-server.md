# Another How To
Follow these steps to create an individual loading screen slide show, based on the Steam workshop “Free_Loading_Slideshow”, designed by R0Lu ([2797818889](https://steamcommunity.com/sharedfiles/filedetails/?id=2797818889)).

## Preparations

### Setting up your local working folder
Create a new folder on your local PC drive like “My DayZ working directory” and a subfolders like “My public key”.
In that folder you will put your public key (the creation of that will be described later) and a content folder for your workshop (including the “wallpapers” as PNG and EPP files, etc.). The public key will only be needed by servers running your workshop. Due to this should only be you, you do not need to publish that key.

![image](https://user-images.githubusercontent.com/1233021/174242515-715a29dd-2892-4726-b112-036c77f26bae.png)

Create a folder that will hold your private key (to be used for any of your workshops)

![image](https://user-images.githubusercontent.com/1233021/174242608-6dfb13e0-d04f-4312-aada-17bbabc13002.png)

Within the folder “My_loading_screenshow”, create the following structure:

![image](https://user-images.githubusercontent.com/1233021/174355110-df4886dc-a8b3-450c-a40b-6c97b994e9a1.png)

Create another folder, which will become the folder to be published (in my example: @DC_LSSS – **D**ove**C**ote **L**oading **S**creen **S**lide **S**how):

![image](https://user-images.githubusercontent.com/1233021/174242642-6402f8fb-62b8-4d76-a92a-8034390dd574.png)

### Create your images
Use a graphic tool (like [Paint.NET](https://www.getpaint.net/index.html)) to create a set of images (you will find free images on the web) sized 2560x1440 (1440p)!

![image](https://user-images.githubusercontent.com/1233021/174242783-a60de067-e438-4a20-93b0-05444f7fe829.png)

Save the images as PNG-files in the image subfolder in your working directory “My_loading_screenshow” you created earlier:

![image](https://user-images.githubusercontent.com/1233021/174242809-41579b36-93f9-4a2a-9d02-1792e32acf4f.png)

***

### Install DayZ Tools
To a) convert the PNG files into EPP files, and b) to create and publish your own workshop, you must use the DayZ Tools.

1. Install the DayZ Tools via your Steam client.

1.1. If you cannot find that application for installation, you must select “tools” in the Steam menu:

![image](https://user-images.githubusercontent.com/1233021/174242884-0c352413-23de-49ed-856a-064e9069d726.png)

2. Start the DayZ Tools, select “Play DayZ Tools”, click “Play”

![image](https://user-images.githubusercontent.com/1233021/174242998-d63b860d-8dc9-4be4-8d0e-733047db9d9b.png)

3. The first tool we need is the Workbench. As you can see in the screenshot above, the Workbench is not installed. As of some discussions on Steam the cause is of a version conflict. So, you must do the following (only once):

3.1 Put a copy of the entire DayZ Tools-folder inside your main DayZ-folder. 

3.2 Inside that copied folder go to bin, then workbench and run workbenchApp.exe:

![image](https://user-images.githubusercontent.com/1233021/174243158-737be389-b870-4671-8a4b-476cc5c5fe0e.png)

![image](https://user-images.githubusercontent.com/1233021/174243209-29e523a4-bf4c-4c83-ab66-38e663f38e71.png)

![image](https://user-images.githubusercontent.com/1233021/174243222-57662ec9-f8b2-4aed-a921-5a07add3ed08.png)

4. Click on “Workbench” in the menu ribbon and select Options:

![image](https://user-images.githubusercontent.com/1233021/174247061-0c626a4f-db01-43a0-a675-c8e8ace70b15.png)

4.1 To set the source data directory just click on the three little dots and select the folder you just created.

![image](https://user-images.githubusercontent.com/1233021/174247135-f1be9aee-11ab-4bf2-8d62-daa8813e033c.png)

![image](https://user-images.githubusercontent.com/1233021/174247170-c5b302f7-83b6-48ee-bc43-62be1fadf3cd.png)

![image](https://user-images.githubusercontent.com/1233021/174247187-ad3cb933-7abe-4705-9572-5ebf5a11889e.png)

4.2 Hit “Yes” to restart Workbench and open the folder structure down to “Images”:

![image](https://user-images.githubusercontent.com/1233021/174247249-19444f8b-08de-47ba-86e2-ededf13fb7c8.png)

### Convert the PNG to EDDS-files

1. Double click on the first PNG-file to check if it is ok (and a PNG file!!!)

![image](https://user-images.githubusercontent.com/1233021/174247658-d1c1067f-07eb-4633-b760-592e5eef08c5.png)

2. Select all (in my case 3) files and press the right mouse button, select “Register resource and import (3)” (the number in the bracket shows the number of selected files 😉)

![image](https://user-images.githubusercontent.com/1233021/174247703-155516f3-ae01-4ad2-9696-68528c90961e.png)

![image](https://user-images.githubusercontent.com/1233021/174247717-a6d481ff-863e-4c3c-af46-dbd60e727620.png)

![image](https://user-images.githubusercontent.com/1233021/174247727-a9a3179e-168e-4c21-abfc-f1d3bb1693c8.png)

3. Exit the Workbench.

4. You will find the edds- and edds.meta-files (the meta files can be deleted) in your working directory:

![image](https://user-images.githubusercontent.com/1233021/174247801-929a8bd6-6c2d-41bc-a919-d85324a51ca8.png)

### Subscribe and load the workshop “Free_Loading_Screenshow”

1. Subscribe to the workshow “Free_Loading_Screenshow”.

2. Find the location of the workshop on your PC.

2.1 That should be <your_gaming_drive_and_folder>\steamapps\workshop\content\<some_numbers>\

![image](https://user-images.githubusercontent.com/1233021/174247952-69fb312c-c1e4-4133-bacc-0533d3e25604.png)

3. Inside that folder you will find all installed workshops, named by the workshop number.

4. To find out the number of the desired workshop (Free Loading Screenshow), you must press the “share” button in the Steam client within the workshop’s description page:

![image](https://user-images.githubusercontent.com/1233021/174247998-8274b710-648d-4baf-ae1b-325803cdde30.png)

5. Open your Explorer and go to that directory

![image](https://user-images.githubusercontent.com/1233021/174248038-3e034b69-2b5f-4022-9907-7acb4a9c30b5.png)

![image](https://user-images.githubusercontent.com/1233021/174248050-e457d58b-d3b7-450f-95fd-2e48eafb03c2.png)

6. Next, you must open a pbo-file.  Download a pbo-manager to open the pbo file, like the "PBO Manager x.1.4 beta" (my trusted site: https://native-network.net/downloads/file/6-pbo-manager-v1-4-beta/)

![image](https://user-images.githubusercontent.com/1233021/174248130-1fb12c4f-873a-4e84-a71f-a2ec9ef4b161.png)

7. Install the PBO Manager.

## Setup your workshop

Open the “Free_Loading_Slideshow.pbo” 

![image](https://user-images.githubusercontent.com/1233021/174248079-6f5d48f8-1764-4322-9a37-3400aa45f3ae.png)

![image](https://user-images.githubusercontent.com/1233021/174248244-c872b558-7a50-4dbc-8508-151aff3b5153.png)

***

### loadingscreen.c

1. Open the file “loadingscreen.c” file (I am using [Notepad++](https://notepad-plus-plus.org/downloads/))

![image](https://user-images.githubusercontent.com/1233021/174356689-373a9abf-60b8-4f4c-a1ff-bd1b1581a131.png)

![image](https://user-images.githubusercontent.com/1233021/174248291-ba8c89e0-0808-41f0-a43b-211c949229f3.png)

2. Notice the selected characters: “Free_Loading_Slideshow”. You can change that to your own naming (like I did: “My_loading_screenshow”) but remember to change it consequently in both files AND name your working directory by that name, too!

3. Copy/Paste all lines to a new c-file named "loadingscreen.c" in your working subdirectory “3_Games”

4. Exchange “Free_loading_Slideshow” with your mod name (same as above in the cpp file).

5. Exchange the folder name \\data  with \\images (or whatever you named that folder) 

6. Exchange the edds-filenames with the ones you created earlier: Loading_01.edds => loadingscreen_namals_01.edds

7. Delete the lines you do not need

8. And, yes, you can exchange the name of the Array with something nice like "MyLoadingScreenArray" :-)

![image](https://user-images.githubusercontent.com/1233021/174342047-4c9fbe7d-ac96-4366-9e61-e8cafd7fd407.png)

![image](https://user-images.githubusercontent.com/1233021/174248421-98b6e7d1-3d9f-40ac-a21d-33dd2bec7386.png)

8. Save and close that file.

![image](https://user-images.githubusercontent.com/1233021/174248467-46cc9cb5-76e7-4724-98fd-6401f3c2ccb7.png)

***

### config.cpp

1. Open the file "config.cpp" in the PBO Manager

![image](https://user-images.githubusercontent.com/1233021/174254801-7324acc4-9f80-4164-ab06-9b8a134cbd76.png)

![image](https://user-images.githubusercontent.com/1233021/174254863-eb6e436b-acbd-4586-931a-484b16e87e58.png)

2. Create a new file “config.cpp” (C++) in your working directory.

![image](https://user-images.githubusercontent.com/1233021/174254905-d72118da-3916-4fb4-bfc7-5a5cf5948050.png)

3. Open the new file “config.cpp” and copy/paste all line from the original “config.cpp”.

4. Exchange all entries “Free_Loading_Slideshow” with the name of your directory (in my case: My_loading_screenshow”)

![image](https://user-images.githubusercontent.com/1233021/174254982-570c5e5f-8e3e-4de9-980b-d488e0004c5f.png)

5. You can edit the author to your name/alias. Leave the credits to Drox and R0Lu

6. Save and close that file.

### ls_mask.paa

**Drag and drop** the file “ls_mask.paa” from the original pbo file via the PBO Manager to your folder with the images

![image](https://user-images.githubusercontent.com/1233021/174248737-537725b3-e07f-49b6-9672-8c54027e24d2.png)

![image](https://user-images.githubusercontent.com/1233021/174248744-9c537002-ef40-433d-ae3c-47470c5b7555.png)

(You can delete the PNG files, or move’m to another folder)

Congratulations! You just created all files needed to go on with the next steps of creating your workshop.

![image](https://user-images.githubusercontent.com/1233021/174248821-032a826b-173e-4334-ba21-405b01fe995b.png)

## Addon Builder

Now, we will create the addon file, which is the file the server and client needs to run the workshop.

1. Go to the DayZ Tools and select “Addon Builder”

![image](https://user-images.githubusercontent.com/1233021/174248909-856c76eb-cd45-4f07-85d1-50a59a143b58.png)

![image](https://user-images.githubusercontent.com/1233021/174248919-2889f82c-b6ec-4986-8e45-a7426b20fee6.png)

2. Select the source directory:

![image](https://user-images.githubusercontent.com/1233021/174248947-b67db7b3-4f84-44c1-a9bf-0e71c448d417.png)

3. Create and select the addons destination folder (the @-folder)

![image](https://user-images.githubusercontent.com/1233021/174248989-7efb8916-0f06-440e-a156-9267cfbeef46.png)

![image](https://user-images.githubusercontent.com/1233021/174248999-09bc0b85-bde8-4d87-912d-48b239d08b0d.png)

4. Deselect “Binarize” (this is not a must!)

![image](https://user-images.githubusercontent.com/1233021/174249073-1c48647d-f905-40c0-817d-b2f62ac51ce1.png)

5. Press PACK  
![image](https://user-images.githubusercontent.com/1233021/174249105-ea4394b6-49f5-4e76-8249-2859e32b7aa1.png)

6. Press OK if the build was a success.

![image](https://user-images.githubusercontent.com/1233021/174249275-32678e2a-3edf-42c8-8a7c-ad539256e858.png)

7. Your pbo-file has been created:

![image](https://user-images.githubusercontent.com/1233021/174249299-2cfb2e2c-2787-4c88-8a6c-d76e9dae0f4f.png)

![image](https://user-images.githubusercontent.com/1233021/174249307-afbb0272-eeba-42ce-8d5b-58cc52adcd63.png)

***

## Sign your workshop

### Create your own private and public key

If you currently do not have a private key for Steam workshops, you must create that one (only once).

1. Start DSUtily in the DayZ Tools

![image](https://user-images.githubusercontent.com/1233021/174249411-9337d76e-3b70-49ae-923e-0e3ae42cb0ce.png)

2. Create a new folder somewhere secure. This will hold your new private key, which you **NEVER SHOULD SHARE**!

![image](https://user-images.githubusercontent.com/1233021/174249457-37f80221-9f30-48df-930f-48b9fdb863bf.png)

3. Create a private key by pressing the N next to “Private key” under Options:

![image](https://user-images.githubusercontent.com/1233021/174249497-599ef6ff-9728-460c-b27f-9c3ecd57f947.png)

4. Select the folder you just created (the private key folder) and press “Create key”

![image](https://user-images.githubusercontent.com/1233021/174249532-d4f20f0e-99e2-4e13-854a-9b6034d74711.png)

![image](https://user-images.githubusercontent.com/1233021/174249543-61e3cac8-f540-4454-8a29-aa63ca7853ba.png)

![image](https://user-images.githubusercontent.com/1233021/174249551-4f97d012-e3f5-4359-a993-c65f9d4f3f84.png)

5. Move the public key “JustAnExample.bikey” to your folder “My public key”. That key is for distribution with your workshop files.

![image](https://user-images.githubusercontent.com/1233021/174249589-1c77d7c8-7570-4197-8043-3090739152e3.png)

6. Back in the DSUtil you now select the source directory (which is the folder holding your new pbo file):

![image](https://user-images.githubusercontent.com/1233021/174249618-46b0f1ab-20ed-496e-9ec3-dbbf9d067462.png)

7. Press “Process files” 
![image](https://user-images.githubusercontent.com/1233021/174249650-8140370b-983d-44f4-a770-00f95844ea03.png)

![image](https://user-images.githubusercontent.com/1233021/174249667-768710a4-1e51-4809-9337-0ea8e806b519.png)

Select "Yes" (“Ja” 😉)

![image](https://user-images.githubusercontent.com/1233021/174249709-0c86bf21-e955-4b77-b090-c68abd6847ad.png)

8. Your workshop has been signed!

![image](https://user-images.githubusercontent.com/1233021/174249737-bd1a9d0b-d364-4317-a8a1-54b767884e34.png)

9. Put a notice file into the workshop folder stating this is a non-public mod and can only be used with your server(s).

![image](https://user-images.githubusercontent.com/1233021/174249789-78b5ae26-7f05-429e-9f41-5214c04be9e1.png)

***

## Publish your workshop on Steam

To publish your workshop, you must us the Publisher in DayZ Tools.

![image](https://user-images.githubusercontent.com/1233021/174249848-c0885d39-eae4-48c8-9c03-3faab38776be.png)

![image](https://user-images.githubusercontent.com/1233021/174249860-0969a09d-faef-424a-b9f0-b6af83b5b45d.png)

1. Give your workshop a name (most creators are using a prefix like an alias). Set the visibility to Private, Friends, or Public.

2. Select the Mod content folder by clicking on the orange folder icon:

![image](https://user-images.githubusercontent.com/1233021/174249902-0831c782-c356-4eb7-a5fa-1c08f200bf19.png)

3. You can add an image for your workshop, e.g. one of the PNG files you created earlier.

4. Enter a description, and in the case of a change some change notes, select the “I agree with Steamworks license” and press PUBLISH

![image](https://user-images.githubusercontent.com/1233021/174249941-c23f0356-73d3-4e06-ba0a-9d828a8b6f74.png)

![image](https://user-images.githubusercontent.com/1233021/174249962-e657902b-ae50-4818-a529-80a992592ffe.png)

![image](https://user-images.githubusercontent.com/1233021/174249969-4f7973dd-7b69-4237-88f9-cf80dc24aa28.png)

5. Your workshop will show up in Steam under DayZ workshops:

![image](https://user-images.githubusercontent.com/1233021/174250000-9f9f195e-2fb6-47ae-bc8c-d9e78e81c85b.png)

6. Notice the id of your new workshops (e.g., in the share-menu)

![image](https://user-images.githubusercontent.com/1233021/174250067-466a9a28-4aa8-4587-840f-f9f38a60bc9f.png)

***

## Install the workshop on your server

For the “installation” of your new workshop you must copy the content to your server.

For that purpose you need a tool like FileZilla.

1. Connect to your gaming server

2. Find your source directory (which is the workshop you just uploaded):

3. On the destination (your gaming server’s filesystem) open the folder for the workshops (in my case: dayzstandalone):

![image](https://user-images.githubusercontent.com/1233021/174250180-3ba8f73b-4e9c-4be0-b6f7-76ded1c2401e.png)

4. Right-click on the workshop folder you want to upload:

![image](https://user-images.githubusercontent.com/1233021/174250213-dc6980af-e62e-4295-8c74-4cc15459a558.png)

5. Copy your public key to the keys-folder on your server.

5.1 Select the folder with your public key on the source side:

5.2 On the destination side open the keys folder

5.3 Right-click on the public key file and upload it:

![image](https://user-images.githubusercontent.com/1233021/174250274-335c0b5f-95df-43c0-a4a3-39051845b8f1.png)

6. Go to your server dashboard (in my case: Nitrado) to add the new workshop to the loading parameters.

@DC_LSSS;  <= **Do not forget the semicolon as the last character!!**

![image](https://user-images.githubusercontent.com/1233021/174250371-aa75ff48-a710-4c1f-83a9-37c2abdeb25c.png)

7. Save your changes.

8. The change will be implemented at the next server restart.
