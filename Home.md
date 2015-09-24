```js
// 开始游戏
stage.add(player)

// 结束游戏
stage.remove(player)

// 暂停
createjs.Ticker.paused = true
// 恢复
createjs.Ticker.paused = false

// 参与碰撞的对象字典
player.hitter = {}

// 对象的碰撞区域
player.hitter['hero'].hitRect = 

// 对象被碰撞
player.hitter['hero'].dispatchEvent(new createjs.Event('hit'))
```