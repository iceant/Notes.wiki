# 使用到的组件
- lua 5.3.5 Lua脚本引擎
- libuv: 网络库
- luv: libuv lua 绑定
- miniz: 压缩打包库
- lminiz: miniz lua 绑定

# Bundler 功能要求
- 给定一个指定的目录，能自动加载 <dir>/main.lua 脚本并进行运行
- "-m <main>.lua" 通过 -m 参数指定运行的主脚本
- "-v" 或者 "--version" 可以查看 Bundler 的版本以及内置的组件的清单和版本
- "-o" 或者 "--output" 可以打包成一个可以执行的 bundler 包

# Bundler 原理
- bundler.exe 负责加载 init.lua
- 