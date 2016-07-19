当初、Jestでテストを試みたが、今回はWebBrowserの機能であるCanvasやImageを利用するため、Jestでは不便が多い。Jestもjsdomを持っているので、canvasパッケージをインストールすればcanvasのテストは可能だが、Imageが正常に読み込めないなど、動作に不安がある。

そこで、今回は実際のブラウザー上でテストを駆動するKarmaに、テストはJasmineを組み合わせることにする。

- 以下を参考に環境を設定する。
  - https://tech.recruit-mp.co.jp/front-end/post-5299/
- ES6を使いたいので、以下を参考にkarmaの設定をする
  - http://qiita.com/tyfkda/items/b37defa6ba8aa1739241
  - http://busypeoples.github.io/post/testing-workflow-with-es6/
  - karma-browserify のインストールが必要
- 動作した。エラーが出たのは設定ファイルの綴り間違い
- jasmineでの非同期テストについて
  - http://jasmine.github.io/2.0/introduction.html
  - http://qiita.com/sassy_watson/items/7b3cab6062186d088cdd
