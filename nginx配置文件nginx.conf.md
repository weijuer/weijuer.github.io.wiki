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