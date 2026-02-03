## Install toolchain                                                     
```
git clone -b master https://github.com/u-boot/u-boot.git                
cd u-boot                                                               
./tools/buildman/buildman --fetch-arch list                             
./tools/buildman/buildman --fetch-arch <arch>                           
export PATH=$HOME/.buildman-toolchains/<gcc>/bin:$PATH                  
export ARCH=x86                                                         
export CROSS_COMPILE=i386-linux-              
```

## Other dependencies

Other dependencies are in Ubuntu packages. Just install what is missing.

## Artifacts

Untar with
```
tar -xJf
```