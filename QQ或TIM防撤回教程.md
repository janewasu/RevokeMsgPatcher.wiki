这是一个成果向教程，参考了一些网上的教程汇总而成。仅用于技术交流。

本文以QQ为例，TIM操作步骤无区别。

### 工具
[x32dbg](https://down.52pojie.cn/Tools/Debuggers/x64dbg_2019_07_02.zip)

一定的计算机相关知识
### 信息
通过网上各位大牛的研究，我们已经知道一下信息：

撤回的逻辑都位于 IM.dll 文件中
私聊撤回相关的关键词 bytes_reserved
群聊撤回相关的关键词 bytes_userdef
### 调试
1.打开 x32dbg ，点击 文件 -> 附加 点击 文件 -> 附加
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/82e3f890-0636-4f53-92a2-c82e9d004a98" />

2.附加QQ的进程 附加微信的进程
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/659e8212-724f-4384-8659-42bbe5bd4dea" />

3.切换到 符号 选项卡，在左下角搜索 IM.dll ，双击 IM.dll 进入 CPU 选项卡 
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/d201d1b1-6586-4257-a88c-02a4d67593a8" />

4.右键 搜索 -> 当前区域 -> 字符串 
<img width="1198" height="723" alt="image" src="https://github.com/user-attachments/assets/38ac7e4a-6dfe-4835-9d57-e28f9c0e4e7c" />

### 好友防撤回
5.搜索关键词 bytes_reserved，然后双击第三个 "bytes_reserved" 进入 
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/9c357bf9-837e-4bc3-b908-fe576823a51f" />

6.需要进行修改的是当前行的上面一行： push ecx ，目标是让其 jmp 到下面的 test eax,eax 的地址，此处地址为 0x5D8F77B5 
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/d5284134-d904-4d30-836e-5ccf305b6197" />

7.双击 push ecx ，修改为 jmp 下面test的地址 ，即 jmp 0x5D8F77B5 jmp到test 修改后
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/1d4524f6-9ab4-4c77-b750-e608899f0fe3" />
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/d4e3447e-67c1-4d7b-8e6b-6c3c3a4b144d" />

### 群聊防撤回
8.搜索关键词 bytes_userdef，然后双击第三个/第四个 "bytes_userdef" 进入，测试两个都改才有效，此处以第三个为例 
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/136530a4-0431-43f0-b0a2-7a154a7bbdc5" />

9.需要进行修改的是当前行： push xxx ，和上面一样，目标是让其 jmp 到下面的 test eax,eax 的地址，此处地址为 0x5D8F73E9 
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/042b1a6a-bb8b-4aa7-8993-b7327d22f1b3" />

10.双击 push xxx ，修改为 jmp 下面test的地址 ，即 jmp 0x5D8F73E9 jmp到test 修改后
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/4fd78fa7-8f96-4d94-a10f-eaf0a60da2f7" />
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/e05ca574-1166-47bc-b3c9-86c656b5f19b" />

11.同样的方法修改第四个 "bytes_userdef"

### 生成补丁
12.点击生成补丁的按钮，然后点击修补文件就可以得到修改后的 IM.dll
<img width="1198" height="655" alt="image" src="https://github.com/user-attachments/assets/5fca84c4-3b22-4309-90d0-69116668b13b" />
