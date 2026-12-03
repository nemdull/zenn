---
title: "Go 標準ライブラリだけで Clean Architecture — sf-meter-api の5層構成と DB の差し替え"
emoji: "🏗️"
type: "tech"
topics: ["go", "cleanarchitecture", "restapi", "postgresql", "test"]
published: false
---

## はじめに

「Clean Architecture の本は読んだ。でも Go の小さなプロジェクトにどう落とし込めばいいのか分からない」

この記事では、自分の学習用リポジトリ **sf-meter-api**（[github.com/nemdull/sf-meter-api](https://github.com/nemdull/sf-meter-api)）を題材に、Go でクリーンアーキテクチャを「最小構成で」実践したときの判断を解説します。

sf-meter-api は、SF 作品に登場する架空のテクノロジー（ドミネーター、ニューラルリンク、コールドスリープ…）に **「現実での実現可能性スコア（0〜100）」** を付けて返す、小さな REST API です。一覧（絞り込み・並べ替え・ページ分け）、1 件、ランダムに 1 件、全体の集計、そしてトークンで守った追加・更新・削除があります。題材が軽いぶん、レイヤーの役割がはっきり見えます。

技術的な特徴は次の 4 つです。

- Web フレームワークを使わず、**Go 1.22 以降の `net/http` 標準 ServeMux**（`"GET /api/v1/techs/{id}"` のパスパターン）だけで書いている
- 外部依存は PostgreSQL ドライバの `github.com/lib/pq` のみ
- 環境変数 `DATABASE_URL` があれば PostgreSQL、無ければメモリ実装で動く。**この差し替えが、依存の方向を守った結果として「自然に」できる**
- 「差し替えても結果が変わらない」ことを、**メモリ実装と PostgreSQL 実装に同じテストを当てて**確かめている

対象読者は「Go の基本文法は書けるが、設計パターンはこれから」という方です。

## 依存の矢印はいつも内側を向く

Clean Architecture の本質はこの一行に集約されます。

```
presentation ──▶ usecase ──▶ domain ◀── infrastructure
                    ▲                        │
                    └──── ports を実装する ───┘

registry（配線だけを知っている）
```

`domain` は DB も HTTP も知りません。`usecase` は「保存先に求めること」をインターフェース（ports）として自分で持ち、`infrastructure` がそれを**実装する**ことで、依存の向きが逆転します。`registry` だけが「どの実装をどこに差すか」を知っています。

## ディレクトリ構成（実物）

```
sf-meter-api/
├── main.go                        # 起動と、安全な停止
├── domain/
│   └── tech.go                    # エンティティ Tech・不変条件・エラーの種類
├── usecase/
│   ├── ports.go                   # TechRepository と TechQuery（usecase が必要とする抽象）
│   └── service.go                 # TechService
├── presentation/
│   ├── router.go                  # パスとハンドラーの対応、/health
│   ├── handler.go                 # HTTP ハンドラー（TechUseCase を自分で定義）
│   ├── respond.go                 # エラーを HTTP の応答に変換する
│   ├── dto.go                     # 外に出す形（DTO）
│   └── middleware.go              # 記録・CORS・トークンの確認
├── infrastructure/
│   ├── memory.go                  # メモリ実装（開発・テスト用）
│   ├── postgres.go                # PostgreSQL 実装
│   ├── seed.go                    # 初期データ
│   └── repotest/contract.go       # どの実装にも同じように当てるテスト
├── registry/
│   └── registry.go                # DI の配線。DATABASE_URL で実装を選ぶ
├── db/init.sql                    # テーブル定義と初期データ
├── docs/openapi.yaml              # API の仕様
├── docker-compose.yml             # PostgreSQL 16 + app
└── Makefile
```

`internal/` ディレクトリや `cmd/` は使っていません。この規模ではパッケージを 5 つに分けるだけで十分で、構造を増やすほど「ファイルが多いだけ」になります。

## 各レイヤーを実物のコードで見る

### domain — エンティティと不変条件、そしてエラーの種類

```go
// domain/tech.go（抜粋）
package domain

// ErrNotFound は、指定した技術が存在しないことを表す。
// リポジトリはこのエラーを返し、ハンドラーが 404 に変換する。
var ErrNotFound = errors.New("tech: not found")

// ValidationError は、不変条件に違反した項目と理由を持つ。
// ハンドラーは errors.As で取り出して、400 の応答に変換する。
type ValidationError struct {
	Field   string
	Message string
}

// Tech は、SF 作品に登場するテクノロジーと、その実現度を表す。
type Tech struct {
	ID          int
	Name        string
	Description string
	Score       int // 0〜100。現実にどれくらい近いか
}

func (t Tech) Validate() error {
	if strings.TrimSpace(t.Name) == "" {
		return &ValidationError{Field: "name", Message: "must not be empty"}
	}
	if utf8.RuneCountInString(t.Name) > MaxNameLength {
		return &ValidationError{Field: "name", Message: fmt.Sprintf("must be at most %d characters", MaxNameLength)}
	}
	// …説明の長さも同じように確かめる
	if t.Score < MinScore || t.Score > MaxScore {
		return &ValidationError{Field: "score", Message: fmt.Sprintf("%d is out of range [%d, %d]", t.Score, MinScore, MaxScore)}
	}
	return nil
}

// Level は、実現度がどの段階にあるかを返す（fiction / emerging / reality）。
func (t Tech) Level() Level {
	switch {
	case t.Score >= 70:
		return LevelReality
	case t.Score >= 30:
		return LevelEmerging
	default:
		return LevelFiction
	}
}
```

`import` は標準ライブラリだけ。**ビジネスルール（スコアは 0〜100、名前は必須で 100 文字まで）はここにしか書かない**のがポイントです。DB の制約（`CHECK (score >= 0 AND score <= 100)`）も `db/init.sql` に置いていますが、それは「二重の守り」であって、ルールの正はドメインです。

もう一つ、domain には**エラーの種類**を置いています。「見つからない」（`ErrNotFound`）と「入力が不変条件に違反している」（`ValidationError`）は、HTTP の言葉でも SQL の言葉でもなく、この API が扱う物事の言葉だからです。構造体に `json` タグが無いのも同じ理由で、JSON の形は presentation の DTO が決めます。

### usecase — 自分が必要とする抽象を自分で定義する

```go
// usecase/ports.go（抜粋）
package usecase

// TechQuery は、一覧を取るときの絞り込みと並べ替えの条件。
type TechQuery struct {
	Keyword  string  // 名前か説明に含まれる文字
	MinScore int     // 実現度の下限（含む）
	MaxScore int     // 実現度の上限（含む）
	Sort     SortKey // 並び順
	Limit    int     // 返す件数。0 なら全件
	Offset   int     // 先頭から飛ばす件数
}

// TechRepository は、技術情報の保存先を抽象化する。
// 見つからないときは、FindByID / Update / Delete が domain.ErrNotFound を返す。
type TechRepository interface {
	// Find は条件に合う技術と、絞り込み後の総件数（Limit / Offset を当てる前の数）を返す。
	Find(ctx context.Context, query TechQuery) (items []domain.Tech, total int, err error)
	FindByID(ctx context.Context, id int) (domain.Tech, error)
	Create(ctx context.Context, tech domain.Tech) (domain.Tech, error)
	Update(ctx context.Context, tech domain.Tech) (domain.Tech, error)
	Delete(ctx context.Context, id int) error
}
```

どのメソッドも最初の引数に `context.Context` を取ります。リクエストが途中で切れたら DB への問い合わせも止める、という Go の作法を、インターフェースの段階で約束にしておくためです。メモリ実装は使いませんが（引数名は `_`）、形はそろえます。

`TechService` には、リポジトリに委譲するだけでは済まない処理が入っています。

```go
// usecase/service.go（抜粋）
func (s *TechService) Create(ctx context.Context, input TechInput) (domain.Tech, error) {
	tech := domain.Tech{Name: input.Name, Description: input.Description, Score: input.Score}.Normalized()
	if err := tech.Validate(); err != nil {
		return domain.Tech{}, err
	}
	return s.repo.Create(ctx, tech)
}

func (s *TechService) Stats(ctx context.Context) (Stats, error) {
	items, _, err := s.repo.Find(ctx, AllTechs())
	if err != nil {
		return Stats{}, err
	}
	stats := Stats{
		Count:  len(items),
		Levels: map[domain.Level]int{domain.LevelFiction: 0, domain.LevelEmerging: 0, domain.LevelReality: 0},
	}
	// …平均・最小・最大と、段階ごとの件数を数える
	return stats, nil
}
```

「前後の空白を取り除く → 不変条件を確かめる → 保存する」の順番を決めているのが usecase です。**確かめるルールそのものは domain、確かめる順番と保存の指示は usecase**、と分けています。読み取りだけだった最初のころ、`TechService` はリポジトリに委譲するだけで、ほぼ空でした。それでも層を置いていたのは、あとで入るロジックの席を先に決めておくためです。書き込みと集計を足したとき、その席にそのまま座らせることができたので、層を先に置いておく判断は悪くなかったと思っています。

ランダムに 1 件返す `Random` は、乱数を返す関数を差し替えられるようにしてあります（`WithPicker`）。テストで「3 件目を選ぶ」と固定できるので、「たまたま通る」テストになりません。

### presentation — HTTP のことはここだけが知っている

```go
// presentation/handler.go（抜粋）
// TechUseCase は TechHandler が依存するビジネスロジックを抽象化する。
// presentation層側で定義することで、usecase.TechServiceの具象型に縛られず、
// テストではモックを注入できる。
type TechUseCase interface {
	List(ctx context.Context, query usecase.TechQuery) (usecase.TechList, error)
	Get(ctx context.Context, id int) (domain.Tech, error)
	Random(ctx context.Context) (domain.Tech, error)
	Stats(ctx context.Context) (usecase.Stats, error)
	Create(ctx context.Context, input usecase.TechInput) (domain.Tech, error)
	Update(ctx context.Context, id int, input usecase.TechInput) (domain.Tech, error)
	Delete(ctx context.Context, id int) error
}

// GetTechByID は 1 件を返す。GET /api/v1/techs/{id}
func (h *TechHandler) GetTechByID(w http.ResponseWriter, r *http.Request) {
	id, ok := pathID(w, r) // 正の整数でなければ 400 を返して false
	if !ok {
		return
	}
	tech, err := h.uc.Get(r.Context(), id)
	if err != nil {
		writeUseCaseError(w, r, err)
		return
	}
	writeJSON(w, http.StatusOK, toDTO(tech))
}
```

ハンドラーは短くなりました。エラーを HTTP の応答に変換する仕事を、1 か所に集めたからです。

```go
// presentation/respond.go（抜粋）
func writeUseCaseError(w http.ResponseWriter, r *http.Request, err error) {
	var invalid *domain.ValidationError
	switch {
	case errors.As(err, &invalid):
		writeJSON(w, http.StatusBadRequest, ErrorDTO{Error: ErrorBody{
			Code:    codeValidationFailed,
			Message: invalid.Field + " " + invalid.Message,
			Field:   invalid.Field,
		}})
	case errors.Is(err, domain.ErrNotFound):
		writeError(w, http.StatusNotFound, codeNotFound, "tech not found")
	default:
		slog.ErrorContext(r.Context(), "処理に失敗した", "error", err, "path", r.URL.Path, "request_id", requestIDFrom(r.Context()))
		writeError(w, http.StatusInternalServerError, codeInternal, "internal server error")
	}
}
```

判断は 3 つあります。

1. **`TechUseCase` インターフェースを presentation 側で定義している。** `usecase.TechService` という具象型に縛られず、「ハンドラーが必要とするメソッド」だけを自分で宣言する（Go の「インターフェースは使う側が定義する」慣習そのものです）。
2. **`domain.Tech` をそのまま返さず `dto.go` の `TechDTO` に変換している。** DTO には、ドメインの `Level()` から作った `level` が加わります。API のレスポンス形式とドメインモデルは変化する理由が違うので、変換を 1 か所に閉じ込めておくと、片方を変えてももう片方が壊れません。
3. **「どのエラーが何番か」を知っているのは `respond.go` だけ。** domain のエラーを `errors.Is`／`errors.As` で見分けて、400・404・500 に振り分けます。500 のときは中身を外に出さず、記録にだけ残します。

### infrastructure — 実装は 2 つ、インターフェースは 1 つ

メモリ実装は開発とテスト用です。

```go
// infrastructure/memory.go（抜粋）
type MemoryTechRepo struct {
	mu    sync.RWMutex
	store map[int]domain.Tech
	next  int
}

// FindByID は指定 ID の技術を返す。無ければ domain.ErrNotFound。
func (r *MemoryTechRepo) FindByID(_ context.Context, id int) (domain.Tech, error) {
	r.mu.RLock()
	defer r.mu.RUnlock()
	tech, ok := r.store[id]
	if !ok {
		return domain.Tech{}, domain.ErrNotFound
	}
	return tech, nil
}
```

PostgreSQL 実装は `database/sql` と `lib/pq` だけで書いています。

```go
// infrastructure/postgres.go（抜粋）
func (r *PostgresTechRepo) FindByID(ctx context.Context, id int) (domain.Tech, error) {
	var tech domain.Tech
	err := r.db.QueryRowContext(ctx,
		`SELECT id, name, description, score FROM techs WHERE id = $1`, id,
	).Scan(&tech.ID, &tech.Name, &tech.Description, &tech.Score)
	if errors.Is(err, sql.ErrNoRows) {
		return domain.Tech{}, domain.ErrNotFound
	}
	if err != nil {
		return domain.Tech{}, fmt.Errorf("postgres FindByID: %w", err)
	}
	return tech, nil
}
```

`sql.ErrNoRows` は infrastructure の都合なので外に漏らさず、**domain の言葉（`ErrNotFound`）に言い換えてから返します**。メモリ実装も同じエラーを返すので、どちらを差しても usecase と presentation のコードは変わりません。

### 「見つからない」をどう表すか — `(nil, nil)` をやめた話

最初の実装では、「見つからない」を `(nil, nil)` で返していました。ポインターが `nil` でエラーも `nil` なら 404、という約束です。読み取りだけの API のうちは、それで足りていました。

追加・更新・削除を足したところで、この約束が苦しくなりました。

- `Delete(id) error` には、`nil` にできる戻り値がそもそも無い。「消した」と「もともと無かった」を区別するには、結局エラーが要る
- `Update` も同じで、`(nil, nil)` は「更新できたのか、無かったのか」が読み手に伝わらない
- 呼ぶ側が `nil` の確認を忘れると、コンパイルは通って実行時に落ちる

そこで、**「見つからない」は `domain.ErrNotFound` で返す**、に統一しました。戻り値はポインターではなく値（`domain.Tech`）になり、呼ぶ側は `errors.Is(err, domain.ErrNotFound)` で見分けます。ハンドラーは `tech == nil` を見る必要がなくなり、上の `writeUseCaseError` が 404 に変換します。

「エラーにすると、本当の障害と区別しにくくならないか」という心配は、エラーに名前を付ければ消えます。名前の無いエラーは 500、`ErrNotFound` は 404。区別する場所は 1 か所です。

### 実装をそろえるのは、思ったより細かい

インターフェースを満たすだけでは、「差し替えても同じ」にはなりません。一覧の並び順が、実装ごとに少しずつ違ってしまうからです。

```go
// infrastructure/postgres.go（抜粋）
// 名前順は、メモリ実装（文字コード順）と結果をそろえるために COLLATE "C" を付けている。
func orderBy(key usecase.SortKey) string {
	switch key {
	case usecase.SortByScoreAsc:
		return "score ASC, id ASC"
	case usecase.SortByScoreDesc:
		return "score DESC, id ASC"
	case usecase.SortByName:
		return `name COLLATE "C" ASC, id ASC`
	default:
		return "id ASC"
	}
}
```

実際にそろえたのは、次のような点です。

- **同じスコアどうしの順番。** メモリ実装は Go の `map` から取り出すので、何もしないと毎回順番が変わります。どちらの実装も「同じ値なら ID 順」にしています
- **名前順の基準。** PostgreSQL は DB の照合順序で、Go の `strings.Compare` は文字コード順で並べます。`COLLATE "C"` で文字コード順に合わせました
- **`%` と `_` の扱い。** `ILIKE` ではワイルドカードですが、メモリ実装（`strings.Contains`）ではただの文字です。PostgreSQL 側でエスケープして、「文字として探す」にそろえました
- **0 件のときの戻り値。** `nil` ではなく空のスライスを返します（JSON にしたとき `null` ではなく `[]` になるように）

並び順を SQL に組み立てるところは、値をそのまま埋め込まず、決めた 4 通りの文字列だけを返しています。絞り込みの値はすべてプレースホルダー（`$1`、`$2`…）です。

### registry — 配線だけがここにある

```go
// registry/registry.go（抜粋）
func New(ctx context.Context, cfg Config, logger *slog.Logger) (*App, error) {
	var (
		repo   usecase.TechRepository
		pinger presentation.Pinger
		store  = "memory"
		closer = func() error { return nil }
	)
	if cfg.DatabaseURL != "" {
		pgRepo, err := infrastructure.NewPostgresTechRepo(ctx, cfg.DatabaseURL)
		if err != nil {
			return nil, err
		}
		repo, pinger, store, closer = pgRepo, pgRepo, "postgres", pgRepo.Close
	} else {
		repo = infrastructure.NewMemoryTechRepo(infrastructure.SeedTechs()...)
	}

	svc := usecase.NewTechService(repo)
	handler := presentation.NewRouter(presentation.NewTechHandler(svc), presentation.RouterOptions{
		AdminToken:     cfg.AdminToken,
		AllowedOrigins: cfg.AllowedOrigins,
		Store:          store,
		Pinger:         pinger,
		Logger:         logger,
	})
	return &App{Handler: handler, Store: store, Close: closer}, nil
}
```

**具象型の名前（`PostgresTechRepo`、`MemoryTechRepo`、`TechService`）が全部出てくるのはこのファイルだけ**です。「DB を変えたくなったら registry の 1 分岐を変える」が、依存の向きを守った見返りです。

一つだけ決めていることがあります。`DATABASE_URL` を設定したのに DB につながらないときは、メモリ実装に切り替えたりせず、**起動に失敗させます**。気づかないまま別の保存先で動いてしまうほうが、止まるより困るからです。

### main.go — 起動と、止め方

```go
// main.go（抜粋）
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

server := &http.Server{
	Addr:              net.JoinHostPort("0.0.0.0", port),
	Handler:           app.Handler,
	ReadHeaderTimeout: 5 * time.Second,
	ReadTimeout:       10 * time.Second,
	WriteTimeout:      15 * time.Second,
	IdleTimeout:       60 * time.Second,
}
// …ListenAndServe を別の goroutine で動かし、ctx が終わったら
shutdown, cancelShutdown := context.WithTimeout(context.Background(), 10*time.Second)
defer cancelShutdown()
return server.Shutdown(shutdown)
```

ルーティングは `presentation/router.go` に置いたので、`main.go` にあるのは「起動」と「止め方」だけです。Ctrl+C やコンテナの停止（SIGTERM）を受け取ったら、新しい受け付けを止め、処理中のリクエストが終わるのを 10 秒まで待ちます。`http.ListenAndServe` をそのまま呼ぶと時間の上限が無いので、`http.Server` を自分で作って上限を入れています。

Go 1.22 で ServeMux がメソッドとパスパラメータを扱えるようになったので、この規模なら gorilla/mux も chi も要りません。ただ、標準の ServeMux は「どのパスにも当たらない（404）」「メソッドが違う（405）」を文字だけで返します。ほかのエラーと同じ JSON の形にそろえるために、薄い包み（`withJSONFallback`）を 1 つ書いています。

## テスト — 「差し替えられる」を、約束ではなくテストにする

依存の向きを守った恩恵が一番わかりやすいのがテストです。`go test ./...` は、DB も HTTP サーバーも立てずに終わります。

### どの実装にも同じテストを当てる

このリポジトリで一番気に入っているのが `infrastructure/repotest` です。「リポジトリの実装が満たすべき振る舞い」を 1 つの関数にまとめ、実装の側は「テスト用のリポジトリの作り方」だけを渡します。

```go
// infrastructure/repotest/contract.go（抜粋）
// Factory は、Fixture だけが入った新しいリポジトリを返す。テストごとに呼ばれる。
type Factory func(t *testing.T) usecase.TechRepository

// Run は、リポジトリの実装が満たすべき振る舞いをまとめて確かめる。
func Run(t *testing.T, newRepo Factory) {
	// …
	t.Run("FindByID", func(t *testing.T) {
		repo := newRepo(t)
		// …ある ID は取り出せる
		if _, err := repo.FindByID(ctx, 999); !errors.Is(err, domain.ErrNotFound) {
			t.Errorf("無い ID は ErrNotFound になるはずが: %v", err)
		}
	})
	// 並び順／絞り込み／ページ分けと総件数／Create／Update／Delete／消した ID を使い回さない
}
```

```go
// infrastructure/memory_test.go
func TestMemoryTechRepo_Contract(t *testing.T) {
	repotest.Run(t, func(t *testing.T) usecase.TechRepository {
		return infrastructure.NewMemoryTechRepo(repotest.Fixture...)
	})
}

// infrastructure/postgres_test.go（抜粋）
func TestPostgresTechRepo_Contract(t *testing.T) {
	dsn := os.Getenv("TEST_DATABASE_URL")
	if dsn == "" {
		t.Skip("TEST_DATABASE_URL が無いので、PostgreSQL の結合テストは飛ばす")
	}
	// …接続して
	repotest.Run(t, func(t *testing.T) usecase.TechRepository {
		if err := repo.Reset(ctx, repotest.Fixture...); err != nil {
			t.Fatalf("初期データを入れ直せない: %v", err)
		}
		return repo
	})
}
```

手元では PostgreSQL のテストは飛ばされ、CI では PostgreSQL 16 を立てて両方に走らせます（`go test -race`）。上の「実装をそろえるのは、思ったより細かい」で挙げた点は、どれもこのテストが確かめています。テストのデータには、わざと同じスコアの 2 件と、`%` と `_` を含む 1 件を入れてあります。

「registry の 1 分岐で差し替えられる」は設計の主張ですが、**主張を保証しているのはこのテスト**です。

### usecase と presentation

usecase 層は、`TechRepository` を満たすモックを差します。絞り込みや並べ替えそのものは repotest で確かめるので、モックは「渡された値を覚えておき、決めた値を返すだけ」です。

```go
// usecase/tech_service_test.go（抜粋）
type mockTechRepo struct {
	techs    []domain.Tech
	forceErr error

	gotQuery usecase.TechQuery
	saved    *domain.Tech
	deleted  int
}
```

`saved` を見れば、「不正な入力のときは保存が呼ばれていない」「前後の空白が取り除かれてから保存されている」を確かめられます。

presentation 層は `httptest` で、ルーターごと試します。

```go
// presentation/handler_test.go（抜粋）
tests := []struct {
	path       string
	wantStatus int
	wantCode   string
}{
	{"/api/v1/techs/8", http.StatusOK, ""},
	{"/api/v1/techs/999", http.StatusNotFound, "not_found"},
	{"/api/v1/techs/abc", http.StatusBadRequest, "invalid_parameter"},
	{"/api/v1/techs/0", http.StatusBadRequest, "invalid_parameter"},
}
```

### 2 か所に書いたものは、テストに突き合わせさせる

どうしても同じ内容を 2 か所に書くことになる所が、2 つありました。

- **初期データ。** メモリ実装用の `seed.go` と、PostgreSQL 用の `db/init.sql`。`seed_test.go` が 2 つを読んで、件数・順番・中身が同じかを確かめます
- **API の仕様。** ルーターの `Routes()` と `docs/openapi.yaml`。テストが両方を突き合わせて、「実装にあるのに仕様書に無い」「仕様書にあるのに実装に無い」を落とします

1 か所にまとめる仕組みを入れるより、「ずれたら落ちるテスト」のほうが、この規模では安上がりでした。

## 動かし方

```bash
# メモリ実装で起動（DATABASE_URL 無し。初期データ 15 件）
go run .
curl -i "http://localhost:8080/api/v1/techs?q=通信&min_score=70"
# X-Total-Count: 2
# [{"id":7,"name":"ホログラム通信","description":"…","score":72,"level":"reality"},
#  {"id":8,"name":"量子暗号通信","description":"…","score":88,"level":"reality"}]

curl "http://localhost:8080/api/v1/stats"
# {"count":15,"average":46.9,"min":1,"max":91,"levels":{"emerging":6,"fiction":5,"reality":4}}

curl "http://localhost:8080/api/v1/techs/999"
# {"error":{"code":"not_found","message":"tech not found"}}

# PostgreSQL 16 と一緒に起動（db/init.sql がテーブル作成と 15 件の初期データを入れる）
docker compose up --build

# テストと静的検査
go test ./...
go vet ./...
```

追加・更新・削除は、サーバーに `ADMIN_TOKEN` を設定したときだけ使えます。設定していなければ、どんなリクエストにも 403（`writes_disabled`）を返します。うっかり公開しても、誰かに書き換えられないようにするためです。

`docker-compose.yml` は `db` に `pg_isready` のヘルスチェックを付け、`app` は `depends_on: condition: service_healthy` で DB の準備を待ちます。「起動順の競合で最初の接続に失敗する」典型的な問題を、リトライを書かずに避けられます。

## 割り切ったこと（正直に）

小さく保つために、意図的に後回しにしているものがあります。

- **集計とランダムは、全件を読んでから Go で計算している。** `Stats` と `Random` は `Find` で全件を取ってきます。15 件なら問題になりませんが、件数が増えたら SQL の集計（`AVG`、`COUNT … GROUP BY`）に移す所です。そのときは `TechRepository` にメソッドを足すことになります
- **認証は、固定のトークン 1 つ。** 利用者ごとの権限はありません。比較には `subtle.ConstantTimeCompare` を使っていますが、仕組みとしては最小です
- **名前順は文字コード順。** 2 つの実装をそろえることを優先したので、日本語として自然な並び（読みの順）ではありません
- **ページ分けは `limit` と `offset`。** 件数が多いと後ろのページほど遅くなる方式です
- **DB の変更を管理する仕組みが無い。** テーブルは `db/init.sql` を 1 回流すだけです
- **DB の接続プール設定を触っていない。** `sql.Open` のデフォルトのままです

## まとめ

| レイヤー | 責務 | import してよいもの |
|---|---|---|
| domain | エンティティ・不変条件・エラーの種類 | 標準ライブラリだけ |
| usecase | ビジネスロジック、必要な抽象（ports） | domain |
| presentation | HTTP の入出力、DTO 変換、エラーの変換、自分用の抽象 | domain、usecase の型 |
| infrastructure | リポジトリの実装（メモリ／PostgreSQL） | domain、usecase の ports、ドライバ |
| registry | 配線。具象型を知る唯一の場所 | 全部 |

守っているルールは一つだけ、**「依存の矢印を内側に向ける」**です。それを守った結果として、

- `DATABASE_URL` の有無で実装が差し替わる（registry の 1 分岐）
- usecase と presentation を DB なしでテストできる
- 「見つからない」を domain のエラーにそろえれば、ハンドラーは実装を知らずに済む
- 同じテストを 2 つの実装に当てれば、「差し替えても同じ」が主張ではなく事実になる

という具体的な見返りが得られました。パターンを完璧に守ることより、この一点を意識して小さく始めるのがおすすめです。

---

*コードは [github.com/nemdull/sf-meter-api](https://github.com/nemdull/sf-meter-api) にあります。Issue や PR も歓迎です。*
