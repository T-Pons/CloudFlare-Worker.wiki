h1. Ver4 CORSエラーに対処

response.headers.set("Access-Control-Allow-Origin", "*");　でむりやり後から追加？

<pre>
/**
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
    console.log('start handleOptions\n');
  if (request.headers.get("Origin") !== null &&
    request.headers.get("Access-Control-Request-Method") !== null &&
    request.headers.get("Access-Control-Request-Headers") !== null) {
    // Handle CORS pre-flight request.
    var response2 = new Response(JSON.stringify(data), {headers: { "Content-Type": "application/json", }, })
    response2.headers.set("Access-Control-Allow-Origin", "*")
    return response2
  } else {
    // Handle standard OPTIONS request.
    var response3 = new Response(null, {headers: { "Allow": "GET, HEAD, POST, PUT, OPTIONS", }, })
    response3.headers.set("Access-Control-Allow-Origin", "*")
    return response3
  }
}

async function fetchAndApply(request) {
  // console.log('start fetchAndApply\n');

  if (request.method === "OPTIONS") {return handleOptions(request)}
 /* url.pathname を使う */
  let url = new URL(request.url)
  let response

  if (url.pathname=='/' ) {
    // domain名だけの場合、自分のURLに強制追加.
    // 仕様的に から文字列 '' や nullではなく、'/'になるらしい。
    response = await fetch(`${SITE_ALL}/${SITE_FILE}`, {
      body: request.body, // must match 'Content-Type' header
      headers: request.headers,
      method: request.method, // *GET, POST, PUT, DELETE, etc.
    })
    response.headers.set("Access-Control-Allow-Origin", "*")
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

class ElementHandler {
}

/* EOL  */
</pre>