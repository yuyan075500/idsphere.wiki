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
| Jenkins    | CAS3.0   | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/jenkins.md "参考文档")      |
| Zabbix     | SAML2    | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/zabbix.md "参考文档")       |
| 华为云        | SAML2    | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/huawei_cloud.md "参考文档") |
| JumpServer | OAuth2.0 | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/jumpserver.md "参考文档")   |
| Jira       | OAuth2.0 | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/jira.md "参考文档")         |
| Confluence | OAuth2.0 | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/confluence.md "参考文档")   |
| KubePi     | OIDC     | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/kubepi.md "参考文档")       |
| 阿里云        | SAML2    | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/aliyun.md "参考文档")       |
| 腾讯云        | SAML2    | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/tencent.md "参考文档")      |
| Minio      | OIDC     | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/minio.md "参考文档")        |
| GitLab     | OIDC     | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/gitlab.md "参考文档")       |
| 天翼云        | SAML2    | [参考文档](https://github.com/yuyan075500/idsphere/blob/main/deploy/sso_example/ctyun.md "参考文档")        |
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
    # client_id，在 IDSphere 统一认证平台站点详情中获取
    client_id = tYOvydGyamAQUTcZ
    # client_secret，在 IDSphere 统一认证平台站点详情中获取
    client_secret = GXQzHtPSDAHIKRHuFHpSHarKQjDIIXmG
    # 固定值
    scopes = openid
    # OAuth2 认证地址
    auth_url = <IDSphere 统一认证平台地址>/login
    # OAuth2 获取 Token 接口
    token_url = <IDSphere 统一认证平台地址>/api/v1/sso/oauth/token
    # OAuth2 获取用户信息接口
    api_url = <IDSphere 统一认证平台地址>/api/v1/sso/oauth/userinfo
    ```
## Jenkins
# Jenkins 单点登录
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
![image](https://github.com/user-attachments/assets/9d1fb87b-145b-4521-accd-19012ac5923c)
选中箭头指示的 `CAS` 插件，点击右上角的【安装】，安装完成重启 Jenkins 即可。<br><br>
3. **插件配置**：登录到 Jenkins 并进入【系统管理】-【全局安全配置】，如下图所示：<br><br>
![image](https://github.com/user-attachments/assets/eafe4980-d740-4839-9a2f-e446079f20d9)
   * 安全域：选择 `CAS`。
   * CAS Server URL：CAS认证地址： `<IDSphere 统一认证平台地址>`。
   * CAS Protocol：选择 `CAS 3.0`。
   * Full Name Attribute：更改为 `name`。
   * Email Attribute：更改为 `email`。<br><br>

**注意**：
   * 请注意红色框中的配置项，确保配置正确。
   * 如果 IDSphere 统一认证平台的用户登录到 Jenkins 后，用户姓名显示为乱码，引起该问题有可能是 Jenkins 在启动时 `JAVA_OPTS` 要指定使用 `UTF-8` 编码。
## Zabbix
## Jumpserver
## Jira
## Confluence
## KubePi
## Minio
## Gitlab
## 华为云
## 阿里云
## 腾讯云
## 天翼云