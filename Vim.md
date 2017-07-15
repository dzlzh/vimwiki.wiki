```
sudo apt-get install libncurses5-dev libgnome2-dev libgnomeui-dev \
    libgtk2.0-dev libatk1.0-dev libbonoboui2-dev \
    libcairo2-dev libx11-dev libxpm-dev libxt-dev python-dev \
    python3-dev ruby-dev lua5.1 lua5.1-dev libperl-dev git
```
```
./configure  --with-compiledby="TaoBeier" \
    --with-features=huge \
    --enable-pythoninterp=yes \
    --with-python-config-dir=/usr/lib/python2.7/config-x86_64-linux-gnu \
    --enable-cscope \
    --enable-perlinterp=yes \
    --enable-rubyinterp=yes \
    --with-luajit --enable-luainterp=yes \
    --with-lua-prefix=/usr/include/lua5.1 \
    --enable-multibyte \
    --with-x \
    --enable-fail-if-missing \
    --prefix=/usr
```

```
    --enable-python3interp=yes \
    --with-python3-config-dir=/usr/lib/python3.5/config \
```