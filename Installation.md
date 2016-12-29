# Installation Instructions

These instructions cover how to install Carla.  These instructions assume that you're using Eclipse Neon for Java Developers as your IDE.  We won't cover the installation of Eclipse, but you can find lots of resources on the web for this task if you get stuck.

## Installing the Dependencies

If you've taken a look at the Carla [dependencies](https://aaronpowers10.github.io/Carla/), you'll notice that it depends on Booker, so we'll need to install both to work with Carla.  Instructions for installing Booker can be found [here](https://github.com/aaronpowers10/Booker/wiki/Installation).  After installing Booker, continue with the steps below.

## Getting the Source Code from GitHub

1. Navigate to the Carla GitHub [page](https://github.com/aaronpowers10/Carla).  
2. On the right side of the screen, select the **Clone or download** button and select **Download ZIP**.  
3. Once downloaded, extract the **Carla-master** folder and note where you save the folder.  

## Importing into Eclipse

1. After opening Eclipse, select **File -> Import**.  
2. In the **Import** dialog, expand the **General** folder, select **Existing Projects into Workspace**, and select **Next**.  
3. In the new dialog, select the *Browse* button,navigate to the **Carla-master** folder, and select it.  
4. In the **Projects:** list, make sure that the Rufus project is selected and select **Finish**.  

The Carla package is now ready to be used in Eclipse and has full access to the Booker API.

## Other Methods

We only covered one installation method which creates a static copy of the projects on your machine.  Those more familiar with Git may prefer to install as a Git project to keep up with the latest updates.