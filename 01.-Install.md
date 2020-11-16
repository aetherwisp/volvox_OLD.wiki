# インストール
Spring Boot の手動でのインストール手順です。  
このドキュメントでは [Spring Boot CLI](https://docs.spring.io/spring-boot/docs/current/reference/html/getting-started.html#getting-started-installing-the-cli) は使いません。使う場合は [Spring Boot CLI のリファレンス](https://docs.spring.io/spring-boot/docs/current/reference/html/getting-started.html#getting-started-installing-the-cli)を参照してください。

## Maven でのインストール
Maven でのインストールを行います。  
大抵の IDE なら Maven はサポートされているはずですが、無い場合は[こちら](https://maven.apache.org/)を参考にして開発環境に Maven をインストールしておきます。  

### 基本構成
このドキュメントでは以下の構成の pom.xml を準備します。
* Java 11
* Web アプリケーション
  * Executable / Deployable を Maven プロファイルで切り替え可能とする
* ロギングライブラリは Log4j2
* JUnit 5 に対応

### プロパティ要素
デフォルトでは Java 8 が指定されてしまうので、`properties` 要素に以下のプロパティを指定します。
```xml
<properties>
    <maven.compiler.source>11</maven.compiler.source>
    <maven.compiler.target>11</maven.compiler.target>
</properties>
```

### プロファイル要素
Spring Boot では `java -jar` コマンドで起動できる Executable JAR を作成することが多いと思いますが、既存の環境を利用するために通常の Web アプリケーションとして作成することも考慮して、プロファイルで切り替え可能にします。  

#### EXECUTABLE プロファイル
Executable JAR を作成するデフォルトのプロファイルです。
```xml
<profile>
    <id>EXECUTABLE</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
        <packaging.type>jar</packaging.type>
    </properties>
</profile>
```

#### DEPLOYABLE プロファイル
Deployable War を作成するプロファイルです。  
パッケージタイプを `war` に変更し、依存関係から `spring-boot-starter-tomcat` のスコープを `provided` に変更します。
```xml
<profile>
    <id>DEPLOYABLE</id>
    <activation>
        <activeByDefault>false</activeByDefault>
    </activation>
    <properties>
        <packaging.type>war</packaging.type>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</profile>
```

### ロギングライブラリ変更
Spring Boot のロギングライブラリはデフォルトで Logback になっていますが、ここでは Log4j2 に変更します。  
依存関係に下記のように Log4j2 を追加します。
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
```

### JUnit 4 対応
Spring Boot 2.4.0 から JUnit 4 に対応しなくなりました。  
JUnit 4 を使用する場合は以下の依存関係を追加します。
```xml
<dependency>
    <groupId>org.junit.vintage</groupId>
    <artifactId>junit-vintage-engine</artifactId>
    <scope>test</scope>
    <exclusions>
        <exclusion>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### pom.xml 全体
Spring Boot アプリケーションでは spring-boot-starter-parent プロジェクトを継承し、必要な「starter」への依存関係を追加して pom.xml を作成していきます。  
単純な Web アプリケーションの場合、特にアーキタイプを指定する必要はありません。  
Web アプリケーションとして構成するためには `spring-boot-starter-web` を依存関係に追加します。

```pom.xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <packaging>${packaging.type}</packaging>

    <!-- ========================= -->
    <!-- BASIC PROJECT INFORMATION -->
    <!-- ========================= -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.4.0</version>
    </parent>
    <groupId>com.github.aetherwisp</groupId>
    <artifactId>spring-boot-skeleton</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <!-- ================== -->
    <!-- PROPERTIES SECTION -->
    <!-- ================== -->
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>

    <!-- ================ -->
    <!-- PROFILES SECTION -->
    <!-- ================ -->
    <profiles>
        <!-- ============== -->
        <!-- Executable Jar -->
        <!-- ============== -->
        <profile>
            <id>EXECUTABLE</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <packaging.type>jar</packaging.type>
            </properties>
        </profile>

        <!-- ============== -->
        <!-- Deployable War -->
        <!-- ============== -->
        <profile>
            <id>DEPLOYABLE</id>
            <activation>
                <activeByDefault>false</activeByDefault>
            </activation>
            <properties>
                <packaging.type>war</packaging.type>
            </properties>
            <dependencies>
                <dependency>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-tomcat</artifactId>
                    <scope>provided</scope>
                </dependency>
            </dependencies>
        </profile>
    </profiles>

    <!-- ==================== -->
    <!-- DEPENDENCIES SECTION -->
    <!-- ==================== -->
    <dependencies>
        <!-- =========== -->
        <!-- Spring Boot -->
        <!-- =========== -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-log4j2</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```
