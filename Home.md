Welcome to the dht22_BBB wiki!
beagle bone black

## 编译说明 ##
1. 修改MakeFile，把BBB对应系统的内核树目录修改.
2. 编译
`make`

3. 安装驱动
dev_load是简单的安装脚本，你可以修改一下驱动的名字，对应到系统设备的名字。还有安装设备的数量。然后就可以安装了。
`sh dev_load`

4.删除对应设备并删除驱动
`sh dev_clean`