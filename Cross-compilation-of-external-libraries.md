# LOG4CPLUS
./configure CXXFLAGS='-fomit-frame-pointer -pipe -fno-common -fno-builtin -Wall -march=armv7-a -mfpu=neon -mfloat-abi=hard -mthumb-interwork -mtune=cortex-a9 -DEMBED -Dlinux -D__linux__ -Dunix -fPIC -I$(PETA_STAGE)/usr/include -I$(PETA_STAGE)/include' LDLIBS='-L$(PETA_STAGE)/lib -L$(PETA_STAGE)/usr/lib' LDFLAGS='-L$(PETA_STAGE)/lib -L$(PETA_STAGE)/usr/lib' CXX=arm-linux-gnueabihf-g++ CC=arm-linux-gnueabihf-gcc CFLAGS='-fomit-frame-pointer -pipe -fno-common -fno-builtin -Wall -march=armv7-a -mfpu=neon -mfloat-abi=hard -mthumb-interwork -mtune=cortex-a9 -DEMBED -Dlinux -D__linux__ -Dunix -fPIC -I$(PETA_STAGE)/usr/include -I$(PETA_STAGE)/include' --host=arm-linux --disable-threads --prefix=$PWD/../log4cplus-1.1.2-install --exec-prefix=$PWD/../log4cplus-1.1.2-install --target=arm-linux

make && make install

# XERCES-C
./configure CXXFLAGS='-fomit-frame-pointer -pipe -fno-common -fno-builtin -Wall -march=armv7-a -mfpu=neon -mfloat-abi=hard -mthumb-interwork -mtune=cortex-a9 -DEMBED -Dlinux -D__linux__ -Dunix -fPIC -I$(PETA_STAGE)/usr/include -I$(PETA_STAGE)/include' LDLIBS='-L$(PETA_STAGE)/lib -L$(PETA_STAGE)/usr/lib' LDFLAGS='-L$(PETA_STAGE)/lib -L$(PETA_STAGE)/usr/lib' CXX=arm-linux-gnueabihf-g++ CC=arm-linux-gnueabihf-gcc CFLAGS='-fomit-frame-pointer -pipe -fno-common -fno-builtin -Wall -march=armv7-a -mfpu=neon -mfloat-abi=hard -mthumb-interwork -mtune=cortex-a9 -DEMBED -Dlinux -D__linux__ -Dunix -fPIC -I$(PETA_STAGE)/usr/include -I$(PETA_STAGE)/include' --host=arm-linux --disable-threads

make && make install

# LMDB

Just use the (slightly) modified Makefile and run make && make install
