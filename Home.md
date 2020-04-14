Welcome to the bees-applications wiki!

There are two different applications : one to detect the coordinates of the bee in each frame of the video ; and an other to calculate some parameters like the optic flow or the speed of the bee.

#  Coordinates calculus
![Image of the application](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/coordinates1.png)

## How to use it
To use it, simply open the app _gui.mlapp_ which is a gui application that allows you to get the consecutive positions of the bee in each frame of a video.

### 1. Setting experimental parameters
They are set by default. Changing them will impact results of each selected experience. The _Square size of CheckerBoard_ parameter is the width of a square from the calibration pattern.

### 2. Selecting calibration images
Just select the folder where calibration images are.

### 3. Selecting experiences
Select all the folders which contain images from the experiences. You can select as many experiences as you want by pressing the _Select a new folder_ button. Results will be saved in a _coordinates.mat_ file in each folder of associated experience.
In case of error, you can remove the last experience added.

### 4. Launching the calculus
Just press the button.

## How it works
### Algorithm
In summary, the algorithm will subtract an image with its previous one and binarize the result. Then, it will search the spot which appeared due to the bee move to identify its location.

For the first image, the algorithm will search the entrance hole (3 possible), by searching the biggest spot in the 10% right part of the image (where the entrance is). If it finds a unique spot, it selects it. Else if it finds more than one spot, it selects the biggest only if it is larger by 90% comparing with the second biggest spot. If the algorithm cannot find a spot, it asks the user to select it.

The same procedure will be made for each image that follows, but with two differences. First, if the algorithm cannot find a difference between an image n and an image n+1, it will try with the image n+2. Secondly, the algorithm will only consider spots in the region around the previous identified position of the bee. That area of search is defined thanks to the bee' speed parameter that can enter the user.

All these conditions help to automatically detect the bee, without asking the user's help every time.

### General advice
* **Calibration**

![Where to place the calibration pattern](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/coordinates2.png)

It is recommended to take six photos of the calibration pattern put in different spots. If the mirror are visible, take care of the reflection that may involve errors in the automatic square detection.

* **Luminosity of the images**

For a better detection of the bee, the luminosity of the image must be high enough to allow a clear distinction of the insect from the background.

* **Scale : height of the floor**

The scale is calculated by the _parametersRemoveDistorsion.m_ function.
The height must be measured as show in the picture.

![Measuring the height](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/coordinates4.png)

#  Trajectory Analyse
![Image of the application](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/analyse1.png)

## How to use it
Again, simply open the app _guiAT.mlapp_ which is a gui application that allows you to analyse coordinates acquired thanks to the previous tool. It will calculate speeds according to horizontal and vertical axes ; ventral, dorsal and laterals optical flows ; and splay angle.

### 1. Setting the experimental parameters
They are given by default and will impact the results. Formulas are give at the end.

### 2. Selecting the experiments
You can select as many experiences as you want.
For each experience, you must choose its type: CC (without mirror) ; MB (only a bottom mirror) ; MH (only a top mirror) and MM (both mirrors).

The location to choose must be in the format: _...\X\ExperienceType\InsectNumber_.
Data calculated will be saved in the repository _X_ under the name _ExperienceType_InsectNumber.mat_.
The fill will contain a structure _ExperienceType_InsectNumber_ as shown in the next image.
![Structure of the data](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/analyse2.png)

### 3. List of selected experiments
After adding an experiment, the list will be updated and you can remove the last experience selected in case of error.

### 4. Launching the calculus
Just press the button.

## Calculus made
Considering n samples, with an sample time Ts.

### Speeds
* For samples **1 and n**

![Formula 2](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula2.PNG)

* For samples **2 and n-1**

![Formula 3](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula3.PNG)

* For **others samples**

![Formula 4](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula4.PNG)

We use a filtered mean on 4 values.

### Height of the insect, from its point of view

![Formula 5](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula5.PNG)

* **Case MH**

No changes of _floorAltitude_.

* **Case MB**

![Formula 6](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula6.PNG)

* **Case MM**

Not relevant

### Optical flows
* **Ventral**

![Formula 7](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula7.PNG)

* **Dorsal**

![Formula 8](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula8.PNG)

* **Laterals**

![Formula 9](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula9.PNG)


### Splay angle
We consider the insect centered. So SL = SR = S.
![Formula 10](https://github.com/rm1720/bees-applications/blob/master/Images-wiki/formula10.PNG)