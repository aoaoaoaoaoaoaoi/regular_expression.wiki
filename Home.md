## 環境
Vue + ts + parcelで作成

## GitHubPagesでの公開がまとまるまでのメモ
1. mainブランチの「/dist」以下を指定できないため、mainブランチの「/root」を指定したところtsファイルを認識してエラーになる
2. mainブランチに「/docs」フォルダを作成して、「/dist」以下をコピーする
3. 「parcel index.html」に「-d」で出力フォルダを指定できたので「/docs」にする
4. GitHubPagesではindex.html内の js,css へのパス指定を同階層のファイル(./)として指定しなければいけない一方、ローカルではルート以下(/)として指定しないとうまく動かない
5. プッシュ時にdocsフォルダ内をdist内のものでパスを書き換えて上書きすることにする
6. ググるとすでにプッシュ時にビルドして別のブランチにデプロイしてくれるymlがある
7. gh-pagesという専用のブランチを使用することが分かったので、書き換えなしでビルド→デプロイに変更

## jsとcssが404になっていたので解決メモ
1. コンソールを見たところ、取得先URLが以下のようになっていた
` https://aoaoaoaoaoaoaoi.github.io/○○.css`
2. リンク先にアクセスしたところ、404
3. リンク先にプロジェクト名を挟むと取得できた
` https://aoaoaoaoaoaoaoi.github.io/regular_expression/○○.css`
4. index.htmlに記載のパスに「/regular_expression/」をつけたい
5. Actionのymlファイルを以下にしてみたが、変わらない
`npm run build --if-present -- --public-url '/regular_expression/'`
6. index.htmlを変更した時には「gh-pages」のindex.htmlに変更がかからず、ローカルでビルドしたdist以下のファイルをコミットすると「gh-pages」のファイルも変更されることからビルドできていないのではということになる
7. Actionのログを見て、実行ブランチもプロジェクト内の構造も想定通りであることを確認する
8. `npm start` のコマンドと連動するコマンドをpackage.jsonに書いたことを思いつく
9. `npm build` 時に走らせたいparcelのビルドコマンドをpackage.jsonに記載する
10. 動いた

## 参考
[Vue 2.5 + TypeScript 3.0 を Parcel でビルドする](https://qiita.com/bananataro/items/5f27014e06117ec9e91e)<br>
[Github Actions で gh-pagesにビルド/デプロイする](https://bit.ly/3q85edv)<br>
[Parcel でビルドした Web サイトが GitHub Pages で動作しないとき](https://maku.blog/p/m7jw8ju/)

## TypeScript + Vue.jsでEnumするメモ
### 位置について
```methods```の中ではなく、vue.jsの外に書く<br>
今回であれば```export default{}```の外、```<script lang="ts"></script>```の中<br>

### 書き方
#### 定義
```
  enum ConversionType {
      DELETE = '指定した文字列を含まない行を削除',
      SPACETOTAB = '半角スペースをタブ空白に変換',
      INSERTCOMMA = '指定回数カンマが出てきた後、さらに次のカンマの手前に指定の文字列を挿入する、次のカンマがない場合は行の最後に文字列を挿入する',
  }
```
#### 使うとき
```
ConversionType.DELETE
```
### 参考
[How to use enums (or const) in VueJS?](https://stackoverflow.com/questions/57538539/how-to-use-enums-or-const-in-vuejs)<br>
[TypeScript enums: How do they work? What can they be used for?](https://2ality.com/2020/01/typescript-enums.html)<br>