```sh
gcc
automake
autoconf
libtool
make

libxml2-dev
libbz2-dev
openssl
libcurl4-openssl-dev
pkg-config
libjpeg-dev
libpng-dev
libfreetype6-dev
libmcrypt-dev


./configure --prefix=/usr/local/php \
--with-config-file-path=/usr/local/php/etc \
--with-mysqli \
--with-openssl \
--enable-fpm \
--enable-mbstring \
--with-freetype-dir \
--with-jpeg-dir \
--with-png-dir \
--with-zlib-dir \
--with-libxml-dir=/usr \
--enable-xml \
--with-mhash \
--with-mcrypt \
--enable-pcntl \
--enable-sockets \
--with-bz2 \
--with-curl \
--enable-mbregex \
--with-gd \
--enable-gd-native-ttf \
--enable-zip \
--enable-soap \
--with-iconv \
--enable-sysvshm \
--enable-sysvmsg \
--with-pdo-mysql

# 如果没有错误
make
make install


yum install libxml2 libxml2-devel curl curl-devel libjpeg libjpeg-devel libpng libpng-devel libmcrypt libmcrypt-deel libtool-ltdl-devel
```