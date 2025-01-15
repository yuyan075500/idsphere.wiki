# 功能介绍
IDSphere 统一认证平台支持 `Nginx` 代理的路径进行鉴权，针对像 Kibana Dashboard、Consul Server UI 等不需要登录就能访问的应用，确保安全性，就可以使用 Nginx 作为代理，并通过 IDSphere 统一认证平台鉴权后认证才能访问到应用。<br><br>
由于该功能是基于 `Cookie` 技术实现，所以在使用上有一定限制，对客户端应用要求如下：
1. 应用的所在域必须与 IDSphere 统一认证平台域一致，假如 IDSphere 统一认证平台的访问域为：`test.idsphere.cn`，则应用的所在域必须为`*.idsphere.cn`。
2. 不支持使用 `IP` 访问的应用。如：`127.0.0.1`、`localhost`、`192.168.1.10` 等。 
3. 为确保安全不支持非 HTTPS 应用。
# 认证流程
![image](https://github.com/user-attachments/assets/8b5c7f44-55df-4f30-8a5a-77818ee46bbd)
# 认证规则
假设有A、B、C三个客户端应用都配置使用 Nginx 进行代理鉴权，鉴权规则如下：
* 如果用户从未登录，当访问A、B、C三个客户端应用中的任何一个都将跳转至 IDSphere 统一认证平台登录界面。
* 如果用户已经登录，当访问A、B、C三个客户端应用中的任何一个都能直接访问应用。<br><br>

**注意**：Nginx 鉴权仅支持用户名密码方式的认证。
# Nginx 配置
需要确保 `Nginx` 支持 `auth_request` 模块，可以使用命令 `nginx -V` 查看，具体配置如下：
```nginx
server {
	listen 80;

	location / {
		auth_request /auth;
		error_page 401 500 = @error401;
		# 后面是被代理应用的相关配置，此处省略
                ......
	}
	
	location = /auth {
		internal;
		proxy_pass_request_body off;
		proxy_set_header Content-Length "";
		proxy_set_header X-Original-URI $request_uri;
		proxy_set_header Cookie $http_cookie;
		proxy_pass <IDSphere 统一认证平台地址>/api/v1/sso/cookie/auth;
	}

	# 认证失败后的处理
	location @error401 {
		# 跳转至登录页
		return 302 <IDSphere 统一认证平台地址>/login?nginx_redirect_uri=$scheme://$host$request_uri;
	}
}
```
示例中对 `/` 根路径配置了代理鉴权，如果需要对其它路径进行鉴权可以添加其它 `location`，在 `location` 里面添加对应的 `auth_request` 和 `error_page` 配置即可。
# Kubernetes Ingress 配置
配置示例如下：
```yaml
kind: Ingress
apiVersion: networking.k8s.io/v1
metadata:
  name: my-app
  annotations:
    nginx.ingress.kubernetes.io/auth-url: <IDSphere 统一认证平台地址>/api/v1/sso/cookie/auth
    nginx.ingress.kubernetes.io/server-snippet: |
      error_page 401 500 = @login;
      proxy_set_header Cookie $http_cookie;
      location @login {
        return 302 <IDSphere 统一认证平台地址>/login?nginx_redirect_uri=$scheme://$host$request_uri;
      }
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - my-app.idsphere.cn
      secretName: idsphere.cn
  rules:
    - host: my-app.idsphere.cn
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
```