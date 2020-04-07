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

### Android(iOS)におけるClean Architectureの適用


## Reference
* [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
* [solid+cqs+dry](https://speakerdeck.com/kgmyshin/solid-plus-cqs-plus-dry)
