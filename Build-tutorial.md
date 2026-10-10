# MyLinux Build Tutorial

## 1. Install the required tools

Install Git, Clang, Make, and the device-tree compiler using your Linux distribution's package manager.

## 2. Clone the repository

```sh
git clone https://github.com/prkxhebsi-ui/mylinux.git
cd mylinux
3. Create the source directories:
mkdir -p kernel/arch/arm64/boot/dts/gto
mkdir -p kernel/arch/arm64/boot/dtb
mkdir -p kernel/arch/arm64/boot/dtbo
mkdir -p bin
mkdir -p lib/clang/21/include
mkdir -p build
4. Check the tools:
git --version
clang --version
make --version
dtc --version
5. Create a C test program:
cat > build/hello.c <<'EOF'
#include <stdio.h>

int main(void)
{
    puts("Hello from MyLinux!");
    return 0;
}
EOF
6.create a test dts:
cat > kernel/arch/arm64/boot/dts/gto/test.dts <<'EOF'
/dts-v1/;

/ {
    compatible = "mylinux,gto";
    model = "MyLinux Device Tree Test";
};
EOF