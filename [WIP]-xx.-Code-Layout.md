# アプリケーション構成
## コードレイアウト
Spring Boot には特定のコードレイアウトはありませんが、いくつかの推奨事項があります。

### メインクラスの配置
メインクラスはアプリケーションのルートとなるパッケージに配置します。  
`@SpringBootAplication` アノテーションは通常メインクラスに設定され検索パッケージを暗黙的に定義します。  
Spring Boot はメインクラスのあるルートパッケージ以下のパッケージからコンポーネントを検索します。  
```
volvox
└─src
   └─main
      └─java
         └─com
             └─github
                 └─aetherwisp
                     └─volvox
                            Main.java
```

### メインクラス
`Application.java` は `@SpringBootApplication` アノテーションと共に `main` メソッドを宣言します。
```java
package com.github.aetherwisp.skeleton;

import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.builder.SpringApplicationBuilder;

@SpringBootApplication
public class Application {

    public static void main(String[] _args) {
        new SpringApplicationBuilder(Application.class)
                .build()
                .run(_args);
    }

}
```

### @SpringBootApplication
Spring Boot では Java ベースの構成を優先します。  
従来の XML による構成も可能ですが、通常は自動構成とコンポーネントスキャンを使用したアプリケーションが推奨されています。
`@SpringBootApplication` アノテーションを使用すると下記の３つのアノテーションが有効になります。

|アノテーション|説明|
|:--|:--|
|@EnableAutoConfiguration|Spring Boot の自動構成を有効にします|
|@ComponentScan|メインクラスが配置されたパッケージからのコンポーネントスキャンを有効にします|
|@Configuration|メインクラスで追加の Bean を登録したり、構成をインポートできるようになります|