### class Damage 

Hitがtriggerされると、順に`Predamage, Damage`がtriggerされ、ダメージの量と形態が決定される。（ここではヒットポイントの減少は行われない。）`divine_shield, lifesteal, poisonous`の処理はDamageで行われる。

ちなみに、HitやDamageだけではﾀﾋ亡処理は行われない。

### class Deaths

Deathsはつぎの場所でtriggerされる

1. Spellカードが実行されたとき

2. BG_Attackが実行された後（BG_Attackにはふくまれておらず、自前でtriggerしている）

3. card.destroyが実行されたとき

4. カード実装でHitがtriggerされるときにはDeathsのtriggerも必要。

実行内容：`game.process_deaths()`がコールされ、ＨＰが0になる状況のものの処理を行う。

### `game.process_death()`

0. `game.process_death()`は「`Deaths`」で実行される。

1. 生きているentity全体(game.live_entities）のなかからto_be_destroyedフラグが立っているものだけをピックアップ

2. 次のものが実行される。

	self.action_start(BlockType.DEATHS, self, 0, None)

2. ピックアップされたentityについてzoneをGRAVEYARDにしたのちにDeathをtriggerする

3. そのあとに次の3行がコールされる

		self.check_for_end_game()
		self.trigger(self, actions, event_args=None)# Deathのtrigger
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
				print("(Game.action_end)Empty stack, refreshing auras")
			if type ==BlockType.DEATHS:
				if Config.LOGINFO:
					print("this case is annoying us.")
				return## avoid infinte loop
			self.refresh_auras()
			self.process_deaths()

1. `self.manager.action_end(type, source)`はゲームマネージャー周りの話なのでＯＫ
2. `self._action_stack -= 1`というフラグ調整も一応わかる（Death作業を行う間だけフラグが1加算されている）
3. `self._action_stack`が1以上だとすると、self.refresh_auras()とself.process_death()がコールされる。

特に、self.process_death()がコールされるところが問題で、ここが無限ループの温床になっている。いまは、どういう条件で無限ループが起こるか解析できていないので、無条件でreturnしているが、実はこのreturnはかなり頻繁に実行されており、適切に動いているかどうかの検証は必要である。一方で、`action_end`は`action_start`とペアになって別のところでもかなり頻繁にコールされており、この内容を変更することは影響が大きいと考えられる。

ここを訪れる理由としては、「ミニオンが死ぬ」(A)「Deathがtriggerされる」「deathrattleがtriggerされる」「deathrattleでダメージを受けた別のミニオンが死ぬ」「process_deathsがコールされる」のようなことが想定される。このばあい、(A)のところで_action_stack=1になっているので、`if not self._action_stack:`の対象になる。




### class Death

1. Deathrattle(target)がtriggerされる

## 例題

### 問題

バトグラにおいて「グウル」が相手を攻撃し、3ダメを受けてグウルは死亡。断末魔が発生し、すべてのミニオンに1ダメ。この1ダメをうけて、敵側の1/1インプが死亡。インプの断末魔が発生し、インプが2体召喚される。 

### 注目点

まず、連鎖的に死亡が発生しているが、正しく断末魔が1回動くためにはDeathが1回triggerされる必要がある。そのうえで無限ループに陥らないことが肝要。

* `BG_Attack(グウル,敵)`
	* `Hit(グウル,3)`
	* `PreDamage(グウル,3)`
	* `Damage(グウル,3)`（グウル.to_be_destroyed:=1）（ここでcard.damageが加算され、実質的に死亡するかの条件が得られる。）
* `Deaths()`（BG_Attackに引き続いてDeathsが呼ばれる。ここがやや人為的な作業になっている。これに従うならば、すべての単独のHitのtriggerに対してDeathsをtriggerしなければいけなくなる。）
	* `game.process_death()`
		* `game.action_start(BlockType.DEATHS, self, 0, None)` （`self._action_stack := 1`）
		* `グウル.zone:=Zone.GRAVEYARD`
		* `Death(グウル)`
			* `Deathrattle(グウル)`
				* `Hit(インプ,1)`
					* `Predamage(インプ,1)`
					* `Damage(インプ,1)`
				* `Deaths()`（Hitに引き続いてDeathsが呼ばれる）（グウルのdeathrattle内で）
					* `game.process_death()`
						* `game.action_start(BlockType.DEATHS, self, 0, None)` （`self._action_stack := 2`）
						* `インプ.zone:=Zone.GRAVEYARD`
						* `Death(インプ)`
						* `Deathrattle(インプ)`（以下略）
						* action_end(self, type, source):（`self._action_stack := 1`）
		* action_end(self, type, source):（`self._action_stack := 0`）
