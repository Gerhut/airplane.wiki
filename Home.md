```js
// 开始游戏
stage.add(player)

// 结束游戏
stage.remove(player)

// 暂停
player.dispatchEvent(new createjs.Event('pause'))
// 恢复
player.dispatchEvent(new createjs.Event('resume'))

// 参与碰撞的对象字典
player.hitter = {}

// 对象的碰撞区域
player.hitter['hero'].hitRect = 

// 对象被碰撞
player.hitter['hero'].dispatchEvent(new createjs.Event('hit'))
```