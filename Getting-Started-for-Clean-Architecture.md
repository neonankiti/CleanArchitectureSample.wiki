## Why Clean Architecture
Clean Architectureを学ぶ前に、Clean Architectureが解決したい課題に焦点を当てます。
大きく二つだと思っています。

* 大規模/人数のソフトウェア開発の効率性
* ビジネス要求変容から生じるシステム要件の変更

### 大規模/人数のソフトウェア開発の効率性

大規模/人数のスマホアプリ開発では、複数人でアプリケーションを開発することも多いです。
その場合、各人のスキルセットが異なるため、アーキテクチャ/フレームワーク/言語に対しての意見の食い違い、衝突が発生することがあります。
Clean Architectureは、この問題を解決するために利用します。
大規模人数でより効率的な開発を行うため、ある程度の自由を残しながら、ソフトウェアとして守るべきルールを遵守させます。

### ビジネス要求変容から生じるシステム要件の変更

スマホアプリ開発におけるフローは大雑把に以下です。(上から順番)

* ビジネス要求
* システム要件定義
* 設計/実装
* テスト
* リリース

下位プロセスは、上記プロセスへの依存性があります。
例えば、システム要件定義はビジネス要求の内容に依存しますし、設計/実装はシステム要求定義に依存します。

プロダクトのPoC中のソフトウェア開発においては、ビジネス要求の変更頻度も多くなりやすく、ビジネス要求に依存する全ての下位プロセスに影響を与えます。
その影響度は、ビジネス要求/システム要件定義が整理されていなければいないほど大きくなり、継続的かつ持続的なソフトウェア開発が困難になってきます。

Clean Architectureを利用するもう一つの理由は、設計/実装段階において、上位のプロセスからの影響を減らすことが可能になるからです。

### What is CleanArchitecture

Clean Architectureの最も重要なポイントは、 **依存性の方向性が外部から内部に限定されている** ことである。

<img src="https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg" />

結果として、ソフトウェアとしての低い結合度と高い凝集度を実現できる状態を実現します。

## How to Step in for Android/iOS

### 前提知識の理解

今回、Clean Architectureによる分割方法はレイヤー(ui/domain/dataなどのレイヤー)に適用します。
一般的なClean Architectureの適用はレイヤードアーキテクチャに限定しませんが、よりモバイルで多く利用されている&汎用性が高いためレイヤーに適用します。

まず、Clean Architectureの実装に入る前にSOLID原則のおさらいをしましょう。
kgmyshinさんの[solid+cqs+dry](https://speakerdeck.com/kgmyshin/solid-plus-cqs-plus-dry)が参考になります。
特にDIP原則(依存関係逆転の原則)に関しては、Clean Architectureで間違えやすい部分です。レイヤーで分割する場合、domainとdataの依存性部分で利用されます。

上記の理解がなんとなく出来たら次のドキュメントを読みましょう。
[The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
なんとなくわかりましたか？

レイヤードアーキテクチャにおいて特に意識して欲しいのは、レイヤーごとの依存関係とレイヤーに属するクラスです。




実際に実装していくことで、より理解を深めましょう。

### Android(iOS)におけるClean Architectureの適用

まずは、Androidの[Sampleコード](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt)を見ましょう。
Clean Architectureでは、外部から内部への依存性に限定しているため、内部のモデリングから始める方が後戻りが少ないです。
DDDと合わせて使うことが多いのですが、今回はAndroid(iOS)におけるClean Architectureに絞って話をします。
また、サンプルでは、MVVMとClean Architectureを併用していますが、ViewModel以外の部分はほぼ変わりません。

実際の手順とは少し違いますが、初心者でも始めやすいと感じるおすすめの手順は以下です。
用語に関しては、独自解釈でつけている部分がありますが、各ステップで説明します。

1. Domain Objectの作成
2. Repositoryの作成
3. DTOの作成
4. DataStore/RepositoryImplの作成
5. UseCaseの作成
6. ViewModelの作成

1. Domain Object

[Sample該当箇所](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt#L146-L152)

```User.kt
data class User(
    val id: String,
    val firstName: String,
    val lastName: String
) {
    fun getAccoutName() = "$firstName $lastName"
}
```
まず、Domain Objectの説明です。
アプリケーション内の特定のドメイン領域におけるモデリングされたオブジェクトの事を指します。
ここで大事なことは、特定のドメイン内でのみ有効なモデルのため、異なるドメイン内で利用するべきではないということです。
SOLIDのSRP原則が近いと思います。
例えば、アプリケーション内において認証済みの自分自身を表すオブジェクトは、チャット機能(同じアプリケーション内に存在すると仮定)における自分を表すオブジェクトを振る舞いが違うはずです。

上記のサンプルのUserオブジェクトは、ドメイン層


// User is a domain object, which is not same as UserDTO.
// Suppose domain doesn't have to have id, first name, last name because ui layer just wants to know
// account name, which is combination of first name and last name.
// Thanks to this, you can make the domain clear and testable.


### 実際のサービスに適用(TBD)


## Reference
* [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
* [solid+cqs+dry](https://speakerdeck.com/kgmyshin/solid-plus-cqs-plus-dry)
