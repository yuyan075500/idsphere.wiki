# 使用 CAS 3.0 协议
| 接口名称 | 接口地址                  | 请求方法 | <div style="width:400px;">请求参数</div>                  | 请求参数类型 | 返回参数                                                                                  | 
|------|-----------------------|------|-------------------------------------------------------|--------|---------------------------------------------------------------------------------------|
| 登录 | `/login`              | GET  | `service`：客户端应用回调地址，必选。                               | Query  | 在 `URL` 中携带 `ticket` 信息重定向至客户端指定的回调地址。 |
| 票据授权 | `/p3/serviceValidate` | GET  | `service`：客户端应用回调地址，必选。<br>`ticket`：登录成功后获取到的票据信息，必选。 | Query  | `XML` 编码后的用户信息。                                                                       |

认证成功后返回的用户信息包含：`id`、`email`、`name`、`phone_number`和`username`。
# 使用 OAuth 2 协议

| 接口名称    | 接口地址                         | 请求方法        | <div style="width:800px;">请求参数</div>                                                                                                                                                                         | 请求参数类型 | 返回参数                                                                                                                                                                                                                              |
|---------|------------------------------|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 登录    | `/login`                     | GET         | `response_type`：授权类型，固定值 `code`，必选。<br>`client_id`：客户端ID，从 IDSphere 统一认证平台获取，必选。<br>`redirect_uri`：客户端应用回调地址，必选。<br>`state`：状态码，由客户端指定任意值，请求成功后原样返回，必选。<br>`scope`：授权范围，固定值 `openid`，必选。                     | Query  | 在 `URL` 中携带 `code` 和 `state` 信息，重定向至客户端应用指定的回调地址，如：<br>`https://a.com/callback?code=xxxxxx&state=xxxxxx`                                                                                                                          |
| 获取 Token | `/api/v1/sso/oauth/token`    | POST        | `grant_type`：授权类型，固定值 `authorization_code`，必选。<br>`client_id`：客户端ID，从 IDSphere 统一认证平台获取，必选。<br>`redirect_uri`：授权成功后的回调地址，必选。<br>`client_secret`：客户端Secret，从 IDSphere 统一认证平台获取，必选。<br>`code`：登录成功后获取到的授权码，必选。 | Body   | 返回 `Token` 信息，如：<br><pre><code>{<br>  "id_token": "",<br>  "access_token": "",<br>  "token_type": "bearer",<br>  "expires_in": 3600,<br>  "scope": "openid"<br>}</code></pre>`id_token` 和 `access_token` 都是采用 `JWT` 格式生成的`Token`。 |
| 获取用户信息  | `/api/v1/sso/oauth/userinfo` | GET<br>POST | 在请求头中携带 `Authorization` 字段，值为`Bearer <access_token>`，必选。                                                                                                                                                     | Header | JSON格式用户信息。                                                                                                                                                                                                                       |

认证成功后返回的用户信息包含：`id`、`email`、`name`、`phone_number`和`username`。
# 使用 OIDC 协议
`OIDC` 客户端接入参考 `OAuth2.0` 协议接入指南，另外 IDSphere 统一认证平台提供了专属 `OIDC` 配置信息接口，接口地址为：`/.well-known/openid-configuration`。<br><br>
使用 `OIDC` 协议接入，用户授权成功后获取的 JWT Token 的 Claims 信息如下：
```shell
{
    "id": <用户ID>,
    "name": "<用户姓名>",
    "username": "<用户名>",
    "azp": "<ClientID>",
    "policy": "readwrite",
    "nonce": "<授权时传入的nonce参数>",
    "iss": "<externalUrl>",
    "sub": "user-<用户ID>",
    "aud": [
        "<ClientID>"
    ],
    "exp": <过期时间>,
    "nbf": <生效时间>,
    "iat": <签发时间>
}
```
# 使用 SAML 2 协议
`SAML2` 客户端（SP）接入时所需要信息可以通过 IDSphere 统一认证平台的 `IDP` 元数据接口地址获取，接口地址为：`/api/v1/sso/saml/metadata`，用户授权成功后返回的用户信息如下：

