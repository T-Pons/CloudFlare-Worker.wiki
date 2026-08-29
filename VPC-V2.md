h1. なんと、worker VPCの動作も無事終わった。

p. なんか、あっさり動いた。
* fetchのenvを拾って来れる呼び方を利用する。なんか複数Verあるが、新しい方じゃないとダメっぽ。
* 味噌が、「env.wwwbind.fetch」と成っている箇所。 

** envが、実行環境のあれやこれや。バインディングもここに入る
** wwwbindが、バインディングを作る時に付けた名前。
** バインディングも、サービス単位のと、トンネル単位のとがある。今回はトンネルをバインディングしてる。つうか、普通トンネル単位っぽい。普通は、複数サービスを連携したいわけで。
** サービスの宛先 「ローカルIP:port番号 」はハードコーディングしてる。まぁこれは変更しないだろうし。

<pre>
/*
 Worker VPCの試験
 動いた版。
*/
//const SITE_ALL = "https://tpons.wiki.fc2.com/" 
const SERVER_PATH="http://192.168.1.46:82/"

export default {
  async fetch(request, env, ctx) {
	 let url = new URL(request.url);
	 var callpathname ="";

    // domain名だけの場合、自分のURLに強制追加.
    // 仕様的に から文字列 '' や nullではなく、'/'になるらしい。
  	if (url.pathname=='/' ) {
		console.log('no path\n');
	   callpathname="/index.html";
	}else{
	   console.log('normal path\n');
	   callpathname=url.pathname;
	}
	 // requestUrl.toString().replace( 'modx.', 'cdn.' );
	 // requestUrl.toString().replace( 'www.',  'cdn.' );


	console.log(SERVER_PATH+callpathname+'\n');
    let res  = await env.wwwbind.fetch(SERVER_PATH+callpathname);
	return res;
  },
};

/* 
 サンプルのfetchの仕方と、取り先 tunnel
 service:  http://192.168.1.46:82/index.html # modx2 = /var/www/modx
await env.INTERNAL_API.fetch("http://10.0.1.50:8080/api/data");
*/
</pre>