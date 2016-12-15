## star库
- 封装了一些比较便于使用的函数，使用帮助可以参考[脚本使用说明文档](https://github.com/pythonstar/LuaStar/tree/master/doc)，早期使用HTML编写，此处不再转换为MD格式，可以把整个目录下载下来本地查看，有富文本格式，类似于MSDN文档风格。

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

## LuaEditor（LuaStudio前身）
- 该版本为v6.10免费版本，代码高亮和自动代码补全做的很好。支持Lua5.1版本，更高版本不支持，但是作为学习研究已经足够。最新版可以参考[LuaStudio \| Professional LuaIDE](http://www.luastudio.net/)，已经是很高端的收费版本了，而且走向了海外。
![image](https://github.com/pythonstar/LuaStar/blob/master/bin/LuaEditor.png)
- 如果要使用star库，只需要把star.dll复制到LuaEditor.exe的同目录下即可。
- 如果要对star库里的函数使用代码补全和自动提示，则需要修改LuaEditor目录下的luaKeywords.lua文件，例如我这里在Lua_BaseLibFuncWord里添加了保留关键字：
```
star = 
	{
		"msgbox",
		"gethtml",
		"utf8s2ms",
		"getluapath",
		"downloadfile",
		"openurl",
		"copytoclipboard",
		"md5",
		"md5file",
		"sleep",
		"unescapeunicode",
		"filterinvalidfilename",
		"unescapexml",
		"sendhttpdata",
		"gettemppath",
		"gettempfilepath",
		"getdesktoppath",
		"getcurrenttime",
		"postmessage",
		"sendmessage",
		"loadlibray",
		"getprocaddress",
		"trim",
	},
```
在Lua_BaseLibFuncTip的末尾添加了：
```
msgbox="star.msgbox(anything,...)",
gethtml="star.gethtml(url)\nreturn html",
utf8s2ms="star.utf8s2ms(string s)\nreturn string",
getluapath="star.getluapath()\n获取当前lua脚本的路径,返回3个结果:脚本路径,脚本全文件名,脚本文件名",
downloadfile="star.downloadfile(url,tofile)\nreturn true/false,errmsg",
openurl="star.openurl(url)\nreturn nret",
copytoclipboard="star.copytoclipboard(string s)",
md5="star.md5(string s)",
md5file="star.md5file(string filepath)",
sleep="star.sleep(int miliseconds)",
unescapeunicode="star.unescapeunicode(string s)\nreturn string",
filterinvalidfilename="star.filterinvalidfilename(string s)\nreturn string",
unescapexml="star.unescapexml(string s)\nreturn string",
sendhttpdata="star.sendhttpdata(strHost,strPath,strHeaders,strSendData,nMethod=0,bNeedDocode=0)\nreturn html",
gettemppath="",
gettempfilepath="",
getdesktoppath="",
getcurrenttime="star.getcurrenttime(0:GetCurrentTimeStr,1:GetCurrentTimeTotalSeconds,2:GetCurrentTimeTotalMiliSeconds)",
postmessage="",
sendmessage="",
loadlibray="",
getprocaddress="",
trim="star.trim(string s)",	
```
