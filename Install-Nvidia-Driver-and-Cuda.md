# 安装Nvidia驱动和Cuda

> 环境为Ubuntu18.04，安装Nvidia 440， Cuda10.0

## 可能遇到的问题

### 安装Ubuntu时或者之后，出现无法开机，或者开机时候黑屏，或者开机一段时间直接关机，一直进入不到登录界面

这有可能是默认显卡驱动导致的问题，处理方式:

1. 开机在Grub系统选择界面，选择平时需要进入的Ubuntu系统按 "e"，出现编辑页面，找到 linux开头的那行，在结尾处splash后添加 `acpi_osi=linux nomodeset`，按`F10`重启。-- 这时临时的处理方式

2. 在进入到系统之后。

    `sudo gedit /etc/default/grub`

    找到GRUB_CMDLINE_LINUX_DEFAULT=这一行，添加`"quiet splash acpi_osi=linux nomodeset"`

    `sudo update-grub`

    更新系统引导，就可以默认添加nomodeset了。

### 安装显卡驱动后，重启出现 `ubuntu to bind the codec`

这时再按照上个问题所示，把之前添加的`acpi_osi=linux nomodeset` 都删掉就好了。

### 安装的Cuda10.0，到`sudo apt-get install cuda`这一项无法安装

有可能是因为Cuda自带的显卡驱动与我们安装的驱动冲突了，解决方案为不使用dep安装，使用run文件进行安装，详情看下面。

## 安装显卡驱动

### 使用ubuntu自带的方式安装

查看支持的系列（一般用来心理安慰一下用的）

`sudo unbunt-drivers devices`

自动安装驱动

`sudo ubuntu-drivers autoinstall`

### 禁用nouveau（常规操作）

`sudo gedit /etc/modprobe.d/blacklist.conf`

添加

```#sh
blacklist nouveau
```

刷新内核

`sudo update-initramfs -u`

`reboot`

这时就装完Nvidia的驱动了

## 安装Cuda

因为我们上一步装好了Nvidia的驱动了，Cuda是内置的Nvidia驱动的，在安装Cuda时候，不要选择dep的方式，而是选择run的方式来安装。

例如[Cuda10.0](https://developer.nvidia.com/cuda-10.0-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=runfilelocal)，依次选择Linu-x86_64-Ubuntu-18.04-runfile(local),下载文件。

对下载好的文件赋予权限

`sudo chmod 777 {自己补}`

官方上写运行是可以

`sudo sh cuda_....`

如果用不了，可以尝试

`sudo ./cuda_....`

运行时，第一步会出现一堆条约，直接`Ctrl+C`跳过即可

！！第二步会出现是否需要安装Nvidia驱动，很重要这里，选择**n**，不安装。

然后接下来其他的就是y..y..y default就可以了。

最后会出现一个warning， Nvidia Driver balabala，这个不用管就好。

### 测试

`cd /usr/local/cuda-10.0/samples/1_Utilities/deviceQuery`

`sudo make`

`./deviceQuery`
