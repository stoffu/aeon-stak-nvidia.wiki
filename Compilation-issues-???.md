Welcome to the aeon-stak-nvidia wiki!

Sorry about the graffiti... but how come there is no issues page here? (I've been trying to get compilation happening in a linux distro but get an error in the Makefile (lines 127 and 62??) as follows: 

"clang: error: Unsupported CUDA gpu architecture: sm_61
CMakeFiles/aeon-stak-nvidiaCuda.dir/build.make:62: recipe for target 'CMakeFiles/aeon-stak-nvidiaCuda.dir/nvcc_code/cuda_extra.cu.o' failed
make[2]: *** [CMakeFiles/aeon-stak-nvidiaCuda.dir/nvcc_code/cuda_extra.cu.o] Error 1
CMakeFiles/Makefile2:67: recipe for target 'CMakeFiles/aeon-stak-nvidiaCuda.dir/all' failed
make[1]: *** [CMakeFiles/aeon-stak-nvidiaCuda.dir/all] Error 2
Makefile:127: recipe for target 'all' failed
make: *** [all] Error 2"

I'm not really sure how to edit that Makefile (if commenting anything out would be effective??? or make it produce garbage).

I also noticed in the ncurses/ccmake app that CUDA_SDK_ROOT_DIR has "CUDA_SDK_ROOT_DIR-NOTFOUND" as the option (if that matters?).  I've also tried to compile this using "/usr/local/cuda" as the option here.

*** Specs and software are as follows:  ***

CUDA version: using the command "cat /usr/local/cuda/version.txt" outputs:
"CUDA Version 8.0.61"

The command "nvcc -- version" outputs:
"nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2015 NVIDIA Corporation
Built on Tue_Aug_11_14:27:32_CDT_2015
Cuda compilation tools, release 7.5, V7.5.17"

"clang --version" outputs:
"clang version 3.8.0-2ubuntu4 (tags/RELEASE_380/final)
Target: x86_64-pc-linux-gnu
Thread model: posix
InstalledDir: /usr/bin"
[I've tried apt-getting a newer clang version (4.0???) but get a message that the most recent clang installed already.  I'm uncertain if the clang is one of the major problems though]

"gcc --version" displays:
"gcc (Ubuntu 5.4.0-6ubuntu1~16.04.4) 5.4.0 20160609" etc.

For the GPU, the command "inxi -Gxx" yields:
"Graphics:  Card: NVIDIA Device 1be0 bus-ID: 01:00.0 chip-ID: 10de:1be0
           Display Server: X.Org 1.18.4 driver: nvidia
           Resolution: 3840x2160@60.02hz
           GLX Renderer: GeForce GTX 1080/PCIe/SSE2
           GLX Version: 4.5.0 NVIDIA 375.66 Direct Rendering: Yes"
[In my understanding the CUDA_ARCH variable should be set to 61 for this GPU so I'm not sure why the first error mentioned above is being generated]

Again apologies as the wiki for the miner was the second best spot I was able to find to try to get the program working.

---------------------

06-Nov-2017 - thomas-p-wilson

Unfortunately, I'm not the person to help troubleshoot the above issue. I'm hoping you got it working. I did have another issue which is documented in the README, but the workaround for which is not adequately documented. I opted for using Clang to build, since my GCC version was too new for CUDA 8 to be happy. I had to repeatedly downgrade my clang version until I hit 3.8. So note for anyone who is interested, clang versions > 3.8 are not supported.