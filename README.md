# NamespaceImportReceipt | Python import の引継ぎ照合

[配布ZIPをダウンロード](./NamespaceImportReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**同じ import 名なのに違う配布元が読み込まれる、あるいは従来読めた子モジュールが消える。** Python の複数ルートを統合・並べ替え・更新する前に、明示した旧／新のファイル目録だけで、この差を追跡する無料オフライン CLI です。対象コードの import や実行は行いません。Python 3.10 以降の標準ライブラリのみ必要（3.12.16、3.13.5 で検証）。

PEP 420 の暗黙名前空間では、手前でディレクトリが見つかっても、後ろのルートに通常パッケージ・モジュールが見つかると手前の候補が捨てられます。通常パッケージになると、子の検索範囲も狭まります。拡張モジュール等を含まない限定モデルです。

## まず試す

ZIP 全体を展開し、ターミナルで NamespaceImportReceipt フォルダへ移動します。Windows で python が使えない場合は py -3、macOS/Linux では python3 に置き換えてください。

~~~sh
python namespace_import_receipt.py examples/namespace_eclipsed/contract.json
python namespace_import_receipt.py examples/minimum_reorder_tradeoff/contract.json > report.json
python namespace_import_receipt.py examples/incompatible_preservations/contract.json --fail-on-hold
~~~

出力先を指定しない場合は標準出力へ JSON を表示します。入力目録や検索パスを変更しません。正常な報告は終了コード 0、入力拒否は 2。--fail-on-hold を付けると、保留の報告を出した後に 3 を返します。

### 見本の結果

- namespace_eclipsed: alpha に demo_tool/a.py、beta に demo_tool/b.py。新 beta に __init__.py が加わると、alpha の名前空間部分が破棄され a が消失。alpha を先頭に置くだけでは直りません。
- minimum_reorder_tradeoff: 新 beta が demo_tool パッケージを追加、alpha と同じ SHA256 の a.py を持っています。demo_tool.a の供給元が変わったにもかかわらず内容ハッシュは同じ。選択した a の経路を戻すには alpha, beta の順へ隣接交換 1 回。ただし選択外の demo_aux の供給元が変わります。その副作用も表示します。
- incompatible_preservations: demo_x を alpha、demo_y を beta から維持したい。両ルートが両モジュールを供給する新構成では、それぞれ別に維持できても同時に保つ順序はありません。
- same_terminal_namespace_order: 子ファイルの供給元・ハッシュが同じでも祖先の名前空間部分の順序が変化する例。
- concrete_precedence: 同一ルートの通常パッケージと同名 .py、後方の通常モジュール、空ディレクトリの事例。
- digest_changed、baseline_missing、removed_origin、six_roots、comparison_only、module_over_namespace、no_roots も同梱。

各フォルダに合成 contract.json と実 CLI の report.json を収録。

## 目録の作り方

入力は UTF-8 JSON（BOM なし）。version は 1。before / after は検索順に並ぶルートの配列です。ルートの id は絶対パスでなく安定した作業識別子（旧新で同じ物理／論理供給元に同じ ID、異なる供給元に異なる ID）です。dirs は明示的に存在するディレクトリの相対名、files は .py の相対パスと内容 SHA256（小文字64桁）を記録。親ディレクトリはファイル／ディレクトリから自動推論するため省略できます。空ディレクトリは明示してください。既に取得した完全な目録を利用し、対象コードをこのツールに渡す必要はありません。SHA256 は目録作成側が同じ方式で算出した値である必要があります。本体は値の構文だけを検査し、実データ照合はしません。

~~~json
{
  "version": 1,
  "before": [{"id": "alpha", "dirs": ["demo_tool"], "files": []}],
  "after": [{"id": "alpha", "dirs": ["demo_tool"], "files": []}],
  "queries": [{"name": "demo_tool", "preserve": true}]
}
~~~

queries は絶対名の一覧。preserve=true は旧経路全体の維持条件、false は監査のみ。対象ルート、ディレクトリ、ファイルが全て存在する完全な想定環境を記載してください。古いものや不完全な目録での「ready」は実際の動作を保証しません。

## 報告の読み方

- rows の before/after の chain: 絶対名の各接頭辞ごとに package/module（root, path, sha256）、namespace（順序付き portions）、missing、blocked_by_module を返します。state は到達状況。
- before_evidence/after_evidence: 各段で検索可能だった全候補。通常パッケージと同名モジュールの存在、通常パッケージ／モジュールへの決定、名前空間候補の破棄、決定後の未探索位置を区別します。after_concrete_winner は実際に読み込んだという意味ではありません。
- changes: route_changed は全 chain の差。terminal_changed は最後に解決された実体のみの差（双方未解決なら false）。same_terminal_different_route、different_supplier_same_digest、lost、gained を別に示します。未解決位置が変わっても route_changed となります。
- plan: 各 preserve=true の旧連鎖を保つ **候補の新ルート順**。新ルートの全順列（最大6! = 720）を試し、現在の after 順序からの隣接交換回数が最小の案を選びます。同点はルート ID 列の辞書順で決め、同点総数も返します。旧ルートを復活させたり、ファイルの変更を提案したりしません。
- ready: 選択した全名の chain が一致する候補あり。proposed_queries は選択外を含む全照会の候補時経路と旧との差。候補は実環境の設定変更をしません。
- held_no_common_order: 同時保存の順序が存在しない。individual_feasible_orders の各件数が正でも、全条件の共通解はない場合があります。
- held_unresolved_baseline: 旧側が解決できていない選択名を含むため計画保留。
- not_requested: 選択名なし。比較のみ。

## 対象外・安全な運用

ファイルシステムが ASCII の大文字小文字を区別する、別個の通常ディレクトリ検索ルートを最大6個ずつ、通常のソース .py / 暗黙名前空間、絶対名最大8段、各ルートの親推論込み最大2,500エントリ、最大100照会、入力2 MB。重複 JSON キー・不正パス・未知項目・上限超過を拒否します。ASCII 識別子形のみ。相対 import や from import の属性解決を扱いません。

組み込み／凍結モジュール、拡張 .so/.pyd、.pyc、ZIP import、symlink／パス別名、非通常のファイルシステム、カスタム finder/loader、.pth、editable install のフック、既にキャッシュされた sys.modules、動的な sys.path や __path__、pkgutil/setuptools 旧式名前空間、実行中のファイル変更、パッケージ初期化コードによる副作用・例外、実際の import 成否はモデル外です。ルート ID が別名の同一ディレクトリであったり、ハッシュが不正確な場合も保証外です。これらを含む構成を部分目録に落として「安全」と判断しないでください。最終的には隔離された信頼できる実環境で実利用検証してください。対象コードや秘密情報の送信、実ルート変更、ネットワーク通信は本体では行いません。

English（配布ZIP内: `README.en.md`） | 検証・既存との差（配布ZIP内: `VERIFICATION.md`） | [MIT](LICENSE)
