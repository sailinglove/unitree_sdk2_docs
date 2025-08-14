# Unitree SDK 2 快速入门指南

本文主要基于 [宇树科技 文档中心](https://support.unitree.com/home/zh/developer/Quick_start) 编写

---

## 环境要求

> 以下为笔者测试时使用环境，其他配置不保证可用，请自行尝试

### 系统环境

- VMWare Workstation Pro 配合 Ubuntu 20.04 LTS

  - 虚拟机需使用NAT模式与主机通讯，具体设置为：菜单栏“虚拟机”-“设置”-“硬件”-“网络适配器”-“网络连接”-勾选“NAT模式”，如下图所示：

    <img src="./VMWare_NAT_settings.png" alt="NAT Setting" style="zoom:50%;" />

#### 环境安装

- VMWare下载链接：[https://pan.baidu.com/share/init?surl=t_TInnhQ9GNOkQbpkHoKMw&pwd=bxjr#list/path=%2Fsharelink3825497888-456564003045413%2FVMware Workstation 17.6%2FVMware-workstation-full-17.6.3-24583834-Windows&parentPath=%2Fsharelink3825497888-456564003045413](https://pan.baidu.com/share/init?surl=t_TInnhQ9GNOkQbpkHoKMw&pwd=bxjr#list/path=%2Fsharelink3825497888-456564003045413%2FVMware Workstation 17.6%2FVMware-workstation-full-17.6.3-24583834-Windows&parentPath=%2Fsharelink3825497888-456564003045413)
- Ubuntu 20.04 LTS下载链接：[https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/20.04.6/ubuntu-20.04.6-desktop-amd64.iso](https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/20.04.6/ubuntu-20.04.6-desktop-amd64.iso)

- VMWare安装Ubuntu请参考 [https://zhuanlan.zhihu.com/p/684460783](https://zhuanlan.zhihu.com/p/684460783) 或其他类似网上资源

### 硬件要求

- **自带网卡**的RJ45转USB转换器

  > **重要！**否则虚拟机无法与下位机（机器狗）通讯

### 可选配置

- 使用主机上的VSCode利用SSH连接虚拟机，方便开发

  - 可以通过`ifconfig`获取虚拟机IP地址后在主机通过`Remote - SSH`插件访问虚拟机

  - 注意虚拟机上需安装openssh server

    ```bash
    sudo apt install openssh-server
    ```
    
    具体可参考：[https://www.ewbang.com/community/article/details/1000188384.html](https://www.ewbang.com/community/article/details/1000188384.html)

---

## 安装编译SDK

#### 安装 SDK 的相关依赖

```bash
sudo apt install cmake
sudo apt install gcc
sudo apt install build-essential
sudo apt install libeigen3-dev
```

> 若后续安装编译过程中提示缺少其他依赖包可自行搜索相关报错信息并使用`sudo apt install`安装对应包

#### 下载 SDK

在Ubuntu中使用文件管理器打开想要储存sdk的目录（下文假设为用户主目录下的Documents目录：`~/Documents`），右键文件管理器空白处-选择“在终端中打开”：

<img src="./SDK_files.png" alt="files open terminal" style="zoom:50%;" />

执行以下命令：

```bash
git clone https://github.com/unitreerobotics/unitree_sdk2.git
```

命令执行完毕后`Documents`目录下应会出现一个名为`unitree_sdk2`的目录

#### 安装 SDK

在终端中执行以下命令（依次执行各行）

```bash
cd ~/Documents/unitree_sdk2
mkdir build
cd build
cmake ..
sudo make install
```

#### 例程编译

在终端中执行以下命令

```bash
cd ~/Documents/unitree_sdk2
mkdir build
cd build
cmake ..
make
```

运行上文中的 make 命令后，若进度进行到100%且没有报错，则意味着编译成功：

<img src="./Compile_success.png" alt="successful compilation" style="zoom:75%;" />

若成功执行 make 命令, 生成的例程会在 build/bin 目录下。下图中显示为绿色字符的即为编译成功的例程对应的二进制文件：

<img src="./examples_executables.png" alt="examples executables" style="zoom:75%;" />

> 由于 unitree_sdk2 会持续不断地更新，上图中的可执行文件可能会与最新的有所不同。

---

## 配置网络环境

运行例程时控制命令将会通过局域网从用户电脑发送至Go2机器狗内置电脑，故在这之前需要通过一些必要的配置步骤将这两台电脑组成一个局域网。

配置步骤：

1. 用网线的一端连接Go2机器狗，另一端通过自带网卡的RJ45转USB转换器连接用户电脑，此时VMWare应弹出USB设备弹窗，在弹窗中选择将外置网卡设备连接到Ubuntu虚拟机：

   <img src="./VMWare_USB_prompt.png" alt="VMWare USB Prompt" style="zoom:50%;" />

   > 注意！
   >
   > 在连接G1机器人时，网线应插入**右侧网口**，左侧网口无法烧录程序！

2. 打开Ubuntu中的网络设置，应多出一个USB网络配置：

   <img src="./Ubuntu_USB_network_setting.png" alt="Ubuntu USB network setting" style="zoom:50%;" />

3. 点击右侧"+"号，新建一个网络配置，名称输入“Unitree”：

   <img src="./new_network_profile_name.png" alt="network profile name" style="zoom:50%;" />
   
   在“IPv4”标签页下选择手动模式，将IP地址及网络掩码分别设为`192.168.123.222`及`255.255.255.0`：
   
   <img src="./new_network_profile_ipv4.png" alt="network profile ipv4" style="zoom:50%;" />
   
   点击“添加”完成配置。
   
   后续需要连接机器人进行例程运行时在网络设置中选择Unitree配置，平时需要上网时选择默认配置。
   
4. 为了测试用户电脑与Go2机器狗内置电脑是否正常连接，可在终端中输入`ping 192.168.123.161`进行检测，出现下图类似内容即为连接成功：

   <img src="./ping_161.png" alt="ping" style="zoom:50%;" />

   > G1机器人IP地址同为192.168.123.161

5. 通过`ifconfig`命令查看123网段的网卡名字，如下图所示：

   <img src="./ifconfig.png" alt="ifconfig" style="zoom:50%;" />
   
   如上图所示，ip 为 `192.168.123.222` 对应的网卡名字为 `enx3cab72842929`。请记住此名字，在运行例程时其将会作为必要参数。
   
   > `ifconfig`命令需先安装net-tools包：
   >
   > ```bash
   > sudo apt install net-tools
   > ```

#### 一些debug经验

1. 扫描当前网段设备：

   ```bash
   sudo apt install arp-scan
   sudo arp-scan -I enx3cab72842929 --localnet
   ```

2. 虚拟机网络有问题可以尝试通过以下命令重启网络：

   ```bash
   sudo service network-manager stop
   sudo rm /var/lib/NetworkManager/NetworkManager.state 
   sudo service network-manager start
   ```

   或：

   ```bash
   sudo dhclient -v
   ```

---

## 运行例程

在Ubuntu中打开终端，并依次执行下列命令以运行例程。注：第二行命令中的"enx3cab72842929"字符串需要用户自行替换为用户电脑中对应于123网段的网卡名字。

```bash
cd ~/Documents/unitree_sdk2/build/bin
sudo ./go2_stand_example enx3cab72842929
```

如希望保存例程输出，可以使用以下命令：

```bash
sudo echo -e "\n" | ./go2_stand_example enx3cab72842929 > go2_stand_example.out
```

例程输出将会被保存至`~/Documents/unitree_sdk2_build/bin/go2_stand_example.out`文件中。

例程运行结束后（机器狗停止运动后再等待数秒）即可通过`ctrl`+`c`终止程序运行。

---

## 创建客户应用

具体可参考宇树官方文档：[https://support.unitree.com/home/zh/developer/Creating_customer_applications](https://support.unitree.com/home/zh/developer/Creating_customer_applications)

#### 创建应用文件

依次输入下列命令。这段命令将会在 unitree_go2_sdk 的 example 文件夹下创建一个名叫 user 的文件夹，用户可以在此文件中管理有关应用的代码及文件，然后创建一个名叫 app_height.cpp 的文件。用户将在此文件中编写前文提到的应用逻辑。

```bash
cd ~/Documents/unitree_sdk2/example
mkdir user
cd user
code app_height.cpp
```

> 如无vscode可使用vim、vi、gedit，或先利用touch创建文件再使用文本编辑器编辑

#### 文件代码

`app_height.cpp`文件代码如下：

```c++
#include <unitree/robot/client/client.hpp>
#include <unitree/robot/go2/sport/sport_client.hpp>

int main(int argc, char **argv)
{
  if (argc < 2)
  {
    std::cout << "Usage: " << argv[0] << " networkInterface" << std::endl;
    exit(-1);
  }
  //初始化接口
  unitree::robot::ChannelFactory::Instance()->Init(0, argv[1]);
  
  //实例化sport_client并初始化
  unitree::robot::go2::SportClient sport_client;
  sport_client.SetTimeout(10.0f);//超时时间
  sport_client.Init();
  sport_client.WaitLeaseApplied();

  sport_client.RecoveryStand(); // 恢复站立
  sleep(3);

  int moveTime = 3; // move 3 second
  auto startTime = std::chrono::steady_clock::now();
  while(true)
  { 
    
    sport_client.Move(0.2,0,0); //设置X方向上期望速度，控制Go2机器人向前走一段距离
    // sport_client.BodyHeight(-0.07); //降低身体高度 //该函数宇树未实现
    
    // 获取当前时间点
    auto currentTime = std::chrono::steady_clock::now();
    // 计算经过的时间
    auto elapsedTime = std::chrono::duration_cast<std::chrono::seconds>(currentTime - startTime);
    // 如果经过的时间大于等于两秒，退出循环
    if (elapsedTime.count() >= moveTime) 
    {
        break;
    }
  }
  
    sleep(2); 
    // sport_client.BodyHeight(0); // 恢复默认高度 //该函数宇树未实现
    return 0;
}
```

#### 编译应用文件

在 `~/Documents/unitree_sdk2/CMakeLists.txt` 文件的最下方添加编译命令, 将刚才写的例程加入以生成对应可执行文件，然后保存文件即可。

```cmake
# ...
add_executable(app_height example/user/app_height.cpp)  # 为app_height生成可执行文件
target_link_libraries(app_height PRIVATE unitree_sdk2)  # 为app_height连接sdk库
```

最后编译例程，编译方法可以参考 [例程编译](####例程编译)：

```bash
cd ~/Documents/unitree_sdk2
mkdir build
cd build
cmake ..
make
```

#### 运行应用

打开一个终端，并依次执行以下命令以运行应用

```bash
cd ~/unitree_sdk2/build/bin
sudo ./app_height enx3cab72842929
```

