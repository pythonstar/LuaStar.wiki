## lua.exe
- 这个就是lua源码编译出来的解释器，可以直接输入Lua脚本查看结果的，效果图：
![image](https://github.com/pythonstar/LuaStar/blob/master/bin/lua_exe.png)

## runLua.exe
- 这个是专门加载执行Lua脚本的，使用方法如下，其中args是可选，也可以输入不定数量的参数。
```
usage: LuaFile, [args]
args will be passed to LuaFile
```
- 运行时需带保证lua.dll的存在。
- star.dll可以不存在，如果存在，则脚本中可以使用star库的功能。

例如写一段测试用脚本test.lua，代码如下：
```
require'star'

function main(p1,p2)
	p1 = p1 or 'None'
	p2 = p2 or 'None'
	star.msgbox('input: '..p1..','..p2, 'Hello Lua!')
	return 1
end

return main(...)
```
那么使用时可以是
```
runLua.exe test.lua
runLua.exe test.lua 1
runLua.exe test.lua 1 2
runLua.exe test.lua 1 2 3
```
效果图：
![image](https://github.com/pythonstar/LuaStar/blob/master/bin/runlua.png)