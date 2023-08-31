Welcome to the edk2/OVMF wiki!

### EDk2/OVMF build environment

```
sudo apt install -y make build-essential
sudo apt install -y uuid-dev nasm acpidump iasl
```

### edk2 Repo
```
git clone https://github.com/tianocore/edk2.git
```

### build command 
```
git submodule update --init
```

```
source ./edksetup.sh
```
```
make -C BaseTools/
```
```
build -b DEBUG -t GCC5 -a X64 -p OvmfPkg/OvmfPkgX64.dsc -D NETWORK_IP4_ENABLE -D NETWORK_ENABLE -D SECURE_BOOT_ENABLE -D TPM_ENABLE -D FD_SIZE_4MB
```