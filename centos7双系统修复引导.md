__grub2-mkconfig -o /boot/grub2/grub.cfg__


重新检测本地硬盘上是否存在有操作系统，然后自动生成启动菜单。
不需要手动去编辑，而且不用担心手工编辑出错。

启动终端。到“/boot/grub2/“里找到了grub的配置文件 grub.cfg，修改这个文件来确定启动菜单。

在两个menuentry中间添加一个win8.1启动设置，具体参数是

```
menuentry  ‘win8.1’{
        set root=(hd0,1)
        chainloader +1
}
```

然后保存就可以了。最好不要直接copy上面的参数，免得出现中英文错误。报错即可。