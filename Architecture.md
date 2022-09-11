# アーキテクチャ

2022/09/11 現在、アプリのアーキテクチャは以下のような方針とする。可能な限り、以下の方針に従って実装を進める。

- UI 部分については宣言的UIと相性の良い(?)MVP（MVC）アーキテクチャに従い、Presenter から参照するビジネスロジックは必要に応じて Clean Architecture に従う
- M（Model）：表示したいドメインモデル。状態をもつ（`lib/model` や `lib/domain/**` に実装）
- V（View）：ユーザが閲覧する UI。Model の状態によって描画を変える。1対1 で Presenter に依存し、入力があったら Presenter に情報を伝達し、Presenter の変更を検知して描画を変える（`lib/ui` に実装）
- P（Presenter）：モデルの変更を View に反映する（`lib/ui` に実装）
- Presenter は以下の要素に依存する。
    - UseCase：Presenter に紐づく。ドメインロジックのユースケースの実装。ユースケースごとに実装することで、Fat Presenter を避ける
    - Repository：API、DB にアクセスし、モデルに情報を詰める、状態を変更する。UseCase を用意するまでもない箇所では直接 Repository を参照しても良い
- UI の State も含め、Presenter にもつ。
- 時間の都合上、厳密に従わなくてもいいが、一部の層が fat になることを避ける
- （s14t284 はネイティブアプリの開発に詳しくないので、開発しつつ必要に応じて改善していく）

## そのほかの要件

- Presenter には Riverpod の StateNotifier を利用する
- Riverpod によって DI(Dependency Injection) を実現し、DI によって依存性の逆転を実現する
  - ex.) repository はインフラに関する実装が入るが、UseCase はインフラ層より内部の実装を司るため、ドメイン層に repository の interface(abstract class) を用意し、インフラ層に interface の実装を書いて、DI でインフラ層を参照する