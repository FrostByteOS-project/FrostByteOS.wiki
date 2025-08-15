You'll have two options:
- Downloading the prebuilt ISO
- Building it yourself

# Option 1: Prebuilt
Simply download it [here](https://github.com/FrostByte-OS/FrostByteOS/releases/latest) and then put it on a **bootable** USB using a program of your choice

This is easier.

# Option 2: Building

## Dependencies
- i386-elf-gcc
- nasm
- qemu-system-i386 (optional, but if you want make run to work)

### installing dependencies
#### i386-elf-gcc
```bash
mkdir -p "$HOME/opt/i686-elf-tools"
cd "$HOME/opt/i686-ekf-tools"
wget https://github.com/lordmilko/i686-elf-tools/releases/download/latest/i686-elf-tools-linux.zip
unzip i686-elf-tools-linux.zip
echo 'export PATH="$HOME/opt/bin/i686-elf-tools/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
make sure it's installed
```bash
i686-elf-gcc --version
```
then run
```bash
sudo ln -s "$HOME/opt/i686-elf-tools/bin/i686-elf-gcc" /usr/local/bin/i386-elf-gcc
sudo ln -s "$HOME/opt/i686-elf-tools/bin/i686-elf-ld" /usr/local/bin/i386-elf-ld
```
make sure it's installed
```bash
i386-elf-gcc --version
```

#### NASM
simply put
```bash
sudo apt install nasm
```
#### QEMU (optional)
Run
```bash
sudo apt install qemu-utils qemu-system-x86 qemu-system-gui
```

## Building
Just run
```bash
git clone https://github.com/FrostByte-OS/FrostByteOS.git
cd FrostByteOS
make
```
and then you'll have `frostbyteos.iso`
if you want a shorthand to run it
```bash
make run
```