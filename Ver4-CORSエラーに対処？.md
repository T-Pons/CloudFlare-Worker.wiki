h1. Ver4 が完成

最終的に、iframe で読み込みが可能な版となった。

* 変更点1 CORSエラーに対処
* 変更点2 呼び出し側に、CSP を追加。
* 変更点3 X-Frame-Options の強制削除

の三点の変更で稼働した。

h2. CORSエラーに対処
response.headers.set("Access-Control-Allow-Origin", "*");　でむりやり後から追加をしたい。
ところが、「Can't modify immutable headers.」が乱発される。

どうも、Cloudflareの中の仕様で、request.headers を変更できないらしい。

たしかにサンプルのコードでも、みんな constで使ってる。 letやvarにしてもダメ。
これは、awaitの非同期アクセスが絡むため、途中で変更できないようにしてるみたい。

なので、わざわざ「new Response」してから、中身を編集する。

知らないとハマるね。

h2. 呼び出し側に、CSP を追加。
これは簡単。htmlレベルで、
<meta http-equiv="content-security-policy" content="child-src 'self' https://*.tachikawa-nsk.site/; " /> 
追加すればよい。


h2. X-Frame-Options の強制削除
「iframeで使って欲しく無い」ってヘッダディレクティブ。
しかし古いブラウザとかでは無視する(というか、昔は無かった機能)なので、中途半端ではある。

でも、モダンブラウザでは対応してるため、対処は必要。


***

とりあえず、lit.linkを転送して、自ドメイン名義で表示できて、iframeに埋め込めるぐらいにはなった。

***
<pre>
/*
  Lit.Link 自domain公開用の Cloudflare Workers
  1)URLをlit.linkに変更するだけ。
  2)pathname が無しの場合、 lit.linkのtopページを出しても仕方ないため、URLに自分のID追加。
  3)ログは外す。
*/

const MY_DOMAIN = "tachikawa-nsk.site"
const START_PAGE = "https://lit.link/1426c5c6-c218-4fc8-8663-afaba1ef63c5"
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
  console.log('start handleOptions\n')

  if (request.headers.get("Origin") !== null &&
    request.headers.get("Access-Control-Request-Method") !== null &&
    request.headers.get("Access-Control-Request-Headers") !== null) {
    // Handle CORS pre-flight request.
    let response2 = new Response(null, {headers: corsHeaders })
    response2.headers.set("Access-Control-Allow-Origin", "*")
    response2.headers.delete("X-Frame-Options")
    return response2
  } else {
    // Handle standard OPTIONS request.
    let response3 = new Response(null, {headers: { "Allow": "GET, HEAD, POST, PUT, OPTIONS", }, })
    response3.headers.set("Access-Control-Allow-Origin", "*")
    response3.headers.delete("X-Frame-Options")
    return response3
  }
}

async function fetchAndApply(request) {
  // console.log('start fetchAndApply\n');
  if (request.method === "OPTIONS") {return handleOptions(request)}
 /* url.pathname を使う */
  let url = new URL(request.url)
  let response4
  let response5

  if (url.pathname=='/' ) {
    // domain名だけの場合、自分のURLに強制追加.
    // 仕様的に から文字列 '' や nullではなく、'/'になるらしい。
    response4 = await fetch(`${SITE_ALL}/${SITE_FILE}`, {
      body: request.body, // must match 'Content-Type' header
      headers: request.headers,
      method: request.method, // *GET, POST, PUT, DELETE, etc.
    })
    response5 = new Response(response4.body, response4)
    response5.headers.set("Access-Control-Allow-Origin", "*")
    response5.headers.delete("X-Frame-Options")
    return response5
  } else {
    response4 = await fetch(`${SITE_ALL}/${url.pathname}`, {
      body: request.body, // must match 'Content-Type' header
      headers: request.headers,
      method: request.method, // *GET, POST, PUT, DELETE, etc.
    })
    response5 = new Response(response4.body, response4);
    // URLの書き換え。
  }
  response5.headers.set("Access-Control-Allow-Origin", "*")
  response5.headers.delete("X-Frame-Options")
  return response5
}

class ElementHandler {
}

</pre>