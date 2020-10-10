      class Candidate(object)
		self.turn# ターン数
		self.card# プレーやアタックするカード（ヒーローやヒーローパワーもアリ）
		self.card2# 「すべてのミニオンに３ダメージ、または、一つのミニオンに５ダメージ」というときの選択肢
		self.type# BlockType.PLAY, BlockType.ATTACK, BlockType.POWER, ExceptionPlay.TURNENDのいずれか
		self.target#　対象となるカード（ヒーローも含む）
		self.score# エージェント作成用の変数
		self.notes# エージェント作成用の変数
