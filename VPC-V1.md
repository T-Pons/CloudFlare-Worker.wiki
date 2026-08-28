h1. workers VPCのサンプル

worker VPCのサンプルと言いつつ、まだVPCは使ってない。
"https://modx.tachikawa-nsk.site/" でアクセスして、fc2wikiの表示をさせる。

面倒なようでも、エラー出さないでstep by stepせんと。


<pre>
const SITE_ALL = "https://tpons.wiki.fc2.com/" 

addEventListener('fetch', event => {
  event.respondWith(fetchAndApply(event.request))
})


async function fetchAndApply(request) {
	 let requestUrl =  new URL(request.url);
	 // requestUrl.toString().replace( 'modx.', 'cdn.' );
	 // requestUrl.toString().replace( 'www.',  'cdn.' );


	//let res = await fetch(requestUrl , request);
    let res  = await fetch(`${SITE_ALL}/${requestUrl.pathname}`, {
      body: request.body, // must match 'Content-Type' header
      headers: request.headers,
      method: request.method, // *GET, POST, PUT, DELETE, etc.
    })
	return res;
};
</pre>
