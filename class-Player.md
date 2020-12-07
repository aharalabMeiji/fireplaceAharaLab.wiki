プレーヤーのクラス　fireplace.player.py に実装されている

主なメンバー変数.\
self.name：名前\
self.deck：デッキエージェント（相手のここを覗いてしまうとチートになってしまう気がするが・・・）\
self.hand：手札\
self.field:場に出ているカードたち\
self.graveyard：墓場にいるカードたち\
self.hero：ヒーロー\
self.hero.power：ヒーローパワー\
self.weapon：武器\
self.opponent：対戦相手\
（self.opponent.handとすれば対戦相手の手札が見えてしまうけどね。）\
self.max_mana：最大マナ\
self.mana()：その時点での残りマナ\
self.characters()：場に出ているミニョンたち\
self.entities()：フィールドから見えているすべて（ヒーローやヒーローパワーも含む）\


ゲームセッティングに関するもの\
self._start_hand_size：プレーヤーに配られる最初の枚数\


