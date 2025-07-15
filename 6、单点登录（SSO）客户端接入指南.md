# 使用 CAS 3.0 协议
| 接口名称 | 接口地址                  | 请求方法 | 请求参数                                                  | 请求参数类型 | 返回参数                                   | 
|------|-----------------------|------|-------------------------------------------------------|--------|----------------------------------------|
| 登录   | `/login`              | GET  | `service`：客户端应用回调地址，必选。                               | Query  | 在 `URL` 中携带 `ticket` 信息重定向至客户端指定的回调地址。 |
| 票据授权 | `/p3/serviceValidate` | GET  | `service`：客户端应用回调地址，必选。<br>`ticket`：登录成功后获取到的票据信息，必选。 | Query  | `XML` 编码后的用户信息。                        |

认证成功后返回的用户信息包含：`id`、`email`、`name`、`phone_number`和`username`。
# 使用 OAuth 2 协议

| 接口名称     | 接口地址                         | 请求方法        | 请求参数                                                                                                                                                                                                         | 请求参数类型 | 返回参数                                                                                                                                                                                                                              |
|----------|------------------------------|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 登录       | `/login`                     | GET         | `response_type`：授权类型，固定值 `code`，必选。<br>`client_id`：客户端ID，从 IDSphere 统一认证平台获取，必选。<br>`redirect_uri`：客户端应用回调地址，必选。<br>`state`：状态码，由客户端指定任意值，请求成功后原样返回，必选。<br>`scope`：授权范围，固定值 `openid`，必选。                     | Query  | 在 `URL` 中携带 `code` 和 `state` 信息，重定向至客户端应用指定的回调地址，如：<br>`https://a.com/callback?code=xxxxxx&state=xxxxxx`                                                                                                                          |
| 获取 Token | `/api/v1/sso/oauth/token`    | POST        | `grant_type`：授权类型，固定值 `authorization_code`，必选。<br>`client_id`：客户端ID，从 IDSphere 统一认证平台获取，必选。<br>`redirect_uri`：授权成功后的回调地址，必选。<br>`client_secret`：客户端Secret，从 IDSphere 统一认证平台获取，必选。<br>`code`：登录成功后获取到的授权码，必选。 | Body   | 返回 `Token` 信息，如：<br><pre><code>{<br>  "id_token": "",<br>  "access_token": "",<br>  "token_type": "bearer",<br>  "expires_in": 3600,<br>  "scope": "openid"<br>}</code></pre>`id_token` 和 `access_token` 都是采用 `JWT` 格式生成的`Token`。 |
| 获取用户信息   | `/api/v1/sso/oauth/userinfo` | GET<br>POST | 在请求头中携带 `Authorization` 字段，值为`Bearer <access_token>`，必选。                                                                                                                                                     | Header | JSON格式用户信息。                                                                                                                                                                                                                       |

