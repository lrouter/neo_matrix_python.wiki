Welcome to the neo_matrix_python wiki!

# 1. 本库内容
开发者通过使用本库，可以利用python编程来驱动neo硬件的对应模块。例如点亮LED，让喇叭播放一首歌等。

本库提供了一些Python API和类。
* Adxl34x陀螺仪
* Button
* Led
* Speaker(音频喇叭)
* UsrWifi(快连wifi)

# 2. 使用步骤
## 2.1 建立开发目录
开发者在使用本库开发一个新程序时，首先需要将本库复制到开发目录下，成为用户开发目录的一个子目录。例如，如果你的开发目录名字为develop，那么目录结构为：

    ->develop目录
    ---->matrix_python目录
    ---->用户自己的程序文件

## 2.2 引用本库
用户可以在自己的python代码中，使用本库提供的Python API和类。但是前提条件是用户的代码文件引用了本库。引用方法为，在代码文件的第一行加入下面的代码：
    import matrix_python as ma
意思是：引用本库，并且在自己的python程序中通过ma这个名字来使用本库的API和类。

## 2.3 开发自己的python代码
接下里开发者可以调用本库开发代码了。:)

# 3. 本库的API和类接口
下面列出了库中每个文件包含的API和类接口
## 3.1 初始化硬件系统
* board_init()

  * 作用：初始化硬件系统。该API是使用本库时，第一个应该需要调用的API。
  
  * 使用方法:

    `ma.board_init()`
* boad_uninit()

  * 作用：解除对硬件系统的初始化，恢复到默认状态。该API是使用本库时，最后一个应该需要调用的API。
  
  * 使用方法:

    `ma.boad_uninit()`

## 3.2 点亮LED
neo硬件系统支持下列几个LED，用户可以使用Led类来创建。它们的名字如下，：
* led_upload, 上传照片到服务器时使用
* led_usrcfg_0, 用户自定义的第1个LED，用户可以自定义这个LED代表的含义
* led_usrcfg_1, 用户自定义的第2个LED，用户可以自定义这个LED代表的含义

### 3.2.1 使用方法
* 创建一个led，例如创建1个上传照片到服务器时使用的led。

    `led_upload = ma.Led('led_upload')`

  字符串'led_upload'，为所要创建的led名字。

* 点亮该Led。例如点亮该上传用的Led：

    `led_upload.set_on()`

* 熄灭该Led。例如熄灭该上传用的Led：

    `led_upload.set_off()`

## 3.3 按键





