## CSSアニメーションの発生履歴をコンソールに出力する

```js
document.addEventListener('transitionstart', function(e) {
	if (e.propertyName != 'transform') {
		return;
	}
	if (e.type != 'transitionstart') {
		return;
	}
	console.log(new Date().getMilliseconds(), e.path[0]); // ここミリ秒出してるだけなので気をつけて
})
```