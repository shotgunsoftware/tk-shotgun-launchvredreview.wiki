This Shotgun app gives you quick access to reviewing a VRED scene with VRED Presenter from Shotgun.

# Requirements

**To use the "Review with VRED" feature set, you must have the following:**
* Using a Shotgun Toolkit Configuration with this [app](https://github.com/shotgunsoftware/tk-shotgun-launchvredreview) defined
* Using a Shotgun Toolkit Configuration with a [tk-vred](https://github.com/shotgunsoftware/tk-vred) version of at least v2.0.7. 
* VRED Presenter 2021.2 or later, (or VRED Pro 2021.2 which includes VRED Presenter)
* Shotgun Desktop or Shotgun Create installed and signed in



# How to Use

The "Review with VRED" feature is found on your Shotgun Version page as a Toolkit Action. A Version in Shotgun is a visual representation, used specifically for review. You can create a [Version during the VRED Publish process in Shotgun](https://github.com/shotgunsoftware/tk-vred/wiki/Publishing#creating-a-version).

You will only see these Toolkit Actions if you are using Shotgun integrations. To use the basic integrations, all you need to do is install Shotgun Desktop or Shotgun Create. The links to these installations can be found in your Shotgun site under "Apps".

<img width="900" alt="tk-shotgun-launchvred-action-item" src="https://user-images.githubusercontent.com/17154745/97739012-953ae600-1ab5-11eb-9cad-b9ddd6b4efa7.gif">  

Launching a Version from Shotgun will open your scene using the simplified VRED tool VRED Presenter.  

<img width="900" alt="tk-shotgun-launchvred-action-item" src="https://user-images.githubusercontent.com/17154745/97739538-56596000-1ab6-11eb-912b-c8e944b757d3.gif">

### Making Notes 
Once your Version opens, you can use the Shotgun panel to capture notes from your VRED scene. All your notes are tracked in Shotgun, making it easy to follow up on notes, and make sure all the work is addressed.  
<img width="671" alt="VRED Presenter Notes" src="https://user-images.githubusercontent.com/17154745/97749715-ece14d80-1ac5-11eb-9d00-66a0b9678dd1.PNG">



If you don't have VRED presenter installed on this computer you will see an error like this. Shotgun looks at the windows registry to determine the VRED install location.

<img width="747" alt="VRED Presenter Missing Dialog" src="https://user-images.githubusercontent.com/17154745/97744998-902e6480-1abe-11eb-83ed-fcceaf138902.png">


# Troubleshooting
Because Toolkit Actions use a desktop link to your web browser, its possible you will run into issues.

### Enabling the Menu
If you see this image, that means your desktop toolkit environment is not running. Do you have Shotgun Desktop or Shotgun Create open? If not, start one of those apps and try reloading the page. 

<img width="420" alt="Enabling Actions" src="https://user-images.githubusercontent.com/17154745/97746552-df759480-1ac0-11eb-8e4b-ef5f4c11226b.png">

### Retrieving Actions
If you see this image, that means Toolkit is still caching your menu items. The first time you try to use these may take longer then normal while the cache is generated. Once the items are cached once, they should re-appear much quicker.

<img width="454" alt="Retreiving Actions" src="https://user-images.githubusercontent.com/17154745/97746549-dedcfe00-1ac0-11eb-8533-cb0b5d7a715a.png">


