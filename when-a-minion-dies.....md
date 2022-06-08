### class Damage 

Hitがtriggerされると、順に`Predamage, Damage`がtriggerされ、ダメージの量と形態が決定される。（ここではヒットポイントの現象は行われない？！）`divine_shield, lifesteal, poisonous`の処理はDamageで行われる。

ちなみに、HitやDamageだけではﾀﾋ亡処理は行われない。

### class Deaths

Deathsはつぎの場所でtriggerされる

1. Spellカードが実行されたとき

2. BG_Attackが実行された後（BG_Attackにはふくまれておらず、自前でtriggerしている）

3. card.destroyが実行されたとき

4. カード実装でHitがtriggerされるときにはDeathsのtriggerも必要。

実行内容：`game.process_deaths()`がコールされ、ＨＰが0になる状況のものの処理を行う。

### `game.process_death()`

1. 生きているentity全体(game.live_entities）のなかからto_be_destroyedフラグが立っているものだけをピックアップ

2. 次のものが実行される。

	self.action_start(BlockType.DEATHS, self, 0, None)

2. ピックアップされたentityについてzoneをGRAVEYARDにしたのちにDeathをtriggerする

3. そのあとに次の3行がコールされる（ここが問題）

`	self.check_for_end_game()`
	`self.trigger(self, actions, event_args=None)`
	`self.action_end(BlockType.DEATHS, self)`

### game.action_start

	self.manager.action_start(BlockType.DEATHS, self, 0, None)

が実行される。（ゲームマネージャーの動きについては別途解析を行う。今のところ無害）

	self._action_stack += 1

というフラグ調整が行われる。


### game.action_end


### class Death



