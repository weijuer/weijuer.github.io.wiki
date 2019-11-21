# nginx 常用命令
1. `nginx -t` 检查nginx.conf文件语法；
2. `nginx -s start/stop/reload` nginx服务**启动/停止/重启**

# nginx nginx.conf简单配置

1.部署到根目录
```
server {
  listen  80;
  server_name  test.com;

  location / {
    root  /front; 
    index  index.html;
    try_files $uri $uri/ /index.html;
  }
}
```

2.部署到子级目录
```
server {
  listen  80;
  server_name  test.com;

  # 子级目录
  location /subpath { 
    alias  /front/subpath;
    index  index.html;
    try_files $uri $uri/ /subpath/index.html; 
  }
}
```
3.vue路由history模式刷新404问题解决方案
```
  server {
        listen       8888;#默认端口是80，如果端口没被占用可以不用修改
        server_name  localhost;
        root        E:/vue/my_project/dist;#vue项目的打包后的dist
        location / {
            try_files $uri $uri/ @router;#需要指向下面的@router否则会出现vue的路由在nginx中刷新出现404
            index  index.html index.htm;
        }
        #对应上面的@router，主要原因是路由的路径资源并不是一个真实的路径，所以无法找到具体的文件
        #因此需要rewrite到index.html中，然后交给路由在处理请求资源
        location @router {
            rewrite ^.*$ /index.html last;
        }
        #.......其他部分省略
  }
```