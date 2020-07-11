如题：

越来越多的前端应用和模式，需要HTTPS的支持，但开发环境通常没有本地PKI体系，
主要MakeCert软件，这个软件会帮助你可以创建想要使用的SSL证书和Key，可以部署在Nginx或Fastify等系统中，作为开发时使用。


# 安装Mkcert
https://github.com/FiloSottile/mkcert

# 配置Web

# 应用
需要注意是，在实际使用中，需要在客户端环境中，预先安装和配置mkcert的根证书，否则在使用时，会提示无效证书，因为此证书没有可信任的根证书。
