遵循以下步骤可以重做对slua的所有改动
> 用于调整slua版本、lua版本等，UVue release已经完成下面的操作

1. 下载slua v1.1.1压缩包并全部解压入工程
- 删除所根目录下 `build/`,`standalone`,`tools`,`.tarvis.yml`,`readme.md`,`appveyor.yml`,`benchmark.png`
- 移动文件 LICENSE -> LICENSES/slua
- 删除 slua自带的例子 Assets/Slua/example
- 删除 Assets/Slua/Resources 中**除setting.asset**外的所有文件
- 根据项目需求，将以下库文件替换为使用lua5.3.3重新编译的库文件
  - Assets/Plugins/Android/libs/armeabi-v7a/libslua.so `arm android player使用`
  - Assets/Plugins/Android/libs/x86/libslua.so `x86 android player使用`
  - Assets/Plugins/iOS/libslua.a `ios player使用`
  - Assets/Plugins/slua.bundle `mac Unity Editor使用`
  - Assets/Plugins/x64/slua.dll `windows Unity Editor使用，64位windows player使用`
  - Assets/Plugins/x86/slua.dll `32位windows player 使用`



 