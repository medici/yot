# yot

开源编程语言

[文档](docs/index.md)


安装
============

Mac(64bit intel/amd) & Linux(64bit intel/amd)
-----

```bash
>>> ./configure
>>> cd src
>>> make
```

运行 "Hello World"
-----

```pascal
module hello_world
import Text;

func main()
    |
        const str = "hello world";
    |
    Text.WriteString(str);
    Text.WriteLn
end;
```

```bash
>>> ./yot -o hello_world.yot
>>> ./hello_world
Hello World
```


Windows
-----

正在开发中。

Mac(64bit m芯片) & Linux(64bit arm)
-----
正在开发中。
