# [Helpful Tools and Tips](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Helpful-Tools-and-Tips)

* [Python Ctrl+C Exit Handler](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Helpful-Tools-and-Tips#python-ctrlc-exit-handler)  
* [C++ Ctrl+C Exit Handler](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Helpful-Tools-and-Tips#c-ctrlc-exit-handler) 


## [Python Ctrl+C Exit Handler](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Helpful-Tools-and-Tips#python-ctrlc-exit-handler)  

ctrl + cを使用して永遠のループを終了するには
```
// Imports required
import sys
import signal

// Exit function
def ctrlc_exit(signal, frame):
    sys.exit(0)

// Run the listener
signal.signal(signal.SIGINT, ctrlc_exit)

// Forever loop goes here
```


## [C++ Ctrl+C Exit Handler](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Helpful-Tools-and-Tips#c-ctrlc-exit-handler)  

ctrl + cを使用して永遠のループを終了するには
```
// Includes required
#include <signal.h>
#include <stdlib.h>
#include <stdio.h>
#include <unistd.h>

// Exit function
void ctrlc_exit(int signal){
    printf("Exiting from signal: %d", signal);
    exit(0);
}

// Main function
int main(int argc,char** argv)
{

    // Create handler
    struct sigaction handler;

    // Handler properties
    handler.sa_handler = ctrlc_exit;
    sigemptyset(&handler.sa_mask);
    handler.sa_flags = 0;

    // Run the listener
    sigaction(SIGINT, &handler, NULL);

    // Forever loop goes here

}
```