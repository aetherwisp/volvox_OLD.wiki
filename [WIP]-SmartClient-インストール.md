# [axios](https://github.com/axios/axios)
　Promise ベースの HTTP クライアント。  
　ajax 通信のために利用する。

# SmartClient
## バージョン
LGPL 版を使用

## 入手
[SmartClient 公式サイト](https://www.smartclient.com/)で `PRODUCTS > DOWNLOADS > Download SmartClient LGPL Edition` の順に辿る。

## WebJars 化
　ファイル数が多いため `src/main/resources` 下に配置するとビルド時のコピーに時間がかかる。  
　バージョンの管理も必要になってくるため `smartclient` は WebJars として運用することにした。

### WebJars ビルド用サブモジュール
　WebJars を構築するため `volvox-webjars-smartclient` Maven サブモジュールを作成し、`src/main/resources` 下に WebJars の規則に従ってディレクトリを構成する。  
　WebJars ではコンテンツへのパスは `META-INF/resources/webjars/${name}/${version}` の形式にする。  
　`${name}` には製品名、`${version}` には製品のバージョンを指定する。

```
volvox-webjars-smartclient
│  pom.xml
│
└─src
   └─main
      └─resources
          └─META-INF
              └─resources
                  └─webjars
                      └─smartclient
                          └─(SmartClient のバージョン番号のディレクトリ)
                              ├─locales
                              ├─skins
                              └─system
                                  └─modules
```

### pom.xml
　このプロジェクトでしか使用せず WebJars をリリースすることはないため、ビルドのための pom.xml は下記のようにシンプルになる。

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>com.github.aetherwisp</groupId>
		<artifactId>volvox</artifactId>
		<version>(親プロジェクトのバージョン)</version>
		<relativePath>../../../pom.xml</relativePath>
	</parent>
	<artifactId>volvox-webjars-smartclient</artifactId>
	<version>(SmartClient のバージョン)</version>
	<packaging>jar</packaging>

</project>
```

### 利用方法
　参照する側のプロジェクトの `pom.xml` に依存関係を記述する。

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    ・・・

    <dependencies>

        ・・・

        <dependency>
            <groupId>com.github.aetherwisp</groupId>
            <artifactId>volvox-webjars-smartclient</artifactId>
            <version>(SmartClient WebJars のバージョン)</version>
        </dependency>

        ・・・

    </dependencies>

    ・・・

</project>
```
