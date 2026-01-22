Bookmarkletの勉強メモです。自分用にまとめています。

## はじめてのブックマークレット

コンソールに"Hello BookMarklet"と表示する。
```javascript
javascript:(
  function(){
    console.log("Hello BookMarklet");
  }();
)
```

上記のコードをブックマークレット用に1行にまとめる。
```javascript
javascript:(function(){console.log("Hello BookMarklet!");})();
```

"Hello BookMarklet"とアラートで表示する。
```javascript
javascript:(function(){alert("Hello BookMarklet!");})();
```

## サンプル

### 現在開いているページのタイトルとURLをコピーするブックマークレット

```javascript
javascript:(function(){const t=document.createElement('textarea');t.value=document.title+' '+location.href;t.style='position:fixed;top:-1000px';document.body.appendChild(t);t.select();document.execCommand('copy');t.remove();})();
```

### 引用箇所とリソース情報をコピーする

```javascript
javascript:(function(){var selectedText=window.getSelection().toString();var pageTitle=document.title;var pageURL=document.URL;var output='<a href="'+pageURL+'" target="_blank">'+pageTitle+'</a>\n<blockquote>'+selectedText+'</blockquote>';var textarea=document.createElement('textarea');textarea.value=output;document.body.appendChild(textarea);textarea.select();document.execCommand('copy');document.body.removeChild(textarea);})();
```

### 現在表示しているページの色がグレースケールになって薄くなる

```javascript
javascript:(function(){var style=document.getElementById('grayscale-style');if(style){style.parentNode.removeChild(style);}else{style=document.createElement('style');style.id='grayscale-style';style.innerHTML='* { filter: grayscale(100%) !important; }';document.head.appendChild(style);}})();
```

### セレクトしたテキストを伏せ字にする

```javascript
javascript:(function(){const selectedText=window.getSelection().toString();if(selectedText){const obscuredText='■'.repeat(selectedText.length);const range=window.getSelection().getRangeAt(0);range.deleteContents();range.insertNode(document.createTextNode(obscuredText));}else{alert("テキストが選択されていません");}})();
```

### ページロック

```javascript
javascript:(function(){const existingModal=document.getElementById('lockModal');if(existingModal){document.body.removeChild(existingModal);document.body.style.overflow='';return;}const modal=document.createElement('div');modal.id='lockModal';modal.style.position='fixed';modal.style.top='0';modal.style.left='0';modal.style.width='100%';modal.style.height='100%';modal.style.backgroundColor='rgba(0, 0, 0, 0.5)';modal.style.zIndex='9999';modal.style.display='flex';modal.style.alignItems='center';modal.style.justifyContent='center';const messageBox=document.createElement('div');messageBox.style.position='absolute';messageBox.style.top='10px';messageBox.style.right='10px';messageBox.style.backgroundColor='white';messageBox.style.padding='5px 10px';messageBox.style.borderRadius='5px';messageBox.innerText='ロック中';modal.appendChild(messageBox);document.body.appendChild(modal);document.body.style.overflow='hidden';})();
```

### 現在開いているアマゾンの個別商品ページのURLをシンプルにするブックマークレット

```javascript
javascript:(function(){if(location.href.search(/[^0-9A-Z]([B0-9][0-9A-Z]{9})([^0-9A-Z]|$)/)!=-1){location.href='https://www.amazon.co.jp/dp/'+RegExp.$1;}})();
```

## NotebookLM用に作成したブックマークレット

### 選択範囲にあるURLをコピーする

```javascript
javascript:(function(){var selection=window.getSelection();var links=Array.from(selection.getRangeAt(0).cloneContents().querySelectorAll('a'));var urls=links.map(link=>link.href).join('\n');navigator.clipboard.writeText(urls).then(function(){alert('選択範囲のURLをクリップボードにコピーしました。');}).catch(function(error){alert('コピーに失敗しました: '+error);});})();
```

### バイブコーディングの制作過程

下記は、Feloに入力したプロンプト。

```
【選択範囲にあるURLをコピーするブックマークレット】
ブックマークレットを実行すると
ページのURL (href=”{URL}”)を取得して、クリップボードにコピーする。
```

回答↓

選択範囲にあるURLをコピーするためのブックマークレットを作成するには、以下のJavaScriptコードを使用できます。このコードは、選択したテキストの中に含まれるリンクのURLを取得し、クリップボードにコピーします。

```javascript
javascript:(function() {
 var selection = window.getSelection();
 var links = Array.from(selection.getRangeAt(0).cloneContents().querySelectorAll('a'));
 var urls = links.map(link => link.href).join('\n');
 navigator.clipboard.writeText(urls).then(function() {
 alert('選択範囲のURLをクリップボードにコピーしました。');
 }).catch(function(error) {
 alert('コピーに失敗しました: ' + error);
 });
})();
```

このブックマークレットの動作は以下の通りです：
 1. 選択範囲の取得: window.getSelection()を使用して、ユーザーが選択したテキストを取得します。
 2. リンクの抽出: 選択範囲内のすべてのリンク（<a>タグ）を取得し、そのhref属性からURLを抽出します。
 3. クリップボードへのコピー: 抽出したURLを改行で区切り、navigator.clipboard.writeText()を使ってクリップボードにコピーします。
 4. 成功/失敗の通知: コピーが成功した場合はアラートで通知し、失敗した場合はエラーメッセージを表示します。
このコードをブックマークとして保存するには、以下の手順を行ってください：
 1. ブラウザのブックマークバーを表示します。
 2. ブックマークバーを右クリックし、「ページを追加」または「ブックマークを追加」を選択します。
 3. 名前を適当に入力し、URL欄に上記のJavaScriptコードを貼り付けます。
 4. 保存して、必要なページで選択範囲を指定した後にこのブックマークレットを実行します。
これにより、選択した範囲内のすべてのURLを簡単にコピーすることができます。

さらに下記をプロンプトを追加。

```
以下のコードをブックマークレット用に変換して。

javascript:(function() {
    var selection = window.getSelection();
    var links = Array.from(selection.getRangeAt(0).cloneContents().querySelectorAll('a'));
    var urls = links.map(link => link.href).join('\n');
    
    navigator.clipboard.writeText(urls).then(function() {
        alert('選択範囲のURLをクリップボードにコピーしました。');
    }).catch(function(error) {
        alert('コピーに失敗しました: ' + error);
    });
})();
```

NotebookLM用のブックマークレットが完成。

## おまけ:ブラウザをテキストエディタのようにするブックマークレット

```
data:text/html, *{font-family: Consolas, Monospace; line-height:1.5em; caret-color: red;}
```