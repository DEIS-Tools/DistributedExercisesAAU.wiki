# Frequently Asked Questions
Please contact the owners of this repository to update this list if some other operating systems are having trouble installing the framework or have other questions you would like to be added.

## How do i install the framework?
There are a few requirements based on your platform, a suggestion would be to refer to the installation steps for Python3.10 for your operating system first before installing this framework. Some steps for specific operating systems will be specified below


The framework has been tested in Arch Linux, Ubuntu and Windows 10. The installation steps vary for Ubuntu, while installing python regularly should work fine for Arch Linux and Windows.
### Ubuntu
Due to the framework requiring pyton3.10, you will need to install a new repository for apt, the following proceedure will add this repository to your package manager:
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get install python3.10-dev
sudo apt-get install python3.10-venv 
python3.10 -m venv ds
source ds/bin/activate
```

## What are the keybindings for the framework?
```
*   Shift: Step once through a message
*   f:     Fast forward through messages while the key is held
*   enter: kill the stepper daemon and finish the execution
*   tab:   Show the queue of messages to be transmitted
*   s:     Pick the next message to be received*
*   e:     Toggle between which emulator the execution should use for the rest of the execution
```
*Note: The pick command will let all devices waiting to transmit their messages finish and reach the dequeue method before receiving the desired message