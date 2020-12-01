基本形

       GameAction.on(TargetedAction``)

# 実例

* a

       class NEW1_012:
           """Mana Wyrm"""
           events = OWN_SPELL_PLAY.on(Buff(SELF, "NEW1_012o"))

* s

       class EX1_287:
           """Counterspell"""
           secret = Play(OPPONENT, SPELL).on(
               Reveal(SELF), Counter(Play.CARD)
           )

* s

       class EX1_610:
           """Explosive Trap"""
           secret = Attack(ENEMY_CHARACTERS, FRIENDLY_HERO).on(
               Reveal(SELF), Hit(ENEMY_CHARACTERS, 2)
           )

* d

       class EX1_531:
           """Scavenging Hyena"""
           events = Death(FRIENDLY + BEAST).on(Buff(SELF, "EX1_531e"))

* e

       class EX1_612o:
       	update = Refresh(FRIENDLY_HAND + SECRET, {GameTag.COST: SET(0)})
       	events = Play(CONTROLLER, SECRET).on(Destroy(SELF))

* f

       class EX1_102:
       	"""Demolisher"""
       	events = OWN_TURN_BEGIN.on(Hit(RANDOM_ENEMY_CHARACTER, 2))

* g 

       class Mekka3:
       	"""Emboldener 3000"""
       	events = OWN_TURN_END.on(Buff(RANDOM_MINION, "Mekka3e"))
       Mekka3e = buff(+1, +1)

* h

       class EX1_136:
       	"""Redemption"""
       	secret = Death(FRIENDLY + MINION).on(FULL_BOARD | (
       		Reveal(SELF),
       		Summon(CONTROLLER, Copy(Death.ENTITY)).then(SetCurrentHealth(Summon.CARD, 1))
       	))

* i

       class NEW1_036e2:
       	events = Summon(CONTROLLER, MINION).on(Buff(Summon.CARD, "NEW1_036e"))