认证成功后返回的用户信息包含：`id`、`email`、`name`、`phone_number`、`username` 和 `sub`。
# 使用 OIDC 协议
`OIDC` 客户端接入参考 `OAuth2.0` 协议接入指南，另外 IDSphere 统一认证平台提供了专属 `OIDC` 配置信息接口，接口地址为：`/.well-known/openid-configuration`。<br><br>
使用 `OIDC` 协议接入，用户授权成功后获取的 JWT Token 的 Claims 信息如下：
```shell
{
    "id": <用户ID>,
    "name": "<用户姓名>",
    "username": "<用户名>",
    "preferred_username": "<用户姓名>",
    "azp": "<ClientID>",
    "policy": "readwrite",
    "nonce": "<授权时传入的nonce参数>",
    "realm_access": [
        "roles": []
    ],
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
**注意**：使用 OIDC 协议需要确保【系统设置】-【系统配置】-【站点基本配置】中的访问站点 URL 配置正确。
# 使用 SAML 2 协议
`SAML2` 客户端（SP）接入时所需要信息可以通过 IDSphere 统一认证平台的 `IDP` 元数据接口地址获取，接口地址为：`/api/v1/sso/saml/metadata`，用户授权成功后返回的用户属性信息如下：

| 属性值                              | 属性描述                                   |
|----------------------------------|----------------------------------------|
| name                             | 姓名                                     |
| username                         | 用户名，如果是 AWS 这里返回的是邮箱地址                 |
| email                            | 邮箱地址                                   |
| phone_number                     | 电话号码                                   |
| IAM_SAML_Attributes_xUserId      | 华为云专属，IAM 用户名                          |
| IAM_SAML_Attributes_redirect_url | 华为云专属，登录成功后的跳地址                        |
| IAM_SAML_Attributes_domain_id    | 华为云专属，配置 IDP（身份提供商）时，自动生成的 `domain_id` |
| IAM_SAML_Attributes_idp_id       | 华为云专属，创建的 IDP（身份提供商）名称                 |
| nickName                         | 天翼云专属，IAM 用户姓名                         |
| accountId                        | 天翼云专属，账号 ID                            |
| userId                           | 天翼云专属，IAM 用户 ID                        |
| idpId                            | 天翼云专属，IDP（身份提供商）ID                     |

另外在 SAMLResponse 中返回的 NameID 是用户名，格式默认为 `urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified`。如果 是 AWS 则返回的是用户邮箱地址，格式为 `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`。

**注意**：使用 SAML2 协议需要确保【系统设置】-【系统配置】-【站点基本配置】中的访问站点 URL 配置正确。
# 已通过测试的客户端列表
通过 `CAS3.0`、`OAuth2.0`、`SAML2`、`OIDC` 协议对接成功的SSO客户端如下：

| 客户端名称          | 对接协议名称   | 参考文档                   |
|:---------------|:---------|------------------------|
| Grafana        | OAuth2.0 | [参考文档](#Grafana)       |
| Jenkins        | CAS3.0   | [参考文档](#Jenkins)       |
| Zabbix         | SAML2    | [参考文档](#Zabbix)        |
| Minio          | OIDC     | [参考文档](#Minio)         |
| GitLab         | OIDC     | [参考文档](#Gitlab)        |
| JumpServer 企业版 | OAuth2.0 | [参考文档](#Jumpserver)    |
| JumpServer 开源版 | CAS3.0   | [参考文档](#JumpserverCAS) |
| Jira           | OAuth2.0 | [参考文档](#Jira)          |
| Confluence     | OAuth2.0 | [参考文档](#Confluence)    |
| KubePi         | OIDC     | [参考文档](#KubePi)        |
| 华为云            | SAML2    | [参考文档](#华为云)           |
| 阿里云            | SAML2    | [参考文档](#阿里云)           |
| 腾讯云            | SAML2    | [参考文档](#腾讯云)           |
| 天翼云            | SAML2    | [参考文档](#天翼云)           |
| Rancher        | OIDC     | [参考文档](#Rancher)       |
| 禅道             | OIDC     | [参考文档](#禅道)            |
| AWS            | SAML2    | [参考文档](#AWS)           |
| Harbor         | OIDC     | [参考文档](#Harbor)        |
| EMQX 企业版       | OIDC     | [参考文档](#EMQX)          |

如果你有其它第三方系统需要对接可以提交 [Issue](https://github.com/yuyan075500/idsphere/issues 'Issue')。
## Grafana
单点登录协议：OAuth2.0
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Grafana 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/d4dc8864-8ba8-404c-8dfa-229a4e11ed54)
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：Grafana 的登录地址。
    * SSO认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：Grafana 的回调地址，默认为：`http[s]://<address>[:<port>]/login/generic_oauth`。
2. **Grafana 配置修改**：编辑 `grafana.ini` 配置文件，修改的配置项如下所示：<br><br>
    ```shell
    [server]
    # Grafana 登录相关配置
    protocol = http
    http_port = 3000
    domain = 192.168.200.21
    
    [auth]
    # 禁用登录页面，禁用后可以自动跳转至 IDSphere 统一认证平台
    disable_login_form = true
    # 允许通过电子邮件查找用户（唯一标识）
    oauth_allow_insecure_email_lookup = true
    
    [auth.generic_oauth]
    # 开启 OAuth 认证
    enabled = true
    # OAuth 认证的名称，便于用户区分
    name = IDSphere 统一认证平台
    # 允许自动注册用户
    allow_sign_up = true
    # 开启自动登录
    auto_login = true
    # client_id，在 IDSphere 统一认证平台 Grafana 站点详情中获取
    client_id = tYOvydGyamAQUTcZ
    # client_secret，在 IDSphere 统一认证平台 Grafana 站点详情中获取
    client_secret = GXQzHtPSDAHIKRHuFHpSHarKQjDIIXmG
    # 固定值
    scopes = openid
    # OAuth2 登录接口
    auth_url = <IDSphere 统一认证平台访问地址>/login
    # OAuth2 获取 Token 接口
    token_url = <IDSphere 统一认证平台访问地址>/api/v1/sso/oauth/token
    # OAuth2 获取用户信息接口
    api_url = <IDSphere 统一认证平台访问地址>/api/v1/sso/oauth/userinfo
    ```
## Jenkins
单点登录协议：CAS3.0
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Jenkins 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/6fa91a92-1efc-406c-9d95-82b5f1b00567)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Jenkins 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `CAS3.0`。
   * 站点描述：描述信息。
   * 回调地址：Jenkins 的回调地址，默认为：`http[s]://<address>[:<port>]/securityRealm/finishLogin`。
