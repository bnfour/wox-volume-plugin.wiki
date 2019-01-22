# What is "Additional setup required!" anyway?
### tl;dr
`pip install https://github.com/AndreMiras/pycaw/archive/master.zip` into the Python runtime your Wox runs on.
### Slightly more verbose description
This plugin utilises [pycaw library](https://github.com/AndreMiras/pycaw) to interact with Windows audio. If it's not installed, plugin (obviously) won't work, so that situation is detected and a result pointing to this page is issued to Wox rather than crashing silently.  
**Okay, so how to fix this?**  
 Install the pycaw library into a Python runtime that is used by Wox. (I always set it to my actual Python installation rather than Wox's built-in, so no idea how to install packages here).  
Pycaw is (for whatever reason) not on PyPI, but its dependencies are. So the fix is to run the aforementioned `pip install https://github.com/AndreMiras/pycaw/archive/master.zip` command. After that the plugin will work, probably. It did on my PC, ymmv.