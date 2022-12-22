```
sudo sed -i "s/# deb-src/deb-src/g" /etc/apt/sources.list
sudo apt update
sudo apt build-dep -y linux
sudo apt install gcc-riscv64-linux-gnu

export ARCH=riscv
export CROSS_COMPILE=riscv64-linux-gnu-
make starfive_visionfive2_defconfig
make deb-pkg
make tar-pkg
```