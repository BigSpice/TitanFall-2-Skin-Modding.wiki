ALL CREDIT GOES TO ALICE FOR MAKING THIS

Firstly this wont be talking about how to get the models or textures out of the game, there’s other resources for that already.  And if anything is not clear or you encounter issues that I did not cover either ask me on discord or google it. AIice#5916

***

**THE BASICS**:

It should be common knowledge that the guns we use in game are models and these are made up of a lot of points called vertices and these are connected trough edges which then come together to for individual faces. 
This is a cube I made in Maya, note that for our usecase it is irrelevant wether u use Blender, Maya, 3dsmax or any other modeling tool. 
Why is this relevant? Well I said these are the basics and as with anything else if you know how something works it’s much easier to work with. If u know this skip ahead ofc.

The Yellow Square is a selected Vertex.
 
![image](https://user-images.githubusercontent.com/67673778/159492952-38214457-b5e1-486b-9d38-e19e7d86d5cb.png)

The orange lines are the Edges connecting to it.
 
![image](https://user-images.githubusercontent.com/67673778/159493051-9e2eeb11-c52a-43e8-ac26-216c80027b92.png)


And this is one of the Faces.
 
![image](https://user-images.githubusercontent.com/67673778/159493163-188c4e95-9979-4c60-b822-c55dec01a965.png)


As u can see this cube is completely grey, in game we want more detail and colour to it obviously so how does that work. Well you probably know what Textures are. 2d images describing an objects colour in certain places and other properties that I will explain later. 
To define how the pixels information of the 2D image gets to the 3D object the individual faces are laid out onto a flat surface. This is called its UV layout.  

![image](https://user-images.githubusercontent.com/67673778/159493282-c4888a00-7b4f-40d2-8e60-7c9bba6af443.png)


This funny penis u see is the cubes standart uv layout, but it doeosnt have to be, u could also change it up and have multiple of the sides take up the same space to apply the same texture to those areas. Bits outside of the 1:1 space get the same texture applied to them so it’s the same but out of the way. Note that we cannot edit UVs in titanfall without editing modelfiles so go annoy libberty about that.

So with these out of the way we can talk a bit about the workflow now.

***

**PREPING FOR TEXTURING**:

Once you have all your files that u want to use from the game extracted, those being the ptpov_weaponname for the model and all the guns textures, you should open the modelling software of your choice and fix a few things to make working with it later on easier. 
 
![image](https://user-images.githubusercontent.com/67673778/159505392-ecaa7614-f112-47a3-a9ec-ba775bcfc06c.png)


So with the charge rifle imported (ptpov_defender_v_defender in files) it is already obvious that its rotation is wrong. This is due to certain programs having a different order in its axis and as you can see it is already rotated by -90° so in my case I just need to set this to 0.

![image](https://user-images.githubusercontent.com/67673778/159505952-d1ac19c6-ce88-4377-a448-2236ca723e61.png)

 
Your gun will most likely disappear when u rotate it like that as it does not rotate around its centre of mass which will be fixed in a bit although this is optional. You can also see that its Scale is at 100, the reason for that is similar to the one for the rotation. While this does not matter for Substance Painter it is still best practice to work as cleanly as possible.
 
Depending on what you did in Legion your files might come with a rig/bones or have all detached faces and so on, I wont cover all those cases but with some understanding of the software you use it should be easy, if tedious, to fix these. Make sure to not actually edit your model itself as these changes will cause issues if you don’t want to bring that model into the game as well.

The next relevant step is a little bit more hidden but looking at the UVs it becomes more obvious. (I had to switch to my Hemloks file as this issue did not occur with the charge rifle.) 

![image](https://user-images.githubusercontent.com/67673778/159506553-7a8931c2-0c6b-42f3-81d9-3836ed377b0d.png)


Here I have selected a face UV shell that is taking up all of the 1:1 UV space, this comes with the models as another issue trough conversion. 
 
![image](https://user-images.githubusercontent.com/67673778/159506780-17bc141b-f3f3-41de-a4a7-d85f74286174.png)


Focusing on it in 3D view shows that it’s a one unity big quad inside of the gun. Simply delete it as this taking up the entire UV space will cause issues.
Here it would also be optional to move the Magazine of the gun (if it has one) outside of its holder, depending on whether you care to access the bullets and the part of the magazine inside of the case. On some guns the Magazine might clip into the part of the gun that holds it in. Simply move it a bit to fit. If it’s actually larger then the opening you can thank respawn. 

Now Export it and open Substance Painter. Make sure to Export as an .fbx as its pretty lossless compared to .obj. You can think of this like .jpg and .png just more complicated.

***

**SUBSTANCE**:

Firstly go to file and make a new Project. 
 
![image](https://user-images.githubusercontent.com/67673778/159507049-43fe441e-d7da-4ee4-abeb-01e861948517.png)


In this windows we need to first select the Template, there is many ways of creating the same effects and in the case of Titanfall or Source (im not sure honestly) the one used is Specular Glossiness. Next select your fbx file, set the document resolution to what is used in game, that is 2k for most guns however some like the wingman actually use 1k resolution on their textures, however if u want to you can still make 2k resolution textures for guns like the wingman elite. (If you do not know what resolution to use, feel free to ask in #skins-chat) The problem here would then be that it takes a greater amount of performance even though the base games resolution would have looked fine. Here you can now just click on ok to import your model.

You should save your project now to actually not just have an unnamed project and frequently later on. There is autosave but u shouldn’t rely on it. Depending on your hardware's power substance might crash at seemingly random points so you might loose a good bit of progress.


The next important step is baking your mesh maps. On the right you can see your layers and next to it are your texture set settings.
 
![image](https://user-images.githubusercontent.com/67673778/159507311-d8f81eab-9940-4d36-996f-7210c3fbe6fd.png)


If you don’t see the textures set settings window you need to open them further on the right.
Scrolling down a bit you can see your channels. Click the plus to add ones called emission and ambient occlusion. You should not remove anything if you have used the right Template.

![image](https://user-images.githubusercontent.com/67673778/159507363-e7aa40ec-3716-4f01-a0fb-4817abff65d0.png)


Scroll down a bit and click on bake mesh maps.
Uncheck ID, set the output size to 2k and that’s all you rly need to do here for Titanfall skins.  

![image](https://user-images.githubusercontent.com/67673778/159507519-f9dc0d4f-12d1-4ea9-bec9-f76780b26b76.png)
Click either bake your guns name or bake selected. Wait for it to compute all your texture maps.

***


**GENERAL UI**:

![image](https://user-images.githubusercontent.com/67673778/159508026-854be166-7742-4e91-a60a-a7f3bd7edc35.png)


On the left there is your 3D View, on the left your 2D UV layout, by pressing f2 or f3 you can isolate either one and go back to both with f1. On the right you can see your layers with all respective options and right bellow the properties of your selected item. At the bottom you can see your assets, these are presents of Smartmaterials, materials, textures, masks, brushes, generators and alphas. Importing your own is possible for all of these. And on the left you can see your tools like brushes stamps and so on. In your 3d or 2d view at the top right you can see a dropdown in which you can isolate individual channels of your materials, like colour, normal, glossiness, the ones substance has generated like world position and also things like your current mask.

***

**MATERIALS EXPLAINED**:
So to begin with the reason you are here, in you at the top of your layers window are multiple Symbols. Most relevant are the folder to create well folders. The fill layer, there is almost no reason to ever use paint layers, you mask creation button and your effects dropdown. 

If you are planning on using maps from the base game (which you should atleast for the Normal map, Ambient Occlusion (AO), and most of the emission (ilm but its only called that in source) and some others if u want to keep parts of the guns normal look) it’s good to put each one on a separate fill layer and then playing these into a folder so you are able to manipulate individual parts.


Now ill cover what which texture map does.
diffuse or base colour:
It simply defines the RGB value of a given part of the gun and nothing else.

![image](https://user-images.githubusercontent.com/67673778/159508517-ded0c8f6-9765-44b3-8d71-e20c7fa2f0d0.png)

 
Glossines(sometimes roughness is used instead however the two are not the same):
Defines how shiny or matt parts of the guns are, make sure to not have perfectly flat values for your material as nothing is ever perfectly even, even if u want to make a really smooth surface make sure to have extremely subtle imperfections, this is just how realism works and since none of you will make their own models a realistic style just fits best. Brighter = shinier.

![image](https://user-images.githubusercontent.com/67673778/159508619-16565676-8e7c-42d5-bb9e-b28fb49edc1b.png)

 
Emission or Illumination (this time they are interchangeable):
Makes parts of the gun glow, the brighter the value the brighter the glow, it doesn’t replace any colour underneath, be careful as Titanfall has bloom and it can get out of hand fast. Without bloom emission looks a bit worse.
 
![image](https://user-images.githubusercontent.com/67673778/159508710-dc07f220-141c-4a9c-a8d1-b8c7a95b52b5.png)


Ambient occlusion:
Just places that are supposed to be darker cuz less light could bounce back to the camera, so basically baked shadows.
 
![image](https://user-images.githubusercontent.com/67673778/159508794-4bf74615-8040-4ae7-958f-6912952c3413.png)


The normal map:
This is a complicated one. The one you get out of the game is green, we cant use it in this state, you gotta go into photoshop or something similar to flip its blue channel. Its currently only red and green channel to reduce filesize, the blue channel can thus be calculated at runtime as it is dependant on the red and green channels so once you are done with your texturing you should make the blue channel all black again. In blender there is a shader that correctly calculates the blue channel and there’s probably tools online, the imperfections by just making it all white in photoshop aren’t too noticeable though so I did not bother finding out.

The normal maps purpose is to make light reflect differently of a surface then it would with the actual angle to the Lightsource of that surface. So to save performance and aovid capturing every little detail with geometry, you can instead have a flat face and create the illusion of a screw through the normal map.
  
![image](https://user-images.githubusercontent.com/67673778/159508927-3c342064-ccaa-45b8-9ff2-50689a06d83c.png)
![image](https://user-images.githubusercontent.com/67673778/159509010-b2c6ac97-9dbf-4336-8788-3aae7b22f303.png)


Specular:
It basically defines how metallic a part of the model looks, if u don’t want something to look metallic at all leave it at its base value, want a purple metal, change the diffuse for all parts where it should have that property to black and then set your spec to that purple. Specular is actually RGB even if it might not look like it in this example.

![image](https://user-images.githubusercontent.com/67673778/159509204-f1ae7ef7-c5c3-4b30-a50a-7db21440a756.png)


Height:
This is not a map you get from the game however it is essential to correctly add normal information. Its also black and white and if you want a part of the gun to protrude more outwards it should be brighter then 0.5 luminance or if u want something to dent in it should be darker then 0.5 luminance. 0.5 is the base value and luminance is a pixels brightness.

![image](https://user-images.githubusercontent.com/67673778/159509293-3389815c-1a72-41c5-ab31-34b3fdfe8696.png)


***

**HOW TO USE SUBSTANCE**:
You usually start of by thinking of a design and then creating a fill layer, changing its attributes to resemble some basic aspect like, for metal you could create something grey in spec and have a bright value in its gloss spot to make it very shiny, these values are set in the properties under your layers. Then you should create a folder that you place that fill layer in, add a mask, masks are more see trough on brighter values and more opaque on darker values. In that mask you add a paint effect under your effects dropdown.
 
In this paint you can now easily edit the mask and define on what parts of the gun you want your folder to be visible, you can edit the mask directly but this is hard to manipulate or change later so id advise against that. The easiest way to restrict your materials to certain parts is to go all the way to the left of substance, and then the 4th tool from top called polygon fill will be useful here. You can select between polygon and triangle fill, as all models extracted from engines are already triangulated these are effectively the same, the UV chunk fill which selects your individual continuous UV shells that you clicked on, visible in the UV view, or your object fill mode you are currently working on an whole Model but it is still made up of individual surfaces which are not connected, and these are what you are selecting here. 

In that created folder u can now place a different fill layer on top and add a mask again. Now this is where the real fun begins as I will now explain all the different ways you can add effects on top of each other to create more realistic looking materials.

You could add a fill effect and then go into your assets browser/shelf, to the grunges section, take one that fits and drag it into the grayscale slot, now u can change settings in that grunge to change how it affects the mask and lower the effects opacity in general, if you are familiar with layer modes in photoshop these can be changed in your mask where your fill effect was applied as well. 

You could also add a generator to get your mask to only affect places where your AO is stronger or your do the same with curvature of thickness or to get a 3d gradient. 

In your shelf you can also see a section for smart masks, these are a collection to of premade masks to help you speed up your workflow for creating certain effects like dust or edgewear.

You could also add a Filter on top of your already existing stack in that effects stack to add for example a blur, or slope blur which is good to chip up textures or stylize them, or adding a sharpen.

You can add levels to have some great control over the luminance of your mask.

And you can add all of these things and many more together to create great textures, or fuck up everything and want to die.


***

**CLOSER AND LINKS**:

I have only covered the surface of this and you can go way more in-depth, as with everything there are great guides on YouTube and they apply to this even if they are using different channels or something like that. Google and find more out for yourself.
Here are some examples.

https://youtu.be/RQ-hRk0WHJ8

https://youtu.be/a4dURVZEi3E

https://youtu.be/0uKH4S7QD44

https://www.youtube.com/watch?v=_j27AS0VQOw

https://www.youtube.com/watch?v=Zty1TjIOg5w&t=218s

https://substance3d.adobe.com/documentation/spdoc/substance-3d-painter-20316164.html
