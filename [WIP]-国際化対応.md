# メッセージ
## メッセージファイル
　１ファイル内に各レイヤ層のモジュールで使用するメッセージを定義してしまうとモジュールを分割した意味が無くなります。  
　各レイヤ層を Maven Module として分割するため、プロパティもモジュールを超えてないようにメッセージファイルを各モジュールごとに分割します。  
　本プロジェクトではレイヤをモジュールに分割しているため、メッセージファイルもモジュールごとに用意します。 

### メッセージファイルの配置
　Spring Boot はデフォルトで src/main/resources ディレクトリにあるメッセージファイルを検索します。  
　デフォルトロケールのメッセージファイル名は messages.properties になり、各ロケールのメッセージファイル名は messages_XX.properties になります。  
　XX はロケールコード(日本語なら ja)です。  
　今回はメッセージファイルをモジュールごとに用意するため、デフォルトではなく各モジュールの src/main/resources/i18n ディレクトリに配置します。  
　また、メッセージファイル名も各モジュールごとに変更します。

```
volvox/
    app/
        application/
            src/main/
                java/
                    com/github/aetherwisp/volvox/application/
                        VolvoxApplicationConfiguration.java
                resources/
                    i18n/
                        volvox-application-messages.properties          ... アプリケーション層サブモジュールのプロファイル共通のプロパティファイル
                        volvox-application-messages_ja.properties       ... アプリケーション層サブモジュールの dev プロファイルのプロパティファイル
                        volvox-presentation-messages.properties         ... プレゼンテーション層サブモジュールの stg プロファイルのプロパティファイル
                        volvox-presentation-messages_ja.properties      ... プレゼンテーション層サブモジュールの stg プロファイルのプロパティファイル
        domain/
            src/main/
                java/
                resources/
                    i18n/
                        volvox-domain-messages.properties               ... ドメイン層サブモジュールのプロファイル共通のプロパティファイル
                        volvox-domain-messages_ja.properties            ... ドメイン層サブモジュールのプロファイル共通のプロパティファイル
        infrastructure/
            src/main/
                java/
                resources/
                    i18n/
                        volvox-infrastructure-messages.properties       ... インフラ層サブモジュールのプロファイル共通のプロパティファイル
                        volvox-infrastructure-messages_ja.properties    ... インフラ層サブモジュールのプロファイル共通のプロパティファイル
```


### モジュール固有のプロパティファイルの読み込み
　Spring Boot ではデフォルトの application.yml 以外のファイルを読み込ませるための方法がいくつかあります。  
　本プロジェクトでは @Configuration で装飾されたクラス内の @PropertySource アノテーションでモジュール固有のファイルを読み込みます。  
　但し、@PropertySource アノテーションでは YAML 形式のファイルには対応していないため、factory 属性で YAML 形式ファイルから java.util.Properties に[変換するクラス](https://github.com/aetherwisp/volvox/blob/master/app/domain/src/main/java/com/github/aetherwisp/volvox/domain/context/YamlPropertySourceFactory.java)を指定します。

#### アプリケーション層
　アプリケーション層のファイルはデフォルトの application.yml を使用するため、クラスでのファイル読み込みは不要です。

#### ドメイン層
```java
@Configuration
public class VolvoxDomainConfiguration {
    @Configuration
    @PropertySource(factory = YamlPropertySourceFactory.class,
            value = {"classpath:config/domain.yml",
                    "classpath:config/domain-dev.yml"},
            ignoreResourceNotFound = true)
    @Profile("dev")
    static class DevelopConfiguration {
        // do nothing.
    }

    @Configuration
    @PropertySource(factory = YamlPropertySourceFactory.class,
            value = {"classpath:config/domain.yml",
                    "classpath:config/domain-stg.yml"},
            ignoreResourceNotFound = true)
    @Profile("stg")
    static class StagingConfiguration {
        // do nothing.
    }

    @Configuration
    @PropertySource(factory = YamlPropertySourceFactory.class,
            value = {"classpath:config/domain.yml",
                    "classpath:config/domain-prd.yml"},
            ignoreResourceNotFound = true)
    @Profile("prd")
    static class ProductConfiguration {
        // do nothing.
    }
}
```

#### インフラ層
```java
@Configuration
public class VolvoxInfrastructureConfiguration {
    @Configuration
    @PropertySource(factory = YamlPropertySourceFactory.class,
            value = {"classpath:config/infrastructure.yml",
                    "classpath:config/infrastructure-dev.yml"},
            ignoreResourceNotFound = true)
    @Profile("dev")
    static class DevelopConfiguration {
        // do nothing.
    }

    @Configuration
    @PropertySource(factory = YamlPropertySourceFactory.class,
            value = {"classpath:config/infrastructure.yml",
                    "classpath:config/infrastructure-stg.yml"},
            ignoreResourceNotFound = true)
    @Profile("stg")
    static class StagingConfiguration {
        // do nothing.
    }

    @Configuration
    @PropertySource(factory = YamlPropertySourceFactory.class,
            value = {"classpath:config/infrastructure.yml",
                    "classpath:config/infrastructure-prd.yml"},
            ignoreResourceNotFound = true)
    @Profile("prd")
    static class ProductConfiguration {
        // do nothing.
    }
}
```