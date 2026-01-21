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