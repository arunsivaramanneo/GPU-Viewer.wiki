**1. Unable to see the Vulkan Tab?**

**Arun** - There might be two reasons Vulkan Tab is not displaying

* First Check whether your GPU Supports Vulkan and you have installed the required Vulkan Drivers
* Second,make sure Vulkaninfo is installed on your system if not, install it using sudo apt-get install vulkan- utils (Ubuntu)/ Yaourt extra-vulkan-utils (Arch)

**2. Unable to launch the application ?**

**Arun** - First try to run the application from the GPUViewer executable in the GPU Viewer master folder if it does not launch, go to Files folder, Open terminal and Type/execute python3 GPUViewer.py . If you are still not able to see the application, check pygobject is installed in python or install it using the pip command sudo pip install pygobject.

**3. Unable to see OpenGL ES information or OpenGL ES Radio Button ?**

**Arun** - Devices which doesn't support OpenGL ES will not have the OpenGL ES or the OpenGL ES Button displayed in the front-end. This normally doesn't happen, Older device like Intel 4th, 5th Gen doesn't support OpenGL ES and also if you are running Bumblebee (primusrun GPUViewer), then too OpenGL ES information will not be displayed.

**4. The Application displayed for me is not as displayed in the images here in READ ME?**

**Arun** - The Application look and feel depends on the Theme you are using. As an Example in the Screenshot in this site use Mint-Y theme (control center). The Layout changes for different Themes. Its upto the user which theme they like to use on the application, And also do note that the application may not render well in all the themes. 





