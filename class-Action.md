`Action`は`GameAction`(GA)と`TargetedAction`(TA)からなる。

`class Action`は、以下の関数を持つ\
`after, on, then` : 関数間の接続を表すもの\
`broadcast, queue_broadcast, resolve_broadcast` : アクションを実行するもの\
`matches` : 条件一致を判定するもの

## GameAction

以下はGAの一覧である。（A=ATTACKER,C=CARD,CH=CHOOSE,CS=CARDS,D=DEFFENDER,E=ENTITY,I=INDEX,P=PLAYER,）

`Attack(A,D)`攻撃したかどうか

`BeginTurn(P)`ターンが始まったかどうか

`EndTurn(P)`ターンが終わったかどうか

`Concede(P)`投了

`Disconnect(P)`

`Deaths()`プレイゾ－ンの死を処理する

`Death(E)`死

`Joust(CHALLENGER, D)`一騎打ち

`Choice(P,CS,C)`

`GenericChoice(P.CS.C)`

`MulliganCHoice(P,CS,C)`

`Play(P,C,T,INDEX,CHOOSE)`カードをプレイする

`Activate(P,C,T)`ヒロパをプレイする

`Overload(P,AMOUNT)`オーバーロードを増減する

## TargetedAction

以下では T=TARGET, B=BUFF, A=AMOUNT, C=CARD, CS=CARDS,

`Buff(T,BUFF)`

`Bounce(T)`

`CopyDeathrattles(T,DEATHRATTLES)`

`Counter(T)`

`Predamage(T,A)`

`PutOnTop(T,C)`

`Damage(T,A)`

`Deathrattle(T)`

`Battlecry(C,T)`

`Destroy(T)`

`Discard(T)`

`Discover(T,CARDS)`

`Draw(T,C)`

`Fatigue(T)`

`ForceDraw(T)`

`DrawUntil(T,A)`

`FullHeal(T)`

`GainArmor(T,A)`

`GainMana(T,A)`


