# 4 Button(按键)
neo硬件系统支持用户通过程序，驱动下列按键，这些按键的名字如下：
* button_photo，用户拍照按钮
* button_restore，恢复系统到出厂状态的按钮
注意，用户的程序只能通过本库读取button_restore按键是否有被按下，本库并不会去做恢复系统出厂设置的动作。

### 3.3.1 创建一个按键
创建一个按键，例如创建一个用户拍照按钮：

    `btnp = ma.Button('button_photo')`

  字符串'button_photo'，为所要创建的按键名字。

### 3.3.1 判断按键是否有被按下
判断一次button_photo按键是否有被按下：

    `value = btnp.isPressed()`
value的值为Bool类型：
* True, 表示按键有被按下；
* False,表示按键没有被按下；

用户需要不停的调用该函数，以便检查用户是否有按下按键。