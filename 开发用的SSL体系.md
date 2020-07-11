

越来越多的前端应用和功能，需要HTTPS的支持，但开发环境通常没有本地PKI体系。
虽然可以使用OpenSSL来创建自签名证书，但过程和操作比较复杂。可以考虑使用mkCert软件，来简化操作，其可以帮助你可以创建想要使用的SSL证书和Key，部署在Nginx或Fastify等系统中，支持开发中的使用。



# 安装Mkcert

项目地址在:
https://github.com/FiloSottile/mkcert

以debian为例

```
sudo apt-get update
sudo apt install wget libnss3-tools
```


export VER="v1.4.1" && wget -O mkcert https://github.com/FiloSottile/mkcert/releases/download/${VER}/mkcert-${VER}-linux-amd64

chmod +x  mkcert

sudo mv mkcert /usr/local/bin

$ mkcert -install

# 配置Web

# 应用
需要注意是，在实际使用中，需要在客户端环境中，预先安装和配置mkcert的根证书，否则在使用时，会提示无效证书，因为此证书没有可信任的根证书。
