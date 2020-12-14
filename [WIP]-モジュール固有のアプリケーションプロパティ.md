# モジュール固有のアプリケーションプロパティ
　Spring Boot では application.properties または application.yml ファイルを用意することでアプリケーションプロパティをファイルで定義できますが、１ファイル内に各レイヤ層のモジュールで使用するプロパティを定義してしまうとモジュールを分割した意味が無くなります。  
　各レイヤ層を Maven Module として分割するため、プロパティもモジュールを超えてはなりません。  
　そのために application.yml を各モジュールごとに分割します。

## ファイル形式
　Spring Boot ではアプリケーションプロパティファイルは properties と yaml の両方の形式に対応していますが、可能な限り yaml を使用します。  
　プロパティファイルで日本語を使用する場合、は native2ascii を使用するか IDE の機能が必要となりますが、YAML 形式であればこのようなことはありません。  

### モジュール固有のプロパティファイルの配置
```
volvox/
    app/
        application/
            src/main/resources/config/
                application.yml          ... アプリケーション層サブモジュールのプロファイル共通のプロパティファイル
                application-dev.yml      ... アプリケーション層サブモジュールの dev プロファイルのプロパティファイル
                application-stg.yml      ... アプリケーション層サブモジュールの stg プロファイルのプロパティファイル
                application-prd.yml      ... アプリケーション層サブモジュールの prd プロファイルのプロパティファイル
        domain/
            src/main/resources/config/
                domain.yml               ... ドメイン層サブモジュールのプロファイル共通のプロパティファイル
                domain-dev.yml           ... ドメイン層サブモジュールの dev プロファイルのプロパティファイル
                domain-stg.yml           ... ドメイン層サブモジュールの stg プロファイルのプロパティファイル
                domain-prd.yml           ... ドメイン層サブモジュールの prd プロファイルのプロパティファイル
        infrastructure/
            src/main/resources/config/
                infrastructure.yml       ... インフラ層サブモジュールのプロファイル共通のプロパティファイル
                infrastructure-dev.yml   ... インフラ層サブモジュールの dev プロファイルのプロパティファイル
                infrastructure-stg.yml   ... インフラ層サブモジュールの stg プロファイルのプロパティファイル
                infrastructure-prd.yml   ... インフラ層サブモジュールの prd プロファイルのプロパティファイル
```


### モジュール固有のプロパティファイルの読み込み
　Spring Boot ではデフォルトの application.yml 以外のファイルを読み込ませるための方法があります。  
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