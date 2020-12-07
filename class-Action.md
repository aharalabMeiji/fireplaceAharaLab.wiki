**このページの内容は「カードの能力を実装する」ために必要な知識です。エージェント作成には関係ありません。**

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

`Buff(T,BUFF)`スタッツを変更する

`Bounce(T)`ミニョンをハンドに呼び戻す

`CopyDeathrattles(T,DEATHRATTLES)`断末魔の能力をコピーする

`Counter(T)`？

`Predamage(T,A)`

`PutOnTop(T,C)`カードをデッキトップに入れる

`Damage(T,A)`ダメージを与える（Hitとの違いは？）

`Deathrattle(T)`断末魔の能力を？

`Battlecry(C,T)`雄叫びの能力を？

`Destroy(T)`ミニオンを破壊する

`Discard(T)`カードを捨てる

`Discover(T,CARDS)`カード群の中から発見する

`Draw(T,C)`カードをデッキから引く、カードをハンドに加える

`Give(T,C)`カードをハンドに加える

`Fatigue(T)`

`ForceDraw(T)`無理やりデッキから引かせる

`DrawUntil(T,A)`指定枚数になるまでデッキから引く

`FullHeal(T)`ヘルスを満タンにする

`GainArmor(T,A)`攻撃力をアップする

`GainMana(T,A)`マナをアップする

`SpendMana(T,A)`マナを消費する

`FillMana(T)`マナを満タンにする

`ManaThisTurn(T,A)`このターンだけマナ数を変更する

`Hit(T,A)`顔をなぐる

`Heal(T,A)`ヘルスをアップする

`Mill(T,A)`Ａ枚のデッキトップを捨てる

`Morph(T,C)`ＴをＣに変化させる

`Retarget(T,C)`攻撃対象を変更する

`Reveal(T)`秘策を明かす

`SetCurrentHealth(T,A)`ヘルスの値を設定する

`SetTag(T,TAGS)`タグをオンにする

`UnsetTag(T,TAGS)`タグをオフにする

`Silence(T)`沈黙にする

`Summon(T,C)`召喚する

`Suffle(T,C)`デッキの中にカードを混ぜる

`Swap(T,OTHER)`ゾーンを交換する

`SwapHealth(T,OTHER,BUFF)`体力を交換する

`Steal(T,CONTROLLER)`ＴをＣＯＮＴＲＯＬＬＥＲが盗む

`UnlockOverload(T)`オーバーロードされているものをキャンセルする

`CastSpell(C)`呪文を唱える

`Evolve(T,A)`Ｔのカードのコストを上げるような別のカードにする

`ExtraAttack(T)`再攻撃

`SwapState(T,OTHER,BUFF)`スタッツを交換する

`CopyState(T,BUFF)`スタッツをコピーする

`RefreshHeroPower(HEROPOWER)`ヒロパを交換する

`Upgrade(T)`target.upgrade_counter +=1

`Awaken(T)`眠るミニオンを起こす
