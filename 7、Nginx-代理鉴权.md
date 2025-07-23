# 功能介绍
IDSphere 统一认证平台支持 `Nginx` 代理的路径进行鉴权，针对像 Kibana Dashboard、Consul Server UI 等不需要登录就能访问的应用，可以确保其安全性。其前端使用 Nginx 作为代理，并通过 IDSphere 统一认证平台鉴权后认证才能访问到应用。<br><br>
# 认证规则
假设有 A、B、C 三个客户端应用，其它 A、B 都配置使用 Nginx 进行代理鉴权，C是使用的 CAS3.0、OAuth2 或 SAML2，鉴权规则如下：
* 如果用户从未到 IDSphere 统一认证平台认证过，当访问 A、B、C 三个客户端应用中的任何一个都将跳转至 IDSphere 统一认证平台登录界面。
* 如果用户已从 IDSphere 统一认证平台认证过，当访问 A、B、C 三个客户端应用中的任何一个都能直接跳转至应用。
# 客户端配置
## Nginx 配置
需要确保 `Nginx` 支持 `auth_request` 模块，可以使用命令 `nginx -V` 查看，具体配置如下：
```nginx configuration
server {
	listen 80;

	# 代理的应用路径
	location / {
		# 认证的接口地址
		auth_request /auth;
		error_page 401 500 = @error401;
		# 后面自行添加是被代理应用的相关配置，此处省略
	}
	
	# 认证相关配置
	location = /auth {
		internal;
		proxy_pass_request_body off;
		proxy_set_header Content-Length "";
		proxy_set_header X-Original-URI $request_uri;
		proxy_set_header Cookie $http_cookie;
		# 实际的认证地址
		proxy_pass <IDSphere 统一认证平台地址>/api/v1/sso/cookie/auth;
	}
	
	# 回调接口地址，这里可以自定义，在添加站点的时候需要使用到此地址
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
		# 跳转至登录页，并携带回调地址
		return 302 <IDSphere 统一认证平台地址>/login?nginx_redirect_uri=$scheme://$host/callback;
	}
}
```
示例中对 `/` 根路径配置了代理鉴权，如果需要对其它路径进行鉴权可以添加其它 `location` 块，在 `location` 块里面再添加对应的 `auth_request` 和 `error_page` 配置即可。
## Kubernetes Ingress 配置
部署在 Kubernetes 中的应用需要实现登录拦截与单点登录功能较为复杂，步骤如下：
1. 创建一个用于处理回调请求的服务，这个服务就是基于 Nginx 实现，服务配置如下：
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: nginx-callback-conf
  namespace: default
data:
  default.conf: |
    server {
        listen 80;
        
        location = /callback {
            if ($arg_token = "") {
                return 400 "Missing token";
            }

            add_header Set-Cookie "auth_token=$arg_token; Path=/; Secure; HttpOnly; SameSite=None";
            return 302 /;
        }
    }
    
---

kind: Deployment
apiVersion: apps/v1
metadata:
  name: sso-callback-handler
  namespace: default
  labels:
    app: sso-callback-handler
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sso-callback-handler
  template:
    metadata:
      labels:
        app: sso-callback-handler
    spec:
      volumes:
        - name: nginx-conf
          configMap:
            name: nginx-callback-conf
            items:
              - key: default.conf
                path: default.conf
            defaultMode: 420
      containers:
        - name: nginx
          image: swr.cn-east-3.myhuaweicloud.com/wlyc-common/nginx:1.26
          volumeMounts:
            - name: nginx-conf
              mountPath: /etc/nginx/conf.d
          imagePullPolicy: IfNotPresent
      restartPolicy: Always

---

kind: Service
apiVersion: v1
metadata:
  name: sso-callback-handler
  namespace: default
spec:
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  selector:
    app: sso-callback-handler
  type: ClusterIP
```
**注意**：如果在同一个名称空间下有多个需要拦截的应用，此服务只需要创建一个即可。<br><br>
2. 配置客户端应用，实现登录拦截
```yaml
kind: Ingress
apiVersion: networking.k8s.io/v1
metadata:
  name: <Ingress 名称>
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/auth-url: <IDSphere 统一认证平台地址>/api/v1/sso/cookie/auth
    nginx.ingress.kubernetes.io/server-snippet: |
      error_page 401 500 = @login;
      proxy_set_header Cookie $http_cookie;
      location @login {
        return 302 <IDSphere 统一认证平台地址>/login?nginx_redirect_uri=$scheme://$host/callback;
      }
spec:
  ingressClassName: nginx
  tls: []
  rules:
    - host: <应用的访问域名>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <应用关联的 Service>
                port:
                  number: 80
```
3. 实现回调接口
```yaml
kind: Ingress
apiVersion: networking.k8s.io/v1
metadata:
  name: nginx-callback
  namespace: default
spec:
  ingressClassName: nginx
  tls: []
  rules:
    - host: <应用的访问域名>
      http:
        paths:
          - path: /callback
            pathType: Prefix
            backend:
              service:
                name: sso-callback-handler
                port:
                  number: 80
```
**注意**：实现回调接口的域名和客户端应用的域名必须保持一致，万不可以写在一个 Ingress 配置清单文件中，否则会导致无限循环。
# 站点配置
登录到平台，点击【资产管理】-【站点管理】-【新增】，配置如下所示：
[image](https://github.com/user-attachments/assets/1b2f5aff-2056-4571-92d3-1dcfeab100d7)
* 站点名称：指定一个名称，便于用户区分。
* 登录地址：Nginx 站点的访问地址。
* SSO 认证：启用。
* 认证类型：选择 `Nginx`。
* 站点描述：描述信息。
* 回调地址：Nginx 站点中配置的回调接口地址。
