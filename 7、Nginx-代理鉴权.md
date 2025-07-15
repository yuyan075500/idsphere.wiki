# 功能介绍
IDSphere 统一认证平台支持 `Nginx` 代理的路径进行鉴权，针对像 Kibana Dashboard、Consul Server UI 等不需要登录就能访问的应用，可以确保其安全性。其前端使用 Nginx 作为代理，并通过 IDSphere 统一认证平台鉴权后认证才能访问到应用。<br><br>
# 认证规则
假设有 A、B、C 三个客户端应用，其它 A、B 都配置使用 Nginx 进行代理鉴权，C是使用的 CAS3.0、OAuth2 或 SAML2，鉴权规则如下：
* 如果用户从未到 IDSphere 统一认证平台认证过，当访问 A、B、C 三个客户端应用中的任何一个都将跳转至 IDSphere 统一认证平台登录界面。
* 如果用户已从 IDSphere 统一认证平台认证过，当访问 A、B、C 三个客户端应用中的任何一个都能直接跳转至应用。
# 客户端配置
## Nginx 配置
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
	
	location = /callback {

            if ($arg_token = "") {
                return 400 "Missing token";
            }
    
            # HTTPS 站点使用以下配置
            #add_header Set-Cookie "auth_token=$arg_token; Path=/; Secure; HttpOnly; SameSite=None";
    
            # HTTP 站点使用以下配置，否则 Cookie 无法写入，会导致登录失败
            add_header Set-Cookie "auth_token=$arg_token; Path=/; HttpOnly";
            return 302 /;
        }

	# 认证失败后的处理
	location @error401 {
		# 跳转至登录页
		return 302 <IDSphere 统一认证平台地址>/login?nginx_redirect_uri=$scheme://$host$request_uri;
	}
}
```
示例中对 `/` 根路径配置了代理鉴权，如果需要对其它路径进行鉴权可以添加其它 `location`，在 `location` 里面添加对应的 `auth_request` 和 `error_page` 配置即可。
## Kubernetes Ingress 配置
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
# 站点配置
登录到平台，点击【资产管理】-【站点管理】-【新增】，配置如下所示：
<img width="991" height="703" alt="1752560094781" src="https://github.com/user-attachments/assets/1b2f5aff-2056-4571-92d3-1dcfeab100d7" />
* 站点名称：指定一个名称，便于用户区分。
* 登录地址：Nginx 站点的访问地址。
* SSO 认证：启用。
* 认证类型：选择 `Nginx`。
* 站点描述：描述信息。
* 回调地址：Nginx 站点配置的回调地址。
