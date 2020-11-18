由于前端写死了https，但proxypool没有添加https中间件的支持只支持http。推荐使用nginx的reverse proxy支持域名的https。以下以Ubuntu为例说明简单的步骤。

需要准备
- 一个申请好并添加了DNS解析的的域名(freenom可以申请免费域名并解析)
- 一台VPS
- 具有使用ssh登录VPS与基本命令行操作的技能

如果以上超纲了，请使用README中的heroku部署。

# 1 部署到VPS

登录到VPS后，下载编译好的版本。

```shell
wget https://github.com/Sansui233/proxypool/releases/download/v0.4.3/proxypool-linux-amd64-v0.4.3.gz # 下载
gzip -d proxypool-linux-amd64-v0.4.3.gz # 解压
mv proxypool-linux-amd64-v0.4.3 proxypool #重命名
chmod 755 proxypool # 赋予执行权限
```

再自行下载配置文件(config.yaml与source.yaml)，放在与proxypool相同目录下，不赘述。

在config.yaml中设置前端显示的端口。由于https，建议值443。

```
# 于config.yaml
port: 443
```

设置环境变量（proxypool服务的端口)。由于nginx需要用到80和443，proxypool不能工作在80与443。以下例子为12580。

```shell
echo "export PORT=12580" >> ~/.bash_profile
source ~/.bash_profile
```

如果之后遇到因为端口冲突导致的启动失败请使用其他端口。记得改完执行source，使用`echo $PORT`查看环境变量是否生效。

> 关于端口占用的问题，诸如“有其他程序已经运行了，可以不用443端口吗”之类的问题。**都可以改**。环境变量与config文件里的端口都可以自己改，请确保自己理解各个端口是怎么工作的。config文件只影响前端显示的内容。实际运行的路径是由环境变量与nginx的反代控制的

后台运行

```shell
./proxypool -c config.yaml &
bg
```

检查前端是否正常工作

```shell
curl http://127.0.0.1:12580
```

# 2 配置nginx

安装nginx。

```shell
sudo apt-get install nginx
```

修改nginx的配置中的server部分，设置reverse proxy到proxypool服务的端口。默认配置文件路径可以使用nginx -h查看，通常入口配置文件中会包含了sites-enable文件夹下的配置。具体情况请按以自己的机器为准。

```
# 于/etc/nginx/sites-enable/default
server {
	listen 80; # 需要设置为80稍后certbot验证使用
	server_name proxypoolss.tk; # 你的域名

	location / {
		proxy_pass http://127.0.0.1:12580/; # proxypool服务的地址
	}
}
```

启动nginx

```
nginx
```

查看是否正常工作

```shell
curl http://127.0.0.1:80
```

# 3 使用Certbot自动颁发安装证书

如果遇到问题，以及详细步骤请根据[Certbot官网](https://certbot.eff.org/)操作。不同平台有差异。

安装snapd。Ubuntu20.4（以及其他某些版本）已经预装了snapd，可以跳过。详细见[Certbot官网](https://certbot.eff.org/)。

安装certbot

``` shell
sudo snap install --classic certbot # 安装
sudo ln -s /snap/bin/certbot /usr/bin/certbot # 程序加入PATH
```

为nginx安装证书。需要根据引导自行完成

```
sudo certbot --nginx
```

重启nginx。
```
nginx -s reload
```

查看是否正常工作
```
curl https://127.0.0.1:443
```

完成，可以使用https访问了。
