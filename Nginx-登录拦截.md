# Nginx 代理鉴权
此功能可以针对 `Nginx` 代理的路径进行鉴权，以实现基于 `Cookie` 的单点登录。如：Kibana Dashboard、Consul Server UI等其它所有不需要鉴权就能访问的页面，为了确保安全性，那么可以使用Nginx作为代理，使其需要认证才能访问。<br><br>
由于该功能是基=于基于 `Cookie` 实现，所以在使用上有一定限制，要求如下：
1. 客户端的所在域必须与 IDSphere 统一认证平台域一致，假如IDSphere 统一认证平台的访问域为：`test.idsphere.cn`，则客户端的所在域必须为`xxx.idsphere.cn`。
2. 不支持使用 `IP` 访问的客户端。如：`127.0.0.1`、`localhost`、`192.168.1.10`。 
3. 不支持非HTTPS应用。
# 认证流程
![img.png](sso_example/img/nginx.jpg)
## 认证规则
假设有A、B、C三个客户端应用都使用Nginx进行代理鉴权，鉴权规则如下：
* 如果用户未登录，当访问A、B、C三个客户端应用中的任何一个都将跳转至IDSphere 统一认证平台登录界面。
* 如果用户已经登录，当访问A、B、C三个客户端应用中的任何一个都能直接访问应用。
# Nginx 配置
在开始配置前请确保 `Nginx` 支持 `auth_request` 模块，可以使用命令 `nginx -V` 查看，具体配置如下：
```nginx
server {
	listen 80;

	location / {
		auth_request /auth;
		error_page 401 500 = @error401;
		# 后面是被代理应用的相关配置
	}
	
	location = /auth {
		internal;
		proxy_pass_request_body off;
		proxy_set_header Content-Length "";
		proxy_set_header X-Original-URI $request_uri;
		proxy_set_header Cookie $http_cookie;
		proxy_pass <externalUrl>/api/v1/sso/cookie/auth;
	}

	# 认证失败后的处理
	location @error401 {
		# 跳转至登录页
		return 302 <externalUrl>/login?nginx_redirect_uri=$scheme://$host$request_uri;
	}
}
```
在上面的示例中对 `/` 根路径进行了代理鉴权，如果需要对其它路径进行鉴权可以添加其它 `location`，在 `location` 里面添加对应的 `auth_request` 和 `error_page`。
# Kubernetes Ingress 配置
此功能同样支持在 `Kubernetes` 中使用 `Ingress` 进行配置，示例如下：
```yaml
kind: Ingress
apiVersion: networking.k8s.io/v1
metadata:
  name: my-app
  annotations:
    nginx.ingress.kubernetes.io/auth-url: <externalUrl>/api/v1/sso/cookie/auth
    nginx.ingress.kubernetes.io/server-snippet: |
      error_page 401 500 = @login;
      proxy_set_header Cookie $http_cookie;
      location @login {
        return 302 <externalUrl>/login?nginx_redirect_uri=$scheme://$host$request_uri;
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