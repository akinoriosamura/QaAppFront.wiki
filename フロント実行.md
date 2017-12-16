# インストール
Monaca CLI   
https://monaca.io/cli.html   
`npm install -g monaca`   

Onsen UI   
https://ja.onsen.io/v2/guide/installation.html   
`npm install onsenui --save-dev`   　
   
Vue(Onsen UI)   
https://ja.onsen.io/v2/guide/vue/   
`npm install vue-onsenui --save-dev`   
   
# プロジェクト作成と基本動作確認
https://monaca.io/cli.html   
`monaca create <プロジェクト名>`   
'Onsen UI and Vue.js'   
'Onsen UI V2 Vue Minimum'   
   
`monaca preview`   
ブラウザが起動して画面を確認できる   
src/App.jsx 内の 'Hello World!'を修正すると自動で画面も更新される   
   
Onsen UI ドキュメント   
https://ja.onsen.io/v2/api/vue/   
   
# 開発環境とデプロイ（対応中）   
AWS   
デプロイは以下を参考   
https://qiita.com/k_s/items/63a94bee694cb0aca2db   
   
ビルドは   
`monaca transpile`   
でwwwフォルダにビルドされる   
   
# 下部のメニューを作る   
src/App.vueを修正する   
https://ja.onsen.io/v2/api/vue/v-ons-tab.html   
   
参考にできるソース   
https://github.com/OnsenUI/vue-pwa-webpack/blob/master/template/src/App.vue
https://github.com/OnsenUI/OnsenUI/tree/master/bindings/vue/examples   
https://github.com/OnsenUI/vue-onsenui-kitchensink/tree/master/src   
   
使えるアイコンは   
https://ja.onsen.io/v2/api/react/Icon.html   
プロトタイプでは   
http://zavoloklom.github.io/material-design-iconic-font/icons.html   
を使う。頭に 'md-'を付ければ良い   
   
ホームの上部メニューも同様に作れる   
   
# 質問一覧を作る   
Lazy Repeatを使う   
https://ja.onsen.io/v2/api/vue/v-ons-lazy-repeat.html   
   
# APIコール   
https://github.com/superpikar/onsenui-vue-router-pwa.git   
`sudo npm install axios --save`   
package.jsonに追加される   
   
   
   
cd www   
git init   
git remote add heroku https://git.heroku.com/fierce-meadow-76658.git   
git push heroku master   
heroku git:remote --app qaprotoui   
   
https://github.com/nulltask/heroku-static-provider   
npm install express --save はherokuがやってくれる？   
server.jsとpackage.jsonがあれば良い？   
   
https://medium.com/netscape/deploying-a-vue-js-2-x-app-to-heroku-in-5-steps-tutorial-a69845ace489   
   
