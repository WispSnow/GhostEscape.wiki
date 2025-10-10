Welcome to the GhostEscape wiki!

# GhostEscape
利用SDL3、GLM开发一款生存类型的游戏

([C++游戏开发之旅](https://pan.baidu.com/s/1xGGgZbhE6WuSPzlKuTmdMw?pwd=wd9g) 第二期)

## 项目简介
此项目为教学演示用途，配套教程：[视频](https://www.bilibili.com/video/BV1jf9XYQEhW/)，[文字](https://cppgamedev.top/courses/modular-ghost-escape)

>因网络时常不稳定，环境安装包及代码均可从[百度网盘](https://pan.baidu.com/s/16OuMaAqehGjzSoMS19zNcA?pwd=5brp)中下载（代码版本可能落后于Github仓库）。如果使用`Library.zip`，则只需要配置环境变量即可，但是只支持64位系统与MSVS编译器（建议优先尝试手动编译，兼容性最好）。

>特别提示：由于SDL_mixer正式版尚未发布，7月中以后的测试版与教程代码不再兼容。如果要自己编译SDL_mixer的话，可以从百度网盘下载教程版本: `https://pan.baidu.com/s/1A-aOQJOLj-1Pt6mIfYg-rw?pwd=pegv`，已下载好所有external中的依赖，可直接编译。（注意SDL3主库的版本选择3.3以下，以确保兼容性，建议直接使用《开篇》视频下方给出的网盘中的版本）。

提示：仓库中包含了所有课节的代码，你可以根据视频教程的进度查找对应的代码。<img src="https://theorhythm.top/gamedev/tags.png" style='width: 400px;' />
<img src="https://theorhythm.top/gamedev/download.png" style='width: 800px;' />

或者使用Git更加方便地查看代码，参考此教程：[利用Git快速查看课节代码](https://www.bilibili.com/video/BV1H7KGerEAa/)

## 环境配置
> 这里提供的是经典安装方法的教程，与视频教程一致。网盘中也提供了新的智能配置方法，参考其中的说明文件

请根据你自己的平台（Linux、MacOS、Windows）参考各自的配置方法。
<img src="https://theorhythm.top/gamedev/GE/de0aeb654956613ce73dfbe60156be34.png" />
其中C++编译器、CMake、SDL、VS Code的安装方法及相关配置已经在上一期教程中说明，请参见 [Github仓库](https://github.com/WispSnow/SDLShooter) 或 视频演示（[环境安装](https://www.bilibili.com/video/BV1KkCFY4EKH/)、[VScode配置](https://www.bilibili.com/video/BV17bCBYSEAY)、[CMake配置](https://www.bilibili.com/video/BV19CCHYNEvQ)）。**但是要特别注意，SDL的版本需要是“SDL3”而非“SDL2”。** SDL2版本只适用于上一期教程。
> 查看最新版本的SDL库：[SDL](https://github.com/libsdl-org/SDL/releases/)，[SDL_image](https://github.com/libsdl-org/SDL_image/releases)，[SDL_mixer](https://github.com/libsdl-org/SDL_mixer/releases)，[SDL_ttf](https://github.com/libsdl-org/SDL_ttf/releases) 

提示：目前SDL_mixer并未发布3.x版本，自己编译比较繁琐（方法参见[视频教程](https://www.bilibili.com/video/BV1J2RpYGEmj/)），建议直接使用我在[百度网盘](https://pan.baidu.com/s/16OuMaAqehGjzSoMS19zNcA?pwd=5brp)中整理好的第三方库文件

此处补充 GLM 安装方法（请确保其它组件成功安装后再安装GLM）：
### Ubuntu Linux
1. 打开终端，输入：
```bash
sudo apt install libglm-dev
```
显示成功即完成配置。

### MacOS
1. 确保你的电脑安装了homebrew，之后打开终端输入：
	```bash
	brew install glm
	```
显示成功即完成配置。

### Windows
1. 打开[GLM官方仓库](https://github.com/g-truc/glm)并下载源代码<img src="https://theorhythm.top/gamedev/GE/d028a691f02936d67ca2213fad65b347.png" style='width: 800px;' /> 解压后用VS Code打开源码文件夹，并按照提示执行CMake配置。配置完毕后执行“生成”<img src="https://theorhythm.top/gamedev/GE/fb8c05b89d0f7d56a36da101d346ee9f.png" style='width: 800px;' /> 等待生成结束后，打开左侧资源管理器中的build文件夹，点开“cmake_install.cmake”文件，修改其中的 `CMAKE_INSTALL_PREFIX` 参数为你想要安装的位置。我这里设为C盘的Library文件夹。保存文件后打开“命令”面板（ctrl+shift+p），执行“Cmake 安装” <img src="https://theorhythm.top/gamedev/GE/23eafac4b5dd65dc74b8f6f813c53cf2.png" style='width: 800px;' /><img src="https://theorhythm.top/gamedev/GE/4a47de83c5bc810406ea8f0083ff3880.png" style='width: 800px;' /> 成功后即可在目标地址看到glm文件夹<img src="https://theorhythm.top/gamedev/GE/6d4bc25ee118046ca687c9fadd750207.png" style='width: 800px;' />
> 如果因为网络因素下载困难，也可以直接使用我下载/编译的库：[百度网盘](https://pan.baidu.com/s/16OuMaAqehGjzSoMS19zNcA?pwd=5brp)，版本与教程相同

2. 设置环境变量，将上一步得到的`文件夹路径` 及 `文件夹路径\lib` 添加到Path变量中<img src="https://theorhythm.top/gamedev/GE/28cb49a9b87c96a009e0d7fb15a2b566.png" />
至此完成配置。

## CMakeLists.txt 补充
要添加GLM的支持，只需要在上期课程的代码中添加 `find_package(glm CONFIG REQUIRED)` 和 `glm::glm` 两行即可。<img src="https://theorhythm.top/gamedev/GE/7b847d543c9161b9191d6eafd7dfce53.png" style='width: 800px;' />

## 素材包下载
[百度网盘](https://pan.baidu.com/s/1kgTPgg40C1DRDA-B6UOzbA?pwd=5v8t)

