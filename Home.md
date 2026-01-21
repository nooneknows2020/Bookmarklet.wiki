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

