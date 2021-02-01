# Spring Boot
Springプロジェクトのレイヤーごとのパッケージは廃止されました。  
パッケージングについて話し、機能ごととレイヤーごとのパッケージの比較、マイクロサービスの台頭がそれにどのように影響したか、そして何を使用するかについて説明しましょう。

## タイプごとのパッケージ構成
　このプロジェクト構造は、ソースコードファイルをそれらが属するアーキテクチャとそのタイプに基づいてグループ化します。  
　以下はタイプごとのパッケージ構成の例です。
```
<RootPackage>/
    Application.java
    application/
        controller/
            UserController.java
    domain/
        model/
            User.java
        service/
            UserService.java
        repository/
            UserRepository.java
    infrastructure/
        repository/
            JdbcUserRepository.java
```

## 機能ごとのパッケージ構成
