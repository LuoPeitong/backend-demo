# 后端配置

后端使用 Spring Boot 配置叠加机制，顺序为：

1. `src/main/resources/application.yml`：所有环境共用的配置，提交 Git。
2. `config/application-{local,test,prod}.yml`：当前环境的配置，覆盖通用配置，不提交 Git。

本地默认激活 `local`，也可以通过 `SPRING_PROFILES_ACTIVE` 切换：

| 环境 | Profile | 实际配置文件 |
| --- | --- | --- |
| 本地 | `local` | `config/application-local.yml` |
| 测试 | `test` | `config/application-test.yml` |
| 生产 | `prod` | `config/application-prod.yml` |

## 首次运行

环境文件模板已经提交。新克隆仓库后，在 `back end` 目录执行：

```powershell
Copy-Item config/application-env.example.yml config/application-local.yml
.\mvnw.cmd spring-boot:run
```

选择其他环境：

```powershell
$env:SPRING_PROFILES_ACTIVE = 'test'
.\mvnw.cmd spring-boot:run
```

Spring Boot 会自动读取当前工作目录下 `config` 中的 Profile 配置，因此生产环境可以将 `application-prod.yml` 放在 Jar 同级的工作目录中，不需要把它打进 Jar。

三个实际环境文件已加入 `.gitignore`；模板 `config/application-env.example.yml` 应当提交。生产密码等秘密不得写入模板或通用配置，应由部署平台的环境变量或外部秘密管理服务注入。

运行测试：

```powershell
.\mvnw.cmd test
```

测试固定使用 `test` Profile。