2. **插件安装**：登录到 Jenkins 并进入【系统管理】-【插件管理】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/9d1fb87b-145b-4521-accd-19012ac5923c)<br><br>
选中箭头指示的 `CAS` 插件，点击右上角的【安装】，安装完成重启 Jenkins 即可。
3. **插件配置**：登录到 Jenkins 并进入【系统管理】-【全局安全配置】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/eafe4980-d740-4839-9a2f-e446079f20d9)
   * 安全域：选择 `CAS`。
   * CAS Server URL：CAS认证地址，为 IDSphere 统一认证平台访问地址，不需要带任何路径。
   * CAS Protocol：选择 `CAS 3.0`。
   * Full Name Attribute：更改为 `name`。
   * Email Attribute：更改为 `email`。<br><br>
    **注意**：如果 IDSphere 统一认证平台的用户登录到 Jenkins 后，若用户姓名显示为乱码，引起该问题有可能是 Jenkins 在启动时 `JAVA_OPTS` 要指定使用 `UTF-8` 编码。
## Zabbix
单点登录协议：SAML2
1. **创建密钥和证书**：此证书和密钥用于 Zabbix，可以使用 [在线生成工具](https://www.qvdv.net/tools/qvdv-csrpfx.html "在线生成工具") 创建，建议将证书有效期设置为10年，不设置密码，创建完成后需要下载 CRT 证书和私钥并按以下名称命名：
   * sp.key：私钥。
   * sp.crt：证书。
2. **获取 IDP 证书**：IDP 的证书在 IDSphere 统一认证平台的【系统设置】-【系统配置】-【密钥证书管理】中获取，需要将此证书保存为 `idp.crt` 文件。
3. **上传密钥和证书**：将 `sp.key`、`sp.crt`、`idp.crt` 上传到 Zabbix 站点部署的 `ui/conf/certs/` 目录下，如果 `zabbix.conf.php` 中指定了自定义路径，那么就上传到指定的路径。
4. **Zabbix 单点登录配置**：登录到 Zabbix，进入【认证】配置界面，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/4bf24bc7-f1d2-4087-971b-d7241d9039f0)<br><br>
   * 启用 SAML 身份验证：选中复选框以启用 SAML 身份验证。
   * IDP 实体 ID：IDP 的唯一标识符，此处为 IDSphere 统一认证平台访问地址，不需要带任何路径。
   * SSO 服务 URL：用户登录时被重定向到的 URL，此处为：`<IDSphere 统一认证平台访问地址>/login`。
   * Username attribute：固定值 `username`。
   * SP entity ID：通常为 Zabbix 的访问地址，如：`http[s]://<address>[:<port>]`。
   * SP name ID format：固定值 `urn:oasis:names:tc:SAML:2.0:attrname-format:unspecified`。
其它选项按图示配置即可，也可以参考 [官方文档](https://www.zabbix.com/documentation/6.0/zh/manual/web_interface/frontend_sections/administration/authentication#advanced-settings "官方文档") 进行其它配置。
5. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Zabbix 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![1736910873764](https://github.com/user-attachments/assets/b5b9a997-16ab-46a9-8e4d-5917e43003d2)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Zabbix 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `SAML2`。
   * 站点描述：描述信息。
   * SP EntityID：Zabbix 的 SP EntityID，与 Zabbix【认证】配置界面中的保持一致。
   * SP 证书：将 `sp.crt` 文件内容粘贴到此处。
## Jumpserver
单点登录协议：OAuth2.0（仅 Jumpserver 企业版支持）
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 JumpServer 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/2aeb4730-b4b4-4d39-b878-c9e67dd1f67c)
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：JumpServer 的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：JumpServer 的回调地址，默认为：`http[s]://<address>[:<port>]/core/auth/oauth2/callback/`。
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
   * 注销会话端点地址：`<IDSphere 统一认证平台访问地址>/logout`，不支持单点注销，这是一个伪地址。
   * 同步注销：不启用。
   * 总是更新用户信息：启用。
   * 用户属于映射：平台返回的字段有：`name`、`email`、`username`、`phone_number` 可根据实际需要填写。
## JumpserverCAS
单点登录协议：CAS3.0
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 JumpServer 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/907f7d77-e992-4109-acce-21cc2e3df5ec)<br><br>
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：JumpServer 的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `CAS3.0`。
    * 站点描述：描述信息。
    * 回调地址：JumpServer 的回调地址，默认为：`http[s]://<address>[:<port>]/core/auth/cas/login/?next=%2Fui%2F`。
