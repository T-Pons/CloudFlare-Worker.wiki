h1. Ver2
p.これは、htmlの中が相対パスになっていたため対処。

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