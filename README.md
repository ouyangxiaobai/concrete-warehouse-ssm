# 混凝土公司仓库管理系统

[99源码网 · 项目介绍与原系统资料](https://ym.maptoface.com/archives/55976)

仓库人员可维护货品、供应商与客户信息，通过入库、出库和库存记录核对货物流转。系统还记录用户操作和仓管员分配。

## 原系统运行截图

图片来自原项目的运行记录。公开仓库只提供空表结构，初始化后不会自动出现图中的业务数据。

**图 1　仓库系统登录**

![仓库系统登录](docs/1.jpg)

**图 2　业务单据录入**

![业务单据录入](docs/2.jpg)

**图 3　库存列表与操作**

![库存列表与操作](docs/3.jpg)

**图 4　仓库记录查询**

![仓库记录查询](docs/4.jpg)

## 架构与源码导航

| 阅读入口 | 关注点 |
| --- | --- |
| [PageForwardHandler](src/main/java/com/ken/wms/security/controller/PageForwardHandler.java) | 页面跳转规则 |
| [GoodsManageHandler](src/main/java/com/ken/wms/common/controller/GoodsManageHandler.java) | 请求路径、查询参数和服务调用 |
| [页面模板](src/main/webapp/WEB-INF/jsp/login.jsp) | 页面结构与接口调用 |
| [数据库配置](src/main/resources/config/DBConfig.properties) | 本地库名、端口与连接参数 |

### 关键数据关系

货品表为 `wms_goods`，仓库表按原工程拼写为 `wms_respository`。入库、出库和结存分别见 `wms_record_in`、`wms_record_out`、`wms_record_storage`。

## 在本地运行

建议使用 JDK 8、Maven 3 和 MySQL 5.7，在独立的本地测试环境运行。

### 1. 准备数据库

在 MySQL 客户端中使用独立的测试库，先将 SOURCE 后的路径替换为 [schema.sql](schema.sql) 的绝对路径。脚本共定义 15 张表。

~~~sql
CREATE DATABASE wms_hnt CHARACTER SET utf8mb4;
USE wms_hnt;
SOURCE D:/demo/concrete-warehouse-ssm/schema.sql;
SHOW TABLES;
~~~

### 2. 配置与启动

在 `src/main/resources/config/DBConfig.properties` 中填写本地 `jdbc.user` 和 `jdbc.password`，不要提交修改后的凭据。执行 `mvn clean package -DskipTests`，将 target 目录生成的 WAR 以 `wms.war` 为名部署到 Tomcat 9 的 webapps 目录，启动 Tomcat。

### 3. 验证入口与排错

打开 `http://localhost:8080/wms/login`。PageForwardHandler 将 /login 映射到 JSP 视图。若 WAR 名称变化，请同步修改 URL 中的 wms。初始化 `wms_user` 时需同时核对 `wms_user_role` 与角色权限配置。

### 4. 业务验证建议

新建测试仓库和货品，先入库 10 件，再出库 3 件。核对两笔流水和仓库结存是否为 7 件。

## 适用范围

已核对源码入口、数据库表名和配图路径。以上为本地复现步骤，未完成整套系统的编译、数据库导入与联机测试。旧依赖及原有权限逻辑需要进一步审查，仅建议在隔离环境学习。请使用虚构数据，不要开放公网访问。

## 许可

自有代码使用 [MIT](LICENSE)。保留原作者注释，第三方库、界面组件与素材按各自许可使用。