2. **JumpServer 配置**：登录到 JumpServer 并进入【认证设置】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/1ae2c1e7-d5b6-4f2d-8176-67051f9aad9c)<br><br>
   * CAS：选中，代表启用 CAS 认证。
   * 服务端地址：`<IDSphere 统一认证平台访问地址>`。
   * 回调地址：Jumpserver 登录地址。
   * 版本：固定值 `3`。
   * 创建用户（如果不存在）：选中，如果登录的用户在 Jumpserver 中不存在则创建。
   * 同步注销：取消选中，该功能不支持。
   * 映射属性：参考如下配置：
   ```json
   {
     "id": "uuid",
     "phone_number": "phone",
     "cas:user": "username",
     "cas:attributes[email]": "email",
     "cas:attributes[name]": "name"
   }
   ```
## Jira
单点登录协议：OAuth2。
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Jira 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/5a45d15b-f0f6-4f69-b5dd-dfa3b9475002)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Jira 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `OAuth2`。
   * 站点描述：描述信息。
   * 回调地址：Jira 的回调地址，默认为：`http[s]://<address>[:<port>]/plugins/servlet/oauth/callback`。
2. **应用安装**：登录到 Jira 并点击右上角齿轮进入【管理应用】，在应用商店搜索：OIDC SSO，找到如下图所示的插件并安装。<br><br>
![image](https://github.com/user-attachments/assets/6ebd8001-916c-4767-8771-f48ff2e9b3b2)<br><br>
应用安装完成后根据提示申请1个30天免费适用的 License，并激活。Licence 过期后，无法使用单点登录，可以注册一个 Atlassian 账号，每月都可以申请一个30天的免费 License。
3. **应用配置**：登录到 Jira 并点击右上角齿轮进入【管理应用】，点击左侧的【miniOrange OAuth/OIDC SSO】进入 OIDC 配置，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/31579e52-5612-47a3-a84b-94820f170448)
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
   **注意**：在此页面显示了 Jira 正确的 `Callback URL`，可以将此地址复制到 IDSphere 统一认证平台的 Jira 站点配置中作为回调地址。
4. **用户配置**：点击左侧的【User Profile】，需要进行用户属性配置，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/b59d16c8-64a8-46bd-91ad-e77e50fa0f16)<br><br>
   * Username Attribute：`username`。
   * Email Attribute：`email`。
   * Full Name Attribute：`name`。<br><br>
   **注意**：建议将 `User Profile Mapping` 选项开启，以便自动更新用户信息到已存在的用户。
6. **高级设置**：接上步，点击左侧的【Advanced Settings】找到 `Send Parameters in Token Endpoint`，将值更改为 `Http Body`，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/6286bcae-177d-4e54-aa12-ed0f2e5045c9)
## Confluence
单点登录协议：OAuth2。<br><br>
Confluence 的配置文件与 Jira 一样，请参考 [Jira配置方法](#Jira) 即可。
## KubePi
单点登录协议：OIDC
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Kubepi 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/50bdc024-1c59-493e-b36f-dcd190bb354c)
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：Kubepi 控制台的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：Kubepi 的回调地址，默认为：`http[s]://<address>[:<port>]/kubepi/api/v1/sso/callback`。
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
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 Minio 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/2809de69-6f93-41f3-843d-0040e5fd9e56)
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：Minio 控制台的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：Minio 的回调地址，默认为：`http[s]://<address>[:<port>]/oauth_callback`。
2. **Minio OIDC配置**：登录进 Minio 控制台，点击左侧【Identity】-【OpenID】-【Create Configuration】创建一个 OIDC 的提供商，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/581224a7-527c-40db-be7e-3fa77ee3661b)<br><br>
    * Name：指定一个 OIDC 提供商的名称，建议是英文，经测试中文显示会有问题。
    * Config URL：指定 OIDC 提供商（ IDSphere 统一认证平台）的配置地址，默认为`<IDSphere 统一认证平台访问地址>/.well-known/openid-configuration`。
    * Client ID：在 IDSphere 统一认证平台 Minio 站点详情中获取。
    * Client Secret：在 IDSphere 统一认证平台 Minio 站点详情中获取。<br><br>
    填写完成后点击【Save】并重启 Minio 即可生效。<br><br>
   **注意**：默认使用 OIDC 单点登录到 Minio 的用户策略是 `readwrite`，另外还需要确保 IDSphere 统一认证平台的访问站点 URL 配置正确。
