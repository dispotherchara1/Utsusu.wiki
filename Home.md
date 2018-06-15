<h1>Source treeは開いたらとりあえずフェッチ！<br />
プルとかする前にとりあえずフェッチ！<br />
あとコミットするときはちゃんとエラーを消して(コメントアウトでもいいよ)ください。
</h1>
Welcome to the Utsusu wiki!<br />
<a href="http://ja.uncyclopedia.info/wiki/%E8%B2%B4%E9%87%8D%E3%81%AA%E3%81%94%E6%84%8F%E8%A6%8B%E3%81%82%E3%82%8A%E3%81%8C%E3%81%A8%E3%81%86%E3%81%94%E3%81%96%E3%81%84%E3%81%BE%E3%81%99">貴重なご意見ありがとうございます。</a><br>
<!-- <a href="https://twitter.com/TarrCake/status/993997590466248704">こんな考えがあったのか</a><br />
<a href="https://unityroom.com/games/kagejittaika">ここで体験できる</a><br /> -->

<h2> 概要 </h2>
<!-- ■■■■■ゲームの幹となる部分がここに書かれています。迷ったらまずここを見て、相談はそれから！■■■■■ -->
30秒以内にゴールへたどり着く、といっただけのシンプルなゲームです。<br />
プレイヤーは直接は動けず、短距離、中距離、長距離にテレポートして移動します。<br />
プレイヤーがテレポートしたとき、物体が移動した場所にあった場合死亡。<br /><br /><br />

<h2>主なストーリーの話</h2>
あるとき、スライムはご飯を求め城をさまよっているとバジリスクの巣に迷い込んだ。<br />
バジリスクに勝てる力は到底ない。が、逃げるために特別に空間把握能力を持っている！<br />
生き延びろ！スライム！<br />


<h1>仕様ここら辺は仕様の話</h1><ol>

<li><h2>操作</h2></li>
テレポートのみ可能。<br />
マウスを押し続けるとゲージが動くので、それに合わせて飛ぶ。<br />
ゲージが止まった場所に移動。<be />

<li><h2>カメラワークについて</h2></li>
主人公をわざわざ追いかけると次の瞬間移動までに遅れるかもしれないが、<br />
もしかすると瞬間移動自体に気づいてもらえないかもしれない。<br />
できれば距離によって早く近づいてくるように動かしたいかも<br />

<li><h2>罠ブロックについて</h2></li>
Playerタグと罠ブロックに登録したタグがコライダーで接触した瞬間発動でお願いします。<br />
これが発動するとPlayerに向かって設定した物体が近づいてきて<br />
Playerを殺しに来ます<br />

<li><h2>地面の画像がタイルにできない件。</h2></li>
Unity5.6ではSpriteで画像をタイルすることができるようになります<br/>
<h3>が、</h3>アップデートしないでください。<br />
データが破損するかもしれません。しょうがないのでこのままめんどくさい方で続けます。<br/>

<li><h2>チュートリアルステージの作り方</li></h2>
ただただ一直線のコース。<img src="https://tky-chat-work-appdata.s3-ap-northeast-1.amazonaws.com/uploadfile/70083/70083694/c9c62deecefd7cb9ee1964524f6e7a8d.dat?response-content-disposition=inline&response-content-type=image%2Fpng&x-amz-security-token=FQoDYXdzEIT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaDH7NjXLDGg0OEGEjSiLBAxwokRPmnRYyIS1rTtFS42RKNi%2BtGDxOEcETyNaLVOLIssFKFoJw3967lhZ7zlFq%2BT7JCyt0RYdseLrT6f3r8oRKcM0AxbVxqdLkWevvHiZNBPAykHquh7Cm7I3s4gNwzn12qB7eXO0fcPz6MJkNaq7RFntMKmGUUOfNi0Uz3LRbEBza7WR0X2ycVjtI1hctGUIW1zKUaaSGBiiEd%2BdhtNpcS%2BDk1sDq%2BAYiJUQ1jlVcTzrgFNi9lZEeiOtFtCu8DUIxVhEnK43oUF%2BvuZeIrACM3dVrn%2FZ3kk8QYo%2F5Cy%2FVibpZW7G%2FyqWaUQAWm%2BSJeMBzjNZOFs2B4JVf3lqJGI2NtGThdB%2BZQV0c3sROfq7oTnpa97gbN3IaN8PgV%2BnYSJYjJZ3C%2B5NIN8tMeR61AUd6dNBoAiD8wuWPeaO2kwr9AUxey5Rb0yakDk1D%2FW63RR3CiOicPC6qUl%2FFvwg6ml7y1YbNsiOfyW1%2FpnMBSmTz%2FlFsrVXprbyPJ76H%2BLlg0PBBc%2BYZsgFrVrUhUrmab1E7p1a%2BdLTu2O0irQ8wMTUOpuLbzqBadJR6noPvasYAaojwdxEgUyljAGao0s4Pwte7KMCv7tcF&AWSAccessKeyId=ASIAIGN5RKIZ4VY6LL3Q&Expires=1526446246&Signature=%2BYro%2BOD5wlVZ%2BRZJNKmHexoejQg%3D" alt="チュートリアルステージ"><br />
ゴールに到着で終了(ゴールはplayertagに触れたら発動)<br />

<li><h2>チュートリアルScriptについて</h2></li>
ステージ自体にちょいとした工夫を加える感じで。<br />
このような単純なゲームでチュートリアルだけに一つのscriptを作るというのはどうかと思うので<br />
場合によってはチュートリアルscriptは消えるかも。<br /><br /><br /><p></p>

<h3>～こんなのできないよ！と思ったら～</h3>
正直、個人個人の能力を把握していません。<br />
できないと思う理由を話して下しあ。<br />
理由が正当であれば、仕様もそれに合わせて直します。</ol>
<!-- 大体は調べれば出てくるので直しませんが -->

<h1>～Wiki籠りの君へ～</h1><br />
ここにはまだ書かれていないことが沢山あります！書き足していきましょう！
<!-- honjo 777eita1116 taniguchi tanikouhei -->
<br /><br /><br />



<div class="green">
<a href="#top">トップに戻る</a>
</div>
「ストーリーがない」と怒られるといやなのでとりあえず考えときます。<br/>
新人主人公のスライム(ｻｻｸｯﾃﾛ)は魔王に給料をもらいに行こうとするも、バジリスクの巣に迷い込む<br/>
ｵﾏｲﾀﾞﾚ?といった感じにバジリスクから怪しいものと判断されてしまったｻｻｸｯﾃﾛは魔王の城の中でバジリスクと追いかけっこ！<br/>
ｱｳｱｳｱｰ^q^