######1. I ran the GPU Viewer but unable to see the Vulkan Tab?

Arun - There might be two reasons Vulkan Tab is not displaying

* First Check whether your GPU Supports Vulkan and you have installed the required Vulkan Drivers
* Second,make sure Vulkaninfo is installed on your system if not, install it using sudo apt-get install vulkan- utils (Ubuntu)/ Yaourt extra-vulkan-utils (Arch)

######2. Unable to launch the application ?

Arun - First try to run the application from the GPUViewer executable in the GPU Viewer master folder if it does not launch, go to Files folder, Open terminal and Type/execute python3 GPUViewer.py . If you are still not able to see the application, check pygobject is installed in python or install it using the pip command sudo pip install pygobject.