## Gitlab
单点登录协议：OIDC
1. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将 GitLab 站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/71678e86-d2f2-45bf-8a9d-7e0974b16a44)
    * 站点名称：指定一个名称，便于用户区分。
    * 登录地址：GitLab 的登录地址。
    * SSO 认证：启用。
    * 认证类型：选择 `OAuth2`。
    * 站点描述：描述信息。
    * 回调地址：GitLab 的回调地址，默认为：`http[s]://<address>[:<port>]/users/auth/openid_connect/callback`。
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
单点登录协议：SAML2
1. **创建身份提供商**：登录华为云，进入【统一身份认证】-【身份提供商】-【创建身份提供商】如下所示：<br><br>
![image](https://github.com/user-attachments/assets/f46e85e7-3025-43bc-a758-7a9ab701b50a)<br><br>
   * 名称：指定一个名称，便于区分。
   * 协议：选择 `SAML`。
   * 类型：建议使用 `IAM用户SSO`，需要创建一个 IAM 实体用户。
   * 状态：启用。
2. **身份提供商配置**：创建完身份提供商后点击【修改】进行配置，如下所示：<br><br>
![image](https://github.com/user-attachments/assets/a5e6e402-dcff-4fb2-af10-d7a121c44ff6)<br><br>
   IDP 的元数据文件可以访问 IDSphere 统一认证平台获取，地址为：
   ```shell
   <IDSphere 统一认证平台访问地址>/api/v1/sso/saml/metadata
   ```
   需要将IDP 的元数据文件保存至 `xml` 格式的文件中上传即可，另外还需要保存登录地址，后续在平台注册站点时使用。<br><br>
   **注意**：请确保 IDSphere 统一认证平台的访问站点 URL 配置正确。
3. **创建IAM用户**：进入【统一身份认证】-【用户】-【创建用户】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/dee1fcde-81bb-431b-b248-11d13107107b)
   * 用户名：登录用户名，与平台中用户的名保持一至。
   * 外部身份 ID：与用户名保持一致。  

   **注意**：由于身份提供商的类型是 IAM 用户 SSO，所以需要创建一个 IAM 实体用户，否则无法登录。

4. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将华为云站点信息注册到平台，配置如下所示：
![image](https://github.com/user-attachments/assets/753ac9b6-0479-401a-9fb4-c991d8fdb77e)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：华为云的登录地址，与华为云身份提供商配置界面保持一致。
   * SSO 认证：启用。
   * 认证类型：选择 `SAML2`。
   * 站点描述：描述信息。
   * SP Metadata URL：填写 [华为云元数据访问地址](https://auth.huaweicloud.com/authui/saml/metadata.xml "华为云元数据访问地址") 相关信息，点击【获取】按钮自动从华为云元数据中加载 `SP EntityID` 和 `SP 证书` 相关信息。
5. **站点修改**：登录到 IDSphere 统一认证平台数据库，在 `site` 表中找到刚注册的华为云站点信息，需要修改 `domain_id`、`redirect_url` 和 `idp_name` 这三个字段。
   * domain_id：与华为云身份提供商配置界面的登录连接中的 `domain_id` 保持一致。
   * redirect_url：用户登录成功后的跳转地址，如：`https://console.huaweicloud.com/console/?region=cn-east-3` 。
   * idp_name：与华为云创建的身份提供商名称保持一致。
## 阿里云
单点登录协议：SAML2
1. **获取阿里云元数据**：登录阿里云，进入【RAM访问控制】台，进入【用户SSO】管理。<br><br>
![image](https://github.com/user-attachments/assets/0fba1f6f-1192-48ee-9ca4-22e4a3656191)<br><br>
保存 SAML 服务提供商元数据 URL 地址，后续在 IDSphere 统一认证平台注册站点时需要使用。
2. **创建身份提供商**：点击SSO登录设置右边的【编辑】按钮，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/901924d4-fb0e-42fe-a09b-7203a491c4c0)<br><br>
   * SSO 功能状态：开启。
   * 元数据文档：这里需要上传 IDP 元数据文件，可访问`<IDSphere 统一认证平台访问地址>/api/v1/sso/saml/metadata`获取，将网页中的内容以 `xml` 格式保存到本地并上传即可。
   * 辅助域名：建议关闭。
3. **获取登录地址**：点击【概览】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/060f6495-0ed1-42ad-85ce-932af43612eb)<br><br>
请保存登录地址，后续在 IDSphere 统一认证平台注册站点时需要使用。
4. **获取账号域名**：点击【设置】-【账号域名】获取，如下所示：<br><br>
![image](https://github.com/user-attachments/assets/ca93d18b-8f91-41bd-93a7-59284cda72bd)<br><br>
请保存域名，后续在 IDSphere 统一认证平台注册站点时需要使用。
5. **站点注册**：登录到 IDSphere 统一认证平台，点击【资产管理】-【站点管理】-【新增】将阿里云站点信息注册到 IDSphere 统一认证平台，如下所示：
![image](https://github.com/user-attachments/assets/b7bf0603-6a7b-486c-b6b6-6e40a86442fb)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：填写从`第3步`中获取的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `SAML2`。
   * 站点描述：描述信息。
   * SP Metadata URL：填写从`第1步`中获取的地址，点击【获取】可以自动从阿里云元数据中加载 `SP EntityID` 和 `SP 证书` 相关信息。
6. **创建RAM用户**：需要确保阿里云 RAM 用户名部分和 IDSphere 统一认证平台中用户的 `username` 保持一致，所有 IDSphere 统一认证平台中需要登录到阿里云的账号都需要创建一个与之对应的阿里云 RAM 实体用户。
7. **站点修改**：登录到 IDSphere 统一认证平台的 `MySQL` 数据库中，在 `site` 表中找到刚注册的站点信息，将字段 `domain_id` 的值修改为从`第4步`中获取的域名。
8. **登录测试**：在浏览器打开从`第3步`中获取的登录地址，然后点击【使用企业账号登录】即可，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/1f20b913-e40d-405e-9695-81206be299ba)
## 腾讯云
单点登录协议：SAML2
1. **创建身份提供商**：登录腾讯云，进入【访问管理】-【身份提供商】-【用户SSO】，SSO 登录默认是未开启，点击右边的【编辑】开启 SSO，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/de8a830e-ef5d-42ee-9c0d-9e703df3fb59)<br><br>
   * 用户 SSO：启用。
   * SSO 协议：`SAML`。
   * SAML 服务提供商元数据 URL：将此 URL 复制并保存，在 IDSphere 统一认证平台注册站点时需要使用。
   * 身份提供商元数据文档：IDP 的元数据文件可以访问 IDSphere 统一认证平台 `<IDSphere 统一认证平台访问地址>/api/v1/sso/saml/metadata` 获取，将网页中的内容以 `xml` 格式保存到本地并上传即可。
2. **创建 CAM子用户**：接上步，进入【用户列表】-【新建用户】，确保用户名与平台中用户的 `username` 保持一至。当启用 SSO 后，所有子用户都无法通过账号密码方式登录腾讯云控制台，都将统一跳转至 IDP 认证。
3. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将腾讯云站点信息注册到 IDSphere 统一认证平台，配置如下所示：
![image](https://github.com/user-attachments/assets/d8666a59-2cde-40d1-8a08-c196bff13385)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：腾讯的登录地址，默认为：`https://cloud.tencent.com/login/subAccount/<您的账号ID>?type=subAccount`。
   * SSO 认证：启用。
   * 认证类型：选择 `SAML2`。
   * 站点描述：描述信息。
   * SP Metadata URL：填写`第1步`中 SAML 服务提供商元数据 URL，点击【获取】可以自动从腾讯云元数据中加载 `SP EntityID` 和 `SP 证书` 相关信息。
## 天翼云
单点登录协议：SAML2
1. **创建身份提供商**：登录天翼云，进入【统一身份认证】-【身份提供商管理】-【创建身份提供商】如下所示：<br><br>
![image](https://github.com/user-attachments/assets/e9f69e7b-46ef-40b9-a69a-8a49494d4fde)<br><br>
   * 协议：选择`SAML`。
   * 类型：建议使用 `IAM用户SSO`，需要创建 IAM 实体用户。
   * 名称：指定一个名称，便于用户区分。
   * 描述：描述信息。
   * 元数据文档：IDP 的元数据文件可以访问 IDSphere 统一认证平台获取，地址为：`<IDSphere 统一认证平台访问地址>/api/v1/sso/saml/metadata`，将网页中的内容以 `xml` 格式保存到本地并上传即可。
2. **获取身份提供商 ID**：创建完身份提供商后点击【查看】，如下所示：<br><br>
![image](https://github.com/user-attachments/assets/24c3a1da-5fe5-487b-9b39-7da30212b957)<br><br>
   上图中的 `ID` 就是身份提供商 ID，需要将该 ID 和登录链接保存下来，后续在注册站点时需要使用。
3. **获取账号 ID**：点击【概览】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/4caf8198-2ae6-4e01-9183-234a67816539)<br><br>
   箭头所指的 ID 就是账号 ID，需要将该 ID 保存下来，后续在注册站点时需要使用。
4. **创建 IAM 账号**：点击【用户】-【创建用户】，如下所示：<br><br>
![image](https://github.com/user-attachments/assets/1e2d410f-c0d7-462f-9c9a-07d2d27a12ea)<br><br>
   按要求填写用户信息，完成创建即可，需要注意的是用户名称和 IDSphere 统一认证平台中的用户姓名需要对应。
5. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将天翼云站点信息注册到平台，配置如下所示：
![image](https://github.com/user-attachments/assets/912c1e11-dedf-42e3-b346-27d68b8dc3b3)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：天翼云的登录地址，该地址从`第2步`获取。
   * SSO 认证：启用。
   * 认证类型：选择 `SAML2`。
   * 站点描述：描述信息。
   * SP Metadata URL：填写 [天翼云元数据访问地址](https://iam.ctyun.cn/files/ctyun-federation-sp-%E7%94%9F%E4%BA%A7%E7%8E%AF%E5%A2%83.xml "天翼云元数据访问地址")相关信息，由于无法自动从天翼云元数据中加载`SP EntityID`和`SP 证书`相关信息，所以需要手动填写。
6. **站点修改**：登录到 IDSphere 统一认证平台数据库，在 `site` 表中找到刚注册的站点信息，需要修改 `domain_id` 和 `idp_name` 这两个字段。
   * domain_id：对应`第3步`获取的账号 ID。
   * idp_name：对应`第2步`获取的身份提供商 ID。<br><br>
7. **用户绑定**：在 IDSphere 统一认证平台中找到对应的用户信息，点击【编辑】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/365bbf5e-1ca3-4e18-bce5-1baaa3116b33)
   需要将天翼云对应 IAM 账号 ID和 IDSphere 统一认证平台的账号进行一个绑定，使用的就是`第4步`创建的 IAM 账号 ID，该 ID 在创建完用户后可以在账号列表中获取。
## Harbor
单点登录协议：OIDC
1. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将 Harbor 站点信息注册到平台，配置如下所示：
![image](https://github.com/user-attachments/assets/a5d99a5b-32fc-4994-b139-758612ae2ae7)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Harbor 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `OAuth2`。
   * 回调地址：默认为：`http[s]://<address>[:<port>]/c/oidc/callback`。
   * 站点描述：描述信息。
2. **Harbor 配置**：登录到 Harbor 进入【系统管理】-【配置管理】-【认证模式】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/986d806a-b27f-4703-9db2-a95978432496)
   * 认证模式：选择 `OIDC`。
   * OIDC 供应商：输入自定义名称，在 Harbor 登录页会显示该名称。
   * OIDC Endpoint：IDSphere 统一认证平台访问地址，Harbor 会在地址后面自动添加 `/.well-known/openid-configuration` 路径。
   * OIDC 客户端标识：客户端的 ID，在 IDSphere 统一认证平台 Harbor 站点详情中获取。
   * OIDC 客户端密码：客户端的密钥，在 IDSphere 统一认证平台 Harbor 站点详情中获取。
   * OIDC Scope：固定值，为：`openid`。
   * 验证证书：取消选择。
   * 用户名声明：指定为 `username`。<br><br>
## Rancher
单点登录协议：OIDC
1. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将 Rancher 站点信息注册到平台，配置如下所示：
![1743486101033](https://github.com/user-attachments/assets/616a42a2-7286-4327-a317-c35cff95cd3c)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：Rancher 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `OAuth2`。
   * 回调地址：默认为：`http[s]://<address>[:<port>]/verify-auth`。
   * 站点描述：描述信息。<br><br>
2. **Rancher 配置**：登录到 Rancher,点击左侧【Users & Authentication】-【Auth Provider】-【Generic OIDC】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/77d62142-b570-4d52-a938-8b44c6cffa04)
   * Client ID：客户端的 ID，在 IDSphere 统一认证平台 Harbor 站点详情中获取。
   * Client Secret：客户端的密钥，在 IDSphere 统一认证平台 Harbor 站点详情中获取。
   * Scopes ：`openid`。
   * Endpoints：`Specify`。
   * Rancher URL：保持默认，默认为：`http[s]://<address>[:<port>]/verify-auth`。
   * Issuer：为 IDSphere 统一认证平台访问地址，格式为：`http[s]://<address>[:<port>]`。
   * Auth Endpoint：为 IDSphere 统一认证平台访问地址，后面再加上 `/login`。<br><br>
    完成后点击下方的【Enable】保存即可。
## 禅道
单点登录协议：OIDC
1. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将禅道站点信息注册到平台，配置如下所示：
![1746596125208](https://github.com/user-attachments/assets/e09b2dde-6a88-466a-ad3d-337f1a4b1fc8)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：禅道的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `OAuth2`。
   * 回调地址：默认为：`http[s]://<address>[:<port>]/oidc-login.html`。
   * 站点描述：描述信息。<br><br>
2. **禅道插件安装**：登录到禅道进入【后台】-【插件管理】，点击【本地安装】将 OIDC 认证插件安装到禅道，插件下载地址如下：
   ```
   https://github.com/xinnj/zentao-oidc/releases
   ```
3. **禅道插件配置**：编辑 `extension/pkg/oidc/config/ext/oidc.php` 文件，修改以下配置：
   ```php
   $config->oidc->provider_url = "https://sso.idsphere.cn";
   $config->oidc->clientId = "FxxxxxxxxxxU";
   $config->oidc->clientSecret = "wxxxxxxxxxxxxxxxxI";
   ```
   * config->oidc->provider_url：IDSphere 统一认证平台访问地址。
   * config->oidc->clientId：客户端的 ID，在 IDSphere 统一认证平台禅道站点详情中获取。
   * config->oidc->clientSecret：客户端的密钥，在 IDSphere 统一认证平台禅道站点详情中获取。<br><br>
4. **禅道插件配置**：编辑 `config/my.php` 文件，修改以下配置：
   ```php
   $config->requestType     = 'PATH_INFO';
   ```
   * $config->requestType：需要修改为 `PATH_INFO`。<br><br>
5. 重启禅道服务，在登录页点击【单点登录】即可完成 SSO 认证接入。
## EMQX
单点登录协议：OIDC
1. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将 EMQX 站点信息注册到平台，配置如下所示：
![1746523213068](https://github.com/user-attachments/assets/dd13f268-626b-44f3-92c5-1f580d2d187e)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：EMQX 的登录地址。
   * SSO 认证：启用。
   * 认证类型：选择 `OAuth2`。
   * 回调地址：在 `步骤2` 中 OIDC 配置界面获取。
   * 站点描述：描述信息。
2. **EMQX 配置**：登录到 EMQX 进入【系统设置】-【单点登录】，如下图所示：<br><br>
![1746523385523](https://github.com/user-attachments/assets/e9614ac0-0448-4e7b-bc5e-dd0912c6dcfd)
   * 启用 OIDC SSO：开启。
   * 提供商：选择 `通用`。
   * 签发者 URL：IDSphere 统一认证平台访问地址。
   * Client ID：客户端的 ID，在 IDSphere 统一认证平台 Harbor 站点详情中获取。
   * Client Secret：客户端的密钥，在 IDSphere 统一认证平台 Harbor 站点详情中获取。
   * Dashboard 地址：EMQX Dashboard 的访问地址。
   * Scopes：`openid`。
   * 名称变量：`${username}`。
   * 首选认证方法：`client_secret_post`。
   * 备用方法：`RS256`。
   * JSON Web密钥：无。<br><br>
## AWS
单点登录协议：SAML2
1. **配置 IAM Identity Center**：进入 IAM Identity Center 控制台，点击【设置】-【操作】-【更改身份源】如下所示：<br><br>
   <img width="1853" height="884" alt="1752548968870" src="https://github.com/user-attachments/assets/959e784f-1a89-42c5-b5d5-6ef2a8862c84" />
2. **更改身份源**：选择身份源为外部身份提供商，然后点击【下一步】，下如图所示：<br><br>
   <img width="1868" height="616" alt="1752548968862" src="https://github.com/user-attachments/assets/3ae91cbc-9310-498b-94a6-593a9629f6da" />
3. **外部身份提供商配置**：如下图所示：<br><br>
   <img width="1862" height="920" alt="1752548968879" src="https://github.com/user-attachments/assets/63920a89-e54e-49bb-a9e2-9efe0278a446" />
   如图所示，请先保存**AWS access portal 登录 URL**和**AWS access portal 登录 URL**，另外还需要上传 idp SAML 元数据，IDP 的元数据文件可以访问 IDSphere 统一认证平台获取，地址为：`<IDSphere 统一认证平台访问地址>/api/v1/sso/saml/metadata`，将网页中的内容以 `xml` 格式保存到本地并上传，最后点击【下一步】。

4. **更改确认**：在
   <img width="1335" height="767" alt="1752549775953" src="https://github.com/user-attachments/assets/5e98e7d3-7d5f-4216-be9e-910ad97e8ea4" />
5. **站点注册**：登录到平台，点击【资产管理】-【站点管理】-【新增】将华为云站点信息注册到平台，配置如下所示：
![image](https://github.com/user-attachments/assets/753ac9b6-0479-401a-9fb4-c991d8fdb77e)
   * 站点名称：指定一个名称，便于用户区分。
   * 登录地址：华为云的登录地址，与华为云身份提供商配置界面保持一致。
   * SSO 认证：启用。
   * 认证类型：选择 `SAML2`。
   * 站点描述：描述信息。
   * SP Metadata URL：填写 [华为云元数据访问地址](https://auth.huaweicloud.com/authui/saml/metadata.xml "华为云元数据访问地址") 相关信息，点击【获取】按钮自动从华为云元数据中加载 `SP EntityID` 和 `SP 证书` 相关信息。

