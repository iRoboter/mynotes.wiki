VBS脚本也可以有退出码，这里展示如何使用和获取。

# 测试
创建待测试VBS脚本保存名为tested.vbs：


-------------
wscript.Quit  999
-------------



创建测试用的bat脚本test.bat：


----------------
cscript.exe   tested.vbs
echo %errorlevel% 
pause
----------------



两个文件放在同一个目录下，执行test.bat即可看到控制台输出 999，这个数字就是来自VBS里的退出码999.


