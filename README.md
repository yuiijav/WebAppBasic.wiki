# Webアプリケーションの基礎知識
## URLとは
**Uniform Resource Locator**の略で、インターネット上の情報資源の場所とその属性を指定する記述方式。簡単にいうと、**インターネット上の住所**だと考えるとわかりやすい。URLは大きく3つから構成され、通信をする際のルール(**プロトコル**)を示す部分、情報を提供するウェブ**サーバー**の識別名、**リソース**(データやファイル)の所在を指定するパス名などで構成される。  
![image](https://github.com/yuiijav/WebAppBasic/assets/157468063/08767c21-0ccb-4a1a-a557-d5c59f7d93eb)  
[Reference1](https://www.weblio.jp/content/Uniform+Resource+Locator)  
[Reference2](https://ds-b.jp/media/what-is-url/)  
[Reference3](https://diveintocode.jp/blogs/Technology/depUrlHttpMethod#:~:text=HTTP%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AF%E3%80%81%E5%AF%BE%E8%B1%A1%E3%81%A8,%E3%81%AE2%E7%A8%AE%E9%A1%9E%E3%81%A7%E3%81%82%E3%82%8B%E3%80%82)

## クエリ文字列とは
クエリ文字列とは、サーバへ送りたいデータを指定するために**URLの最後に追加する文字列**。URLの末尾に「?」を付け、続けて「名前＝値」の形式で内容を記述する。値が複数あるときは「&(アンパサンド)」で区切り、「?名前1＝値1&名前2＝値2&名前3＝値3」のように続ける。また、「?」を使用するのは文字列の頭部分で1度だけであり、2つ以上入れると、URLがうまく機能しなくなる。そもそも、「クエリ」とは検索条件、といった意味をもつ。  
[Reference4](https://be-marke.jp/articles/knowhow-queryparameter)  
[Reference5](https://e-words.jp/w/%E3%82%AF%E3%82%A8%E3%83%AA%E6%96%87%E5%AD%97%E5%88%97.html)  

## パス変数(パスパラメータ)とは
URLのパスの一部に埋め込まれる変数のような値のこと。また、「パス」とは使用するファイルなどがある**場所を示す文字列**である。  
[Reference6](https://apidog.com/jp/blog/how-to-use-path-parameters/)  
[Reference7](http://lab.agr.hokudai.ac.jp/useful/utile/Path_URL.htm)  

## クエリ文字列とパス変数の違いとは
**パス変数**は特定の画面などを表示したいときに必要になるものであり、**特定のものを判別する際に必要な変数**のことである。それに対し、**クエリ文字列**(変数)は特定の画面表示などに**さらに条件を追加する場合に必要となる変数**で、省略可能なものであるため、クエリ文字列部分を省略したURLでの正常にアクセスすることができる。  
[Reference8](https://zenn.dev/eri_agri/articles/859a3362db8386)  
[Reference9](https://qiita.com/Marusoccer/items/7ccc7c959ccb5efc080f)

## HTTPメソッドとは
Webでは、クライアントコンピュータのブラウザから送信されるHTTPリクエストに従ってサーバの処理が行われるが、その**リクエストのために使われるもの**が**HTTPメソッド**と呼ばれるもので、HTTPリクエストを受け取ったサーバはHTTPメソッドが指示されることで、クライアントから何を求められているかがわかるようになっている。HTTPメソッドには以下のようなメソッドが用意されており、各意味について記述する。  
- GET : リソース情報を取得する
- POST : 新しいリソース情報を送り込む
- PUT : リソース情報を新しい情報で置き換える
- PATCH : リソース情報の一部を新しい情報で置き換える
- DELETE : リソース情報を削除する  

[Reference10](https://diveintocode.jp/blogs/Technology/depUrlHttpMethod#:~:text=HTTP%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AF%E3%80%81%E5%AF%BE%E8%B1%A1%E3%81%A8,%E3%81%AE2%E7%A8%AE%E9%A1%9E%E3%81%A7%E3%81%82%E3%82%8B%E3%80%82)

## リクエストヘッダとは
Webコンテンツの伝送に用いられるHTTPで、クライアントからサーバへの要求である**HTTPリクエストの前半にある制御情報**(ブラウザからサーバに伝えたい情報のこと)**を記した領域**のこと。リクエストヘッダ内は「フィールド名：値」という簡潔な書式になっており、主なフィールドとしては、「Host」(送信先のドメイン名とポート番号)、「Referer」(参照元ページのURL)、「User-Agent」(クライアントソフトの識別名)、「Cookie」(ブラウザ側に保存されたサイトデータ)、「Authorization」(認証データ)、「Accept」(受信可能なデータのMIMEタイプ)、「If-Modified-Since」(指定した日付以降に更新されていたらデータの送信を要求)などがある。  
[Reference11](https://e-words.jp/w/HTTP%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%83%98%E3%83%83%E3%83%80.html#:~:text=HTTP%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%83%98%E3%83%83%E3%83%80%EF%BC%88HTTP%20request,%E3%81%AE%E8%A9%B3%E7%B4%B0%E3%82%92%E8%A8%98%E8%BF%B0%E3%81%99%E3%82%8B%E3%80%82)  
[Reference12](https://wa3.i-3-i.info/word1844.html)

## HTTPステータスコードとは
ブラウザから送られるリクエストに対し、サーバから返信される**レスポンス内容を表す3ケタの数字**のこと。例えば、下記のようなものがある。  
- 200 : Created、リクエストが成功してリソースの作成が完了
- 201 : Created、リクエストが成功してリソースの作成が完了
- 400 : Bad Request、一般的なクライアントエラー(定義していないメソッドを使用され、リクエストが理解できず、不正扱いとなる)
- 404 : Not Found、Webページが見つからない
- 500 : Internal Server Error、何らかのサーバ内で起きたエラー  

[Reference13](https://digital-marketing.jp/seo/http-status-code/#HTTP)  
[Reference14](https://www.itmanage.co.jp/column/http-www-request-response-statuscode/)

## レスポンスヘッダとは
サーバからクライアントへの応答である**HTTPレスポンスの前半にある制御情報を記した領域**のこと。レスポンスは1行目がスタートライン、続く前半部分が制御情報を記した**ヘッダ部**、後半部分が伝送する**データ本体**である**ボディ部**となっている。レスポンスヘッダ部はリクエストヘッダ部と同様に「フィールド名：値」という簡潔な書式になっており、レスポンスのみで用いるフィールドの他に、リクエストと共通の一般ヘッダやエンティティヘッダ(ボディ部のコンテンツについての情報)もある。HTMLファイルなどクライアントへ送信するファイルの本体などはボディ部に搭載される。  
[Reference15](https://e-words.jp/w/HTTP%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%83%98%E3%83%83%E3%83%80.html)

## レスポンスボディとは
リクエストに対する**サーバ応答内容の本文**であり、リクエストされたURLに対する**HTMLや画像などのデータ**が記載される。  
[Reference16](https://wa3.i-3-i.info/word1848.html)  
[Reference17](https://qiita.com/gunso/items/94c1ce1e53c282bc8d2f)  
[Reference18](https://zenn.dev/oreo2990/articles/145437fa43a001)

## JSONとは
JSONとは**JavaScript Object Notation**の略でJavaScriptというプログラミング言語におけるオブジェクトの書き方を参考に作られた**データフォーマット**(データの記述形式)のこと。JSON以外の代表的なデータフォーマットとして、CSVやXMLといったものがあるが、それらと比較すると、**読み書きがしやすく、処理が重くなりづらい**、という点が優れている。以下のコードは生徒の名前と科目の点数を含んだデータ内容をJSON形式で表したものである。  
```
{
  {"Name" : "Ito", "English" : 70, "Math" : 80},
  {"Name" : "Suzuki", "English" : 90, "Math" : 60}
}
```  
[Reference19](https://datamix.co.jp/media/datascience/introduction-to-json/#box1)