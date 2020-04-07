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

モジュールをapp(ui)、domain、dataに分割します。
domainが一番内側に存在するため、依存関係は、以下です。

app→domain
data→domain

また、各モジュールに属するクラスは以下のようになります。(まずは、ざっくり通してもらうだけでOK)

<img src="https://i.gyazo.com/d536562ab3a20164045c0cde86322b9e.png" />

実際に実装していくことで、より理解を深めましょう。

### Android(iOS)におけるClean Architectureの適用

まずは、Androidの[Sampleコード](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt)を見ましょう。
Clean Architectureでは、外部から内部への依存性に限定しているため、内部のモデリングから始める方が後戻りが少ないです。
DDDと合わせて使うことが多いのですが、今回はAndroid(iOS)におけるClean Architectureに絞って話をします。
また、サンプルでは、MVVMとClean Architectureを併用していますが、ViewModel以外の部分はほぼ変わりません。

実際の手順とは少し違いますが、初心者でも始めやすいと感じるおすすめの手順は以下です。
用語に関しては、独自解釈でつけている部分がありますが、各ステップで説明します。
[お前らがModelと呼ぶアレをなんと呼ぶべきか。近辺の用語(EntityとかVOとかDTOとか)について整理しつつ考える
](https://qiita.com/takasek/items/70ab5a61756ee620aee6)が参考になります

1. DTOの作成
2. Domain Objectの作成
3. Repositoryの作成
4. DataStore/RepositoryImplの作成
5. UseCaseの作成
6. ViewModelの作成

#### 1. DTOの作成
[Sample該当箇所](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt#L88)

存在するべきmodule: dataモジュール

```UserDTO.kt
data class UserDTO(val id: String, val firstName: String, val lastName: String)
```

DTOについて説明します。DTOとはData Transfer Objectの意味です。
端的にいうと、外部サービスから取得したデータをそのまま各プラットフォーム言語(AndroidならKotlin,Java, iOSならSwift,Objective-C)のオブジェクトに変換したクラスです。
モバイルでは、Httpレスポンスのデータに対してよく利用されます。具体的には、jsonなどのデータフォーマットをアプリ言語で利用できるクラスに変換している状態です。

大体のClean Architectureのサンプル実装では、DTOとDomain Objectの区別があまり説明されておらず実装するタイミングで迷うため明確に名前をつけています。


#### 2. Domain Objectの作成

[Sample該当箇所](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt#L146-L152)

存在するべきmodule: domainモジュール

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

上記のサンプルのUserオブジェクトは、domainモジュール内に存在します。
特に難しい部分はないと思いますが、ここで注意するべきは、先ほどのDTOとは明確に区別するべきということです。
(DDDでいう腐敗防止層の考え方を取り入れています。腐敗防止層の必要/不要論に対する議論があれば別途したいですが、私は経験上、大体のチームには必要という結論に至っています。)

#### 3. Repositoryの作成
[Sample該当箇所](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt#L156-L159)

存在するべきmodule: domainモジュール

```UserRepository.kt
interface UserRepository {
    fun getUser(id: String): Single<User>
    fun saveUser(user: User): Completable
}
```

Repositoryはインターフェースです。
Repositoryの責務は、特定のDomain Objectに対するCRUD操作です。(今回はUserのDomain Object)

ここで注意するべきは、Repositoryが扱っていいオブジェクトは2に記載した`Domain Object`のみです。
domainモジュールという一番内側のレベルに存在するため、他のオブジェクトは意識出来ません。

DTOとDomain Objectを明確に分離した理由はここにあります。
特に初学者向けには分離しておかないと、混乱したり、依存性を間違えてしまう可能性が高いです。

#### 4. DataStore/RepositoryImplの作成
[Sample該当箇所](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt#L90-L136)

存在するべきmodule: **dataモジュール**

```datastore&repositoryimpl.kt
class UserLocalDataStore(val localDataStoredSystem: Any) {

    fun fetchUser(id: String): Single<UserDTO> {
        TODO("room should be any local data stored system in Android. Room is recommended for RDBS.")
    }

    fun saveUser(user: UserDTO): Completable {
        TODO("you need to write the impl for saving user data in local data stored system.")
    }
}

class UserRemoteDataStore(val httpClient: Any) {

    fun fetchUser(id: String): Single<UserDTO> {
        TODO("you need to write api call here with http client")
    }

    fun postUser(user: UserDTO): Completable {
        TODO("you need to write api call here with http client")
    }
}

class UserRepositoryImpl(
    private val localDataStore: UserLocalDataStore,
    private val remoteDataStore: UserRemoteDataStore
) : UserRepository {

    override fun getUser(id: String): Single<User> {
        return localDataStore.fetchUser(id)
            .concatWith { remoteDataStore.fetchUser(id) }
            .map { User(it.id, it.firstName, it.lastName) }
            .singleOrError()
    }

    override fun saveUser(user: User): Completable {
        val userDTO: UserDTO = UserDTO(user.id, user.firstName, user.lastName)
        return remoteDataStore.postUser(userDTO)
            .andThen(localDataStore.saveUser(userDTO))
    }
}
```

DataStoreは具体的なデータ取得先の実装を指します。
端末内のDBにもなり得ますし、Httpクライアントを介したネットワークデータにもなり得ます。
特定のデータスキーマに依存するデータ取得を実装可能なクラスです。

このサンプルでは、UserLocalDataStoreとUserRemoteDataStoreの二つを作成しています。

※一般的なClean Architectureサンプルでは、UserDataStoreというインターフェースを作成し、UserLocalDataStoreとUserRemoteDataStoreの二つに実装することが多いですが、個人的な経験では、ここは抽象化しようがしまいがそこまで影響が大きくないので、今回のサンプルではインターフェースを作っていません

この実装はなんのためのものかイメージつきにくいので具体例を元に説明してみます。

例えば、メディア機能を実装しているアプリケーションがあるとします。
アプリを起動するとメディアの一覧画面が表示され、スクロールが可能です。(某FacebookみたいなUIを想像してください)
メディアコンテンツのデータ取得にはAPIを利用しています。
しかし、APIのレイテンシーが大きく、一覧データの取得に3秒の時間がかかるため、ユーザー体験は最悪です。
APIを改善するのはもちろんのこと、メディアコンテンツを端末内にキャッシュしておけば、3秒まではそのコンテンツを出しておけばユーザーを待たせることはありません。
このような実装は、DataStoreを複数実装すると簡単に向き先を入れ替えられます。
また、appモジュール(ui層)ではRepositoryを参照して呼び出すため、RepositoryImpl内でどのような実装が行われていようが、関心の対象ではないため、変更に強いです。

#### 5. UseCaseの作成
[Sample該当箇所](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt#L163-L190)

存在するべきmodule: domainモジュール

```UserUseCase.kt
class UserUseCase(private val userRepository: UserRepository) {

    private val compositeDisposable = CompositeDisposable()
    private val userSavedProcessor: BehaviorProcessor<Boolean> = BehaviorProcessor.create()
    val userSaved: Flowable<Boolean> = userSavedProcessor

    fun likeUser(user: User) {
        compositeDisposable.add(
            userRepository.saveUser(user)
                .subscribeOn(Schedulers.io())
                .subscribe({
                    userSavedProcessor.onNext(true)
                }, {
                    userSavedProcessor.onNext(false)
                    print(it)
                })
        )
    }

    fun dislikeUser() {
        TODO("same as likeUser()")
    }

    fun dispose() {
        compositeDisposable.dispose()
    }
}
```

UseCaseは、特定のドメイン領域における操作を表現します。
UseCaseにおいて重要なことは、UseCaseのメソッドは返り値を返さない操作を実行しているということです。
UseCaseはドメイン操作により、ステートを変更するが、ステートの変更の監視はViewModelに任せます。


#### 6. ViewModelの作成
[Sample該当箇所](https://github.com/neonankiti/CleanArchitectureSample/blob/master/app/src/main/java/com/finc/cleanarchitecturesample/MainActivity.kt#L66-L80)

存在するべきmodule: appモジュール

```UserViewModel.kt
class UserViewModel(private val userUseCase: UserUseCase) : ViewModel() {

    val userSaved: LiveData<Boolean> =
        LiveDataReactiveStreams.fromPublisher(userUseCase.userSaved)

    fun click(user: User) {
        userUseCase.likeUser(user)
    }

    override fun onCleared() {
        userUseCase.dispose()
        super.onCleared()
    }
}
```

ViewModelは、ドメイン操作によるステートの変更を監視し、変更があればUIに伝えます。
ドメイン操作とドメイン操作によるステートの監視を分離することが重要です。

### 実際のサービスに適用(TBD)

TBD


## Reference
* [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
* [solid+cqs+dry](https://speakerdeck.com/kgmyshin/solid-plus-cqs-plus-dry)
* [お前らがModelと呼ぶアレをなんと呼ぶべきか。近辺の用語(EntityとかVOとかDTOとか)について整理しつつ考える
](https://qiita.com/takasek/items/70ab5a61756ee620aee6)
