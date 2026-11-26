# README

# TileLauncherGUI

此工具专门为Win11设计，适合想在Win11上使用磁贴功能的用户，需要搭配 [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher)使用的工具。

<aside>

💡Win10也可以使用，不过并不推荐，因为Win有类似的工具并且表现要比本工具好不少，也不需要搭配ExplorerPatcher使用

</aside>

## 下载与安装

- 前往 [Releases 页面](https://github.com/GUIQI008/TileLauncherGUI/releases) 下载最新版（当前为 v1.6.6），也可以直接下载：[TileLauncherGUI.zip](https://github.com/GUIQI008/TileLauncherGUI/releases/download/v1.6.6/TileLauncherGUI.zip)
- 下载后解压，直接运行解压目录里的 exe 即可，无需自行编译

## 使用前提：

打开Windows设置中的开发人员模式，并确保电脑已经安装了Net8.0

## 支持的功能？

- 单应用模式

        创建单个磁贴来打开或运行任意网页、应用程序、快捷方式、bat命令等

        支持快捷选择想打开的文件

        支持动态轮播功能

        自动缩放图片

- 多应用模式

       支持导入你喜欢的图片

       对导入的图片根据选择的磁贴大小进行自定义切割

       一键创建磁贴

<aside>

💡在该模式下按住鼠标右键缩放滚轮可对导入的图片进行位置、大小调节

</aside>

> 该模式下不支持自定义打开程序，仅仅是一个空花瓶。或许未来会支持🧐？
> 
- 磁贴管理

        对已创建的磁贴进行可视化删除管理

> 磁贴默认储存在目录下的MyGameLaunchers文件夹内
> 
- 更新检测

       每次打开软件都会进行一次联网检测更新，若有必要更新会跳转到对应下载页面

> 感觉有点多此一举，未来可能会删除该功能，若有能力且不喜欢可以自行删除UpdateManager.cs并修改相应区域进行编译
> 

## 最后

本人只是一名学生小白，根据个人需求利用AI开发的此项目，代码写的可能并不完美且维护项目的精力不多，希望开源社区的大佬们可以一起维护（虽然我觉得的这个项目挺鸡肋的，而且在使用过程中自己也修复的差不多了）
