ソースコードは　fireplace.game.py の　class BaseGame を参照のこと

主なメンバー変数\
	`self.players` ：　プレーヤーたち = [player1, player2]\
	`self.state = State.VALID`：ゲーム振興の状況。State.COMPLETEならば、ゲームが完結しているの意味\
	`self.current_player` ：手番のあるプレーヤー\

ちなみに、参照はできないが、`__myLog__`というメンバー変数があり、ここにゲーム履歴が入っている。（ver.2 	以降）

（必要に応じて追記する）