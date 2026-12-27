# 环境记录（L01）

> 盘点日期：2026-12-27

## Java

- `JAVA_HOME`（用户级）：`C:\Users\yaohuweiwin\.jdks\jbr-17.0.12`（系统级未设置）
- 实际 JDK 版本：

```
> "%JAVA_HOME%\bin\java.exe" --version
openjdk 17.0.12 2024-07-16
OpenJDK Runtime Environment JBR-17.0.12+1-1207.37-nomod (build 17.0.12+1-1207.37)
OpenJDK 64-Bit Server VM JBR-17.0.12+1-1207.37-nomod (build 17.0.12+1-1207.37, mixed mode, sharing)
```

- ⚠️ 直接运行 `java -version` 目前命中的是 **JDK 8**（不是 17）：

```
> java -version
java version "1.8.0_301"
Java(TM) SE Runtime Environment (build 1.8.0_301-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.301-b09, mixed mode)

> where java
C:\Program Files (x86)\Common Files\Oracle\Java\javapath\java.exe   ← PATH 中排在前面
C:\Users\yaohuweiwin\.jdks\jbr-17.0.12\bin\java.exe
```

  原因：Oracle 的 `javapath` 在 PATH 中排在 `%JAVA_HOME%\bin` 之前。`mvnw`/`mvn` 走 `JAVA_HOME`，所以构建用的是 JDK 17，不受影响。
  待办：把 `%JAVA_HOME%\bin` 移到 PATH 中 `Oracle\Java\javapath` 之前（或删掉该条目），再复查 `java -version` 应输出 17.0.12。

## Maven

- 全局 Maven：3.6.3（`D:\Develop\apache-maven-3.6.3`）

```
> mvn -v
Apache Maven 3.6.3 (cecedd343002696d0abb50b32b541b8a6ba2883f)
Maven home: D:\Develop\apache-maven-3.6.3\bin\..
Java version: 17.0.12, vendor: JetBrains s.r.o., runtime: C:\Users\yaohuweiwin\.jdks\jbr-17.0.12
Default locale: zh_CN, platform encoding: GBK
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

- 项目内 Maven Wrapper：`backend/mvnw`，发行版 **Maven 3.10.2**

```
> ./mvnw -v
Apache Maven 3.10.2 (61b8bc355f4c4325463c22aa9afe4e7811a290f8)
Maven home: C:\Users\yaohuweiwin\.m2\wrapper\dists\apache-maven-3.10.2\56124771
Java version: 17.0.12, vendor: JetBrains s.r.o., runtime: C:\Users\yaohuweiwin\.jdks\jbr-17.0.12
```

## Git

```
> git --version
git version 2.33.1.windows.1
```

## IDEA

```
2026.3.2
```

## Docker

- 已安装 **Docker Desktop**，安装目录：`D:\DockerDesktop`（CLI 在 `D:\DockerDesktop\resources\bin`）。
- 已加入系统级 PATH（末尾 `D:\DockerDesktop\resources\bin`），但安装前已打开的终端不会自动生效，需新开终端 / 重启 IDEA 后 `docker` 命令才可直接使用。

```
> D:\DockerDesktop\resources\bin\docker.exe --version
Docker version 29.10.2, build 57d3ebd

> D:\DockerDesktop\resources\bin\docker.exe compose version
Docker Compose version v5.8.1

> docker info --format '{{.ServerVersion}}'
29.10.2   （说明 Docker Engine 正在运行）
```

- WSL 未安装 Linux 发行版（`wsl -l -v` 显示未安装任何发行版）；Docker Desktop 当前可正常运行，01-04 若 `docker compose up` 受限再检查后端类型即可。

## 注意事项（2026-12-27 并入主仓库时记录）

- `JAVA_HOME` 已指向 JDK 17（`...\.jdks\jbr-17.0.12`）；仅 PATH 中 `java` 仍先命中 Oracle JDK 8，见上文 Java 一节。若 `JAVA_HOME` 被指回 JDK 8，`mvn test` 会报 "类文件具有错误的版本 61.0, 应为 52.0"。
- 全局 Maven 为 3.6.3，项目内统一使用 Maven Wrapper：`backend/mvnw`（Maven 3.10.2）；`java-to-ai-daily-plan.md` / `README` 写的 Maven 3.9+ 与全局 3.6.3 不一致，以 wrapper 为准即可（或升级全局 Maven）。
- Windows 默认平台编码 GBK，pom 已由 Spring Boot parent 固定源码 UTF-8，命令行输出乱码不影响构建。
- Maven 仓库配置统一为：用户级 `C:\Users\yaohuweiwin\.m2\settings.xml`，本地仓库 `D:\Develop\maven-repository`（放 D 盘，不占 C 盘），镜像 `https://maven.aliyun.com/repository/public`（原全局 settings 里的 `http://maven.aliyun.com/nexus/...` 已废弃，且 Maven 3.8+ 默认拦截 HTTP 镜像，已改为 HTTPS）。
- 全局 `D:\Develop\apache-maven-3.6.3\conf\settings.xml`、用户级 `~/.m2/settings.xml`、IDEA 项目设置三处 localRepository 均已统一为 `D:\Develop\maven-repository`；C 盘旧的 `~/.m2/repository` 已删除（`~/.m2/wrapper` 是 Maven Wrapper 发行版，保留）。全局 conf 已备份为 `settings.xml.bak`。
