Welcome to the qemu wiki!

git clone https://github.com/claziss/qemu.git

configure --target-list=arc-softmmu --enable-debug --disable-pie --prefix=`pwd`/../install --disable-werror

cd tests/tcg

make test-arc