# Ver2　表示がおかしい

サイトの表示自体は達成するも、CSSが効いてない感じ。

htmlの中が相対パスになっていたっぽい。

* 当初、URLを全書き換えしようと苦戦。
* 当然うまくいかん。そもそも行が増えてsyntax error 止まらん
* あ、サイトのBaseURLを勘違いしてね？ 


<pre>
const SITE_ALL = "https://lit.link/" 
const SITE_FILE = "1426c5c6-c218-4fc8-8663-afaba1ef63c5"
</pre>
と分けたら、あっさりcssや画像類など、問題なく読み込む。

ただし、呼び出す側がpathname付きで呼ぶ必要はある。
<pre>
https://<サービス名>.<自domain>/<lit.linkの自ページID>
 こんなの=1426c5c6-c218-4fc8-8663-afaba1ef63c5
</pre>
で表示する必要は発生した。

コーディングとしては

* requestの、URLを利用して、 javascriptの URLオブジェクト生成。
* pathname部分は分けないと狂う。
* fetchのパラメータで、${SITE_ALL}/${url.pathname} ってやればOK。

もう一つ変更点。
* 旧式の await fetch 型のアクセスから、
* 新型の addEventListener("fetch", (event) => 
へ変更。

それぞれ 「Module Worker」「Service Worker」という名前らしい。
Service 型のほうは、外部環境(バインディングなど、通信の設定)を引き継げるため、実質は server worker 一択。

VPCのworker作っててハマった。古いドキュメントやサンプルが転がってるため、騙されたという。

<pre>

const MY_DOMAIN = "tachikawa-nsk.tokyo"

const START_PAGE = "https://lit.link/1426c5c6-c218-4fc8-8663-afaba1ef63c5"
const DISQUS_SHORTNAME = "Tachikawa_Nishiki"

const SITE_ALL = "https://lit.link/" 
const SITE_FILE = "1426c5c6-c218-4fc8-8663-afaba1ef63c5"

addEventListener('fetch', event => {
  event.respondWith(fetchAndApply(event.request))
})

const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, HEAD, POST,PUT, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type",
}

function handleOptions(request) {
    console.log('start handleOptions\n');
  if (request.headers.get("Origin") !== null &&
    request.headers.get("Access-Control-Request-Method") !== null &&
    request.headers.get("Access-Control-Request-Headers") !== null) {
    // Handle CORS pre-flight request.
    return new Response(null, { headers: corsHeaders })
  } else {
    // Handle standard OPTIONS request.
    return new Response(null, { headers: { "Allow": "GET, HEAD, POST, PUT, OPTIONS", } })
  }
}

async function fetchAndApply(request) {
  // console.log('start fetchAndApply\n');

  if (request.method === "OPTIONS") {return handleOptions(request)}
 /* url.pathname を使う */
  let url = new URL(request.url)
  let response

  if ((url.pathname.startsWith("/manage"))) {
    // CloudFlare経由の場合、管理者動作はさせない
    // ネタで、402 Payment Required
    const myOptions = { status: 402, statusText: "Payment Required!" };
      response = new Response("Payment Required!", myOptions)
    response.headers.set('Access-Control-Allow-Origin', "*")
    return response
  } else {
    response = await fetch(`${SITE_ALL}/${url.pathname}`, {
      body: request.body, // must match 'Content-Type' header
      headers: request.headers,
      method: request.method, // *GET, POST, PUT, DELETE, etc.
    })
    response = new Response(response.body, response);
    // URLの書き換え。
  }
  return response
}

/* EOL  */
</pre>