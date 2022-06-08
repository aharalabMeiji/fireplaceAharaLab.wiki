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

		self.check_for_end_game()
		self.trigger(self, actions, event_args=None)
		self.action_end(BlockType.DEATHS, self)

### game.action_start


	def action_start(self, type, source, index, target):
		self.manager.action_start(type, source, index, target)
		if type != BlockType.PLAY:
			self._action_stack += 1

`self.manager.action_start(BlockType.DEATHS, self, 0, None)`が実行される。（ゲームマネージャーの動きについては別途解析を行う。今のところ無害）そのあと

		self._action_stack += 1

というフラグ調整が行われる。


### game.action_end

	def action_end(self, type, source):
		self.manager.action_end(type, source)

		if self.ended:
			#raise GameOver("The game has ended.")
			return
		if type != BlockType.PLAY:
			self._action_stack -= 1
		if not self._action_stack:
			if Config.LOGINFO:
				print("(Game.action_end)Empty stack, refreshing auras and processing deaths")
			if type ==BlockType.DEATHS:
				if Config.LOGINFO:
					print("this case is annoying us.")
				return## avoid infinte loop
			self.refresh_auras()
			self.process_deaths()

1. `self.manager.action_end(type, source)`はゲームマネージャー周りの話なのでＯＫ
2. `self._action_stack -= 1`というフラグ調整も一応わかる（Death作業を行う間だけフラグが1加算されている）
3. `self._action_stack`が1以上だとすると、self.refresh?auras()とself.process_death()がコールされる。

特に、self.process_death()がコールされるところが問題で、ここが無限ループの温床になっている。いまは、どういう条件で無限ループが起こるか解析できていないので、無条件でreturnしているが、実はこのreturnはかなり頻繁に実行されており、適切に動いているかどうかの検証は必要である。

ここを訪れる理由としては、「ミニオンが死ぬ」(A)「Deathがtriggerされる」「deathrattleがtriggerされる」「deathrattleでダメージを受けた別のミニオンが死ぬ」「process_deathsがコールされる」のようなことが想定される。このばあい、(A)のところで_action_stack=1になっているので、`if not self._action_stack:`の対象になる。しかし、process_deathsをコールしてよいのか・・・・を再考する必要がある。はず。




### class Death



