「再攻撃」の意味らしい。

	class BT_430:
		"""Warglaives of Azzinoth"""
		# After attacking a minion, your hero may attack again.
		events = Attack(FRIENDLY_HERO, ALL_MINIONS).after(
			ExtraAttack(FRIENDLY_HERO))

