Vue + ts + parcelで作成

GitHubPagesでの公開がまとまるまでのメモ
1. mainブランチの「/dist」以下を指定できないため、mainブランチの「/root」を指定したところtsファイルを認識してエラーになる
2. mainブランチに「/docs」フォルダを作成して、「/dist」以下をコピーする
3. 「parcel index.html」に「-d」で出力フォルダを指定できたので「/docs」にする
4. GitHubPagesではindex.html内の js,css へのパス指定を同階層のファイル(./)として指定しなければいけない一方、ローカルではルート以下(/)として指定しないとうまく動かない
5. プッシュ時にdocsフォルダ内をdist内のものでパスを書き換えて上書きすることにする
6. ググるとすでにプッシュ時にビルドして別のブランチにデプロイしてくれるymlがある
7. gh-pagesという専用のブランチを使用することが分かったので、書き換えなしでビルド→デプロイに変更

・参考<br>
[Vue 2.5 + TypeScript 3.0 を Parcel でビルドする](https://qiita.com/bananataro/items/5f27014e06117ec9e91e)<br>
[Github Actions で gh-pagesにビルド/デプロイする](https://bit.ly/3q85edv)