| 属性值                              | 属性描述                            |
|----------------------------------|---------------------------------|
| name                             | 姓名                              |
| username                         | 用户名                             |
| email                            | 邮箱地址                            |
| phone_number                     | 电话号码                            |
| IAM_SAML_Attributes_xUserId      | 华为云专属，IAM 用户名                     |
| IAM_SAML_Attributes_redirect_url | 华为云专属，登录成功后的跳地址                 |
| IAM_SAML_Attributes_domain_id    | 华为云专属，配置 IDP（身份提供商）时，自动生成的 `domain_id` |
| IAM_SAML_Attributes_idp_id       | 华为云专属，创建的 IDP（身份提供商）名称        |
| nickName       | 天翼云专属，IAM 用户姓名        |
| accountId | 天翼云专属，账号 ID        |
| userId | 天翼云专属，IAM 用户 ID        |
| idpId | 天翼云专属，IDP（身份提供商）ID        |

# 已通过测试的客户端列表
通过 `CAS3.0`、`OAuth2.0`、`SAML2`、`OIDC` 协议对接成功的SSO客户端如下：

| 客户端名称      | 对接协议名称   | 参考文档                                                                                                |
|:-----------|:---------|-----------------------------------------------------------------------------------------------------|
| Grafana    | OAuth2.0 | [参考文档](#Grafana)      |
| Jenkins    | CAS3.0   | [参考文档](#Jenkins)      |
| Zabbix     | SAML2    | [参考文档](#Zabbix)       |
| 华为云        | SAML2    | [参考文档](#华为云) |
| JumpServer | OAuth2.0 | [参考文档](#Jumpserver)   |
| Jira       | OAuth2.0 | [参考文档](#Jira)         |
| Confluence | OAuth2.0 | [参考文档](#Confluence)   |
| KubePi     | OIDC     | [参考文档](#KubePi)       |
| 阿里云        | SAML2    | [参考文档](#阿里云)       |
| 腾讯云        | SAML2    | [参考文档](#腾讯云)      |
| Minio      | OIDC     | [参考文档](#Minio)        |
| GitLab     | OIDC     | [参考文档](#Gitlab)       |
| 天翼云        | SAML2    | [参考文档](#天翼云)        |
| Rancher    |          | 待测试                                                                                                 |
| 禅道         |          | 待测试                                                                                                 |
| AWS        |          | 待测试                                                                                                 |

如果你有其它第三方系统需要对接可以提交 [Issue](https://github.com/yuyan075500/idsphere/issues 'Issue')。
## Grafana
单点登录协议：OAuth2.0
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Grafana 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![image](https://github.com/user-attachments/assets/d4dc8864-8ba8-404c-8dfa-229a4e11ed54)
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：Grafana 的登录地址。
    * SSO认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：Grafana 的回调地址，默认为：`http[s]://<address>[:<port>]/login/generic_oauth`。<br><br>
2. **Grafana 配置修改**：编辑 `grafana.ini` 配置文件，修改的配置项如下所示：<br><br>
    ```shell
    [server]
    # Grafana登录相关配置
    protocol = http
    http_port = 3000
    domain = 192.168.200.21
    
    [auth]
    # 禁用登录页面，可以自动跳转至 IDSphere 统一认证平台
    disable_login_form = true
    # 允许通过电子邮件查找用户（唯一标识）
    oauth_allow_insecure_email_lookup = true
    
    [auth.generic_oauth]
    # 开启 OAuth 认证
    enabled = true
    # OAuth 认证的名称，便于用户区分
    name = 信息化统一认证中心
    # 允许自动注册用户
    allow_sign_up = true
    # 自动登录
    auto_login = true
    # client_id，在 IDSphere 统一认证平台 Grafana 站点详情中获取
    client_id = tYOvydGyamAQUTcZ
    # client_secret，在 IDSphere 统一认证平台 Grafana 站点详情中获取
    client_secret = GXQzHtPSDAHIKRHuFHpSHarKQjDIIXmG
    # 固定值
    scopes = openid
    # OAuth2 认证地址
    auth_url = <IDSphere 统一认证平台访问地址>/login
    # OAuth2 获取 Token 接口
    token_url = <IDSphere 统一认证平台访问地址>/api/v1/sso/oauth/token
    # OAuth2 获取用户信息接口
    api_url = <IDSphere 统一认证平台访问地址>/api/v1/sso/oauth/userinfo
    ```
## Jenkins
单点登录协议：CAS3.0
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Jenkins 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![image](https://github.com/user-attachments/assets/6fa91a92-1efc-406c-9d95-82b5f1b00567)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Jenkins 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `CAS3.0`。
   * 站点描述：描述信息。
   * 回调地址：Jenkins 的回调地址，默认为：`http[s]://<address>[:<port>]/securityRealm/finishLogin`。<br><br>
2. **插件安装**：登录到 Jenkins 并进入【系统管理】-【插件管理】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/9d1fb87b-145b-4521-accd-19012ac5923c)<br><br>
选中箭头指示的 `CAS` 插件，点击右上角的【安装】，安装完成重启 Jenkins 即可。<br><br>
3. **插件配置**：登录到 Jenkins 并进入【系统管理】-【全局安全配置】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/eafe4980-d740-4839-9a2f-e446079f20d9)
   * 安全域：选择 `CAS`。
   * CAS Server URL：CAS认证地址，为 IDSphere 统一认证平台访问地址，不需要带任何路径。
   * CAS Protocol：选择 `CAS 3.0`。
   * Full Name Attribute：更改为 `name`。
   * Email Attribute：更改为 `email`。<br><br>
    **注意**：如果 IDSphere 统一认证平台的用户登录到 Jenkins 后，用户姓名显示为乱码，引起该问题有可能是 Jenkins 在启动时 `JAVA_OPTS` 要指定使用 `UTF-8` 编码。
## Zabbix
单点登录协议：SAML2
1. **创建密钥和证书**：此证书和密钥用于 Zabbix，可以使用 [在线生成工具](https://www.qvdv.net/tools/qvdv-csrpfx.html "在线生成工具") 创建，建议将证书有效期设置为10年，不设置密码，创建完成后需要下载 CRT 证书和私钥并按以下名称命名：<br><br>
   * sp.key：私钥。
   * sp.crt：证书。<br><br>
2. **获取 IDP 证书**：IDP 的证书在 IDSphere 统一认证平台的【系统设置】-【系统配置】-【密钥证书管理】中获取，需要将此证书保存为 `idp.crt` 文件。<br><br>
3. **上传密钥和证书**：将 `sp.key`、`sp.crt`、`idp.crt` 上传到 Zabbix 站点部署的 `ui/conf/certs/` 目录下，如果 `zabbix.conf.php` 中指定了自定义路径，那么就上传到指定的路径。<br><br>
4. **Zabbix 单点登录配置**：登录到 Zabbix，进入【认证】配置界面，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/4bf24bc7-f1d2-4087-971b-d7241d9039f0)<br><br>
   * 启用 SAML 身份验证：选中复选框以启用 SAML 身份验证。
   * IDP 实体 ID：IDP 的唯一标识符，此处为 IDSphere 统一认证平台访问地址，不需要带任何路径。
   * SSO 服务 URL：用户登录时被重定向到的 URL，此处为：`<IDSphere 统一认证平台访问地址>/login`。
   * Username attribute：固定值 `username`。
   * SP entity ID：通常为 Zabbix 的访问地址，如：`http[s]://<address>[:<port>]`。
   * SP name ID format：固定值 `urn:oasis:names:tc:SAML:2.0:attrname-format:unspecified`。<br><br>
其它选项按图示配置即可，也可以参考 [官方文档](https://www.zabbix.com/documentation/6.0/zh/manual/web_interface/frontend_sections/administration/authentication#advanced-settings "官方文档") 进行其它配置。<br><br>
5. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Zabbix 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![1736907567295](https://github.com/user-attachments/assets/1b0c9de6-f764-4fc2-8c41-a943293acf1d)<br><br>
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Zabbix 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `SAML2`。
   * 站点描述：描述信息。
   * SP EntityID：Zabbix 的 SP EntityID，与 Zabbix【认证】配置界面中的保持一致。
   * SP 证书：将 `sp.crt` 文件内容粘贴到此处。
## Jumpserver
单点登录协议：OAuth2.0
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 JumpServer 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![image](https://github.com/user-attachments/assets/2aeb4730-b4b4-4d39-b878-c9e67dd1f67c)<br><br>
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：JumpServer 的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：JumpServer 的回调地址，默认为：`http[s]://<address>[:<port>]/core/auth/oauth2/callback/`。<br><br>
2. **JumpServer 配置**：登录到 JumpServer 并进入【认证设置】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/4bf746a3-06d4-46df-abbd-7a801fa3bce5)<br><br>
![image](https://github.com/user-attachments/assets/3eb2a5d0-1aa2-4152-9a93-161dd9d61d10)<br><br>
   * 启用 OAuth2 认证：启用。
   * 服务提供商：便于用户区分，在 JumpServer 登录页可以看到此名称。
   * 图标：在登录的时候会展示。
   * 客户端 ID：在 IDSphere 统一认证平台 Jumpserver 站点详情中获取。
   * 客户端密钥：在 IDSphere 统一认证平台 Jumpserver 站点详情中获取。
   * Token 获取方法：选择 `POST`。
   * 范围：指定为：`openid`。
   * 授权端点地址：`<IDSphere 统一认证平台访问地址>/login`。
   * token 端点地址：`<IDSphere 统一认证平台访问地址>/v1/sso/oauth/token`。
   * 用户信息端点地址：`<IDSphere 统一认证平台访问地址>/v1/sso/oauth/userinfo`。
   * 注销会话端点地址：`<IDSphere 统一认证平台访问地址>/logout`，IDSphere 统一认证平台不支持单点注销，这是一个伪地址。
   * 同步注销：不启用。
   * 总是更新用户信息：启用。
   * 用户属于映射：平台返回的字段有：`name`、`email`、`username`、`phone_number` 可根据实际需要填写。
## Jira
单点登录协议：OAuth2。
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Jira 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![image](https://github.com/user-attachments/assets/5a45d15b-f0f6-4f69-b5dd-dfa3b9475002)<br><br>
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Jira 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `OAuth2`。
   * 站点描述：描述信息。
   * 回调地址：Jira 的回调地址，默认为：`http[s]://<address>[:<port>]/plugins/servlet/oauth/callback`。<br><br>
2. **应用安装**：登录到 Jira 并点击右上角齿轮进入【管理应用】，在应用商店搜索“OIDC SSO”，找到如下图所示的插件并安装。<br><br>
![image](https://github.com/user-attachments/assets/6ebd8001-916c-4767-8771-f48ff2e9b3b2)<br><br>
应用安装完成后根据提示申请1个30天免费适用的 License，并激活。Licence 过期后，无法使用单点登录，可以注册一个 Atlassian 账号，每月都可以申请一个30天的免费 License。<br><br>
3. **应用配置**：登录到 Jira 并点击右上角齿轮进入【管理应用】，点击左侧的【miniOrange OAuth/OIDC SSO】进入 OIDC 配置，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/31579e52-5612-47a3-a84b-94820f170448)<br><br>
点击【Add New App】按钮创建一个身份提供商，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/a1599eb2-0f84-4abc-8432-66d7b123a2b1)<br><br>
选择【Custom OAuth】创建一个自定义 OAuth 应用，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/e034f32d-fd62-4977-a159-d64b20fba6de)<br><br>
将 OAuth 的配置信息填到下面的表单中，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/276b7573-1ffd-41dc-aa9f-406c41612c7e)<br><br>
   * Custom App Name：可以自定义，用于显示在 Jira 的登录页。
   * Client Id：在 IDSphere 统一认证平台的站点详情中获取。
   * Client Secret：在 IDSphere 统一认证平台的站点详情中获取。
   * Scope：`openid`。
   * Authorization Endpoint：`<IDSphere 统一认证平台访问地址>/login`。
   * Access Token Endpoint：`<IDSphere 统一认证平台访问地址>/api/v1/sso/oauth/token`。
   * User Info Endpoint：`<IDSphere 统一认证平台访问地址>/api/v1/sso/oauth/userinfo`。<br><br>
   配置完成后点击【Save】保存。 <br><br>
   **注意**：在此页面显示了 Jira 正确的 `Callback URL`，可以将此地址复制到 IDSphere 统一认证平台的 Jira 站点配置中作为回调地址。<br><br>
4. **用户配置**：点击左侧的【User Profile】，需要进行用户属性配置，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/b59d16c8-64a8-46bd-91ad-e77e50fa0f16)<br><br>
   * Username Attribute：`username`。
   * Email Attribute：`email`。
   * Full Name Attribute：`name`。<br><br>
   **注意**：建议将 `User Profile Mapping` 选项开启，以便自动更新用户信息到已存在的用户。<br><br>
6. **高级设置**：接上步，点击左侧的【Advanced Settings】找到 `Send Parameters in Token Endpoint`，将值更改为 `Http Body`，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/6286bcae-177d-4e54-aa12-ed0f2e5045c9)
## Confluence
单点登录协议：OAuth2。<br><br>
Confluence 的配置文件与 Jira 一样，请参考 [Jira配置方法](#Jira) 即可。
## KubePi
单点登录协议：OIDC
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Kubepi 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![image](https://github.com/user-attachments/assets/50bdc024-1c59-493e-b36f-dcd190bb354c)<br><br>
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：Kubepi 控制台的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：Kubepi 的回调地址，默认为：`http[s]://<address>[:<port>]/kubepi/api/v1/sso/callback`。<br><br>
2. **Kubepi OIDC 配置**：登录进 Kubepi 控制台，点击左侧【用户管理】-【SSO】如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/2d09cd26-bf99-4c79-a6b3-fef438476e60)<br><br>
    * 协议：选择 `OpenID Connect`。
    * 接口地址：指定 OIDC 提供商（平台）的配置地址，默认为 IDSphere 统一认证平台访问地址，Kubepi 会默认在此路径后面加上`/.well-known/openid-configuration`
    * 客户端 ID：在 IDSphere 统一认证平台 KubePi 站点详情中获取。
    * 客户端密钥：在 IDSphere 统一认证平台 KUbePI 站点详情中获取。<br><br>
    填写完成后点击【Save】并重启 Kubepi。<br><br>
    **注意**：请确保 IDSphere 统一认证平台的访问站点 URL 配置正确。
## Minio
单点登录协议：OIDC
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Minio 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![image](https://github.com/user-attachments/assets/2809de69-6f93-41f3-843d-0040e5fd9e56)<br><br>
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：Minio 控制台的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：Minio 的回调地址，默认为：`http[s]://<address>[:<port>]/oauth_callback`。<br><br>
2. **Minio OIDC配置**：登录进 Minio 控制台，点击左侧【Identity】-【OpenID】-【Create Configuration】创建一个 OIDC 的提供商，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/581224a7-527c-40db-be7e-3fa77ee3661b)<br><br>
    * Name：指定一个 OIDC 提供商的名称，建议是英文，经测试中文显示会有问题。
    * Config URL：指定 OIDC 提供商（ IDSphere 统一认证平台）的配置地址，默认：`<IDSphere 统一认证平台访问地址>/.well-known/openid-configuration`。
    * Client ID：在 IDSphere 统一认证平台 Minio 站点详情中获取。
    * Client Secret：在 IDSphere 统一认证平台 Minio 站点详情中获取。<br><br>
    填写完成后点击【Save】并重启 Minio 即可生效。<br><br>
   **注意**：默认使用 OIDC 单点登录到 Minio 的用户策略是 `readwrite`，另外还需要确保 IDSphere 统一认证平台的访问站点 URL 配置正确。
## Gitlab
单点登录协议：OIDC
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 GitLab 站点信息注册到 IDSphere 统一认证平台，配置如下所示：<br><br>
![image](https://github.com/user-attachments/assets/71678e86-d2f2-45bf-8a9d-7e0974b16a44)<br><br>
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：GitLab 的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：GitLab 的回调地址，默认为：`http[s]://<address>[:<port>]/users/auth/openid_connect/callback`。<br><br>
2. **GitLab配置**：编辑 GitLab 的配置文件，通常是 `gitlab.rb` 文件中添加如下配置：
   ```shell
   gitlab_rails['omniauth_enabled'] = true
   gitlab_rails['omniauth_allow_single_sign_on'] = ['openid_connect']
   gitlab_rails['omniauth_sync_email_from_provider'] = 'openid_connect'
   gitlab_rails['omniauth_sync_profile_from_provider'] = ['openid_connect']
   gitlab_rails['omniauth_sync_profile_attributes'] = ['email']
   gitlab_rails['omniauth_auto_sign_in_with_provider'] = 'openid_connect'
   gitlab_rails['omniauth_block_auto_created_users'] = true
   gitlab_rails['omniauth_auto_link_user'] = ['openid_connect']
   gitlab_rails['omniauth_providers'] = [
     {
       name: "openid_connect",
       label: "IDSphere 统一认证中心",
       args: {
         name: "openid_connect",
         scope: ["openid"],
         response_type: "code",
         issuer: "<IDSphere 统一认证平台访问地址>",
         discovery: true,
         client_auth_method: "query",
         uid_field: "sub",
         send_scope_to_token_endpoint: "false",
         client_options: {
           identifier: "<Client Id>",
           secret: "<Client Secret>",
           redirect_uri: "<你的GitLab访问地址>/users/auth/openid_connect/callback"
         }
       }
     }
   ]
   ```
    * omniauth_enabled：`true`，表示启用外部身份验证。
    * omniauth_allow_single_sign_on：固定值 `openid_connect`，表示通过 OpenID Connect 提供单点登录（SSO）。
    * omniauth_sync_email_from_provider：固定值 `openid_connect`，表示通过 OpenID Connect 同步用户邮箱。
    * omniauth_sync_profile_from_provider：固定值 `openid_connect`，表示通过 OpenID Connect 同步个人信息。
    * omniauth_sync_profile_attributes：更改为 `email`，指定每次授权都要从指定的外部身份提供商同步的用户属性。
    * omniauth_auto_sign_in_with_provider：固定值 `openid_connect`，启用自动登录，并指定使用 OpenID Connect。
    * omniauth_block_auto_created_users：`true`，启用自动创建用户，新用户将会锁定，需要管理员解锁后才可以使用。
    * omniauth_auto_link_user：`true`，表示自动关联一个 GitLab 中存在的用户。
    * omniauth_providers：关于 OpenID Connect 的详细配置。<br><br>
   关于 `omniauth_providers` 配置说明如下：
    * name：固定值 `openid_connect`。
    * label：显示在 GitLab 登录页面上的按钮名称。
    * args.name： 固定值 `openid_connect`。
    * args.scope：指定请求的权限范围，默认为 `openid`。
    * args.response_type：固定值 `code`。
    * args.issuer：指定 OIDC 服务器的地址，为后端服务配置文件中指定的 `externalUrl` 值。
    * args.discovery：自动发现 OIDC 服务器的元数据，默认为 `true`。
    * args.client_auth_method：固定值 `query`。
    * args.uid_field：固定值 `sub`。
    * args.send_scope_to_token_endpoint：固定值 `false`。
    * args.client_options.identifier：指定客户端的 ID，在 IDSphere 统一认证平台 Gitlab 站点详情中获取。
    * args.client_options.secret：指定客户端的密钥，在 IDSphere 统一认证平台 Gitlab 站点详情中获取。
    * args.client_options.redirect_uri：指定回调地址，默认为 `http[s]://<address>[:<port>]/users/auth/openid_connect/callback`。<br><br>

    **注意**：如果你 GitLab 中的用户来源于 LDAP，那么在配置的时候，需要将 `omniauth_auto_link_ldap_user` 设置为 `true`，这样当使用 OIDC 登录时，GitLab 会自动关联 LDAP 中的用户。
## 华为云
## 阿里云
## 腾讯云
## 天翼云