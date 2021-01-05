windows 设置临时变量

1.查看某个环境变量，xxx为变量名

1.1 set命令
```bash
set xxx
```
1.2 echo命令
```bash
echo %xxx%
```

2.修改临时环境变量，xxx为变量名，yyy为变量值
```bash
set xxx=yyy
```

3.设置某个环境变量为空
```bash
set xxx=
```

4.给变量追加内容（不同于2，那个是覆盖）
```bash
set 变量名=%变量名%;变量内容
```

譬如：为path添加一个新的路径，输入“ set path=%path%;d:\nmake.exe”即可将d:\nmake.exe添加到path中
