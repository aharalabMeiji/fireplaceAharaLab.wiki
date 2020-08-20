実装はfireplace.card.pyに、カードの扱いの実装はfireplace.cardsフォルダにある。\

主なメンバー\
self.health ：残り体力\
self.max_health ：体力の初期値\
self.atk :攻撃力\
self.taunt 挑発であるかどうか\
self.data.description カードに書かれている「記述」\
self.minion, self.spell, self.weapon カードの属性

self.zone：カードがいる場所。\
>     class Zone(IntEnum):
>         	"""TAG_ZONE"""
>         	INVALID = 0
>         PLAY = 1
>         DECK = 2
>         HAND = 3
>         GRAVEYARD = 4
>         REMOVEDFROMGAME = 5
>         SETASIDE = 6
>         SECRET = 7


self.playable()：手持ちのカード\
self.play()\
self.play(target=*)\
self.attack(target=*)\




