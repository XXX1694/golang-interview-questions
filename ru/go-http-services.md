# HTTP-сервисы и REST API: вопросы на собеседовании

net/http, паттерны ServeMux, middleware, таймауты, graceful shutdown. Middle · 23 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/go-http-services/)** · [Все темы по Go](../README.ru.md#все-темы)

### 1. Как написать минимальный HTTP-сервер на `net/http` и за что отвечают `http.Handler`, `http.HandlerFunc` и `http.ServeMux`?

Под `http.Handler` подходит любой тип с методом `ServeHTTP(w, r)`; `http.HandlerFunc` превращает обычную функцию в такой тип; `http.ServeMux` служит хендлером, который по паттерну направляет каждый запрос в другой хендлер. Дальше его обслуживает `http.ListenAndServe(addr, mux)`.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/how-do-you-write-a-minimal-http-server-with-net-http/)

### 2. Как в хендлере прочитать параметр пути, query-параметр, заголовок и JSON-тело и вернуть JSON-ответ?

Значения пути берутся из `r.PathValue("id")`, query-параметры из `r.URL.Query().Get("q")`, заголовки из `r.Header.Get(...)`, а тело приходит потоком, который декодируют через `json.NewDecoder(r.Body)`. Для ответа задайте `Content-Type`, затем статус, затем закодируйте тело.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-70817)

### 3. Этот хендлер должен ответить `201 Created` с JSON-телом. Какой статус и `Content-Type` на самом деле получит клиент и почему?

```go
func createItem(w http.ResponseWriter, r *http.Request) {
	item := Item{ID: 42, Name: "lamp"}

	json.NewEncoder(w).Encode(item)
	w.WriteHeader(http.StatusCreated)
	w.Header().Set("Content-Type", "application/json")
}
```

Клиент получит `200 OK` с `Content-Type: text/plain; charset=utf-8`. Первый `Write` отправляет строку статуса и заголовки, поэтому последующие `WriteHeader` и `Header().Set` уже ничего не меняют.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71003)

### 4. Какие HTTP-методы безопасные и идемпотентные, чем `PUT` отличается от `PATCH` и какие коды ответа возвращать в типичных случаях?

Безопасные методы (`GET`, `HEAD`, `OPTIONS`) не меняют состояние сервера; идемпотентные дают одинаковый эффект, отправлены они один раз или десять: это безопасные плюс `PUT` и `DELETE`. `POST` и `PATCH` по умолчанию ни то ни другое, поэтому повторять их рискованно.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-70818)

### 5. Что Go 1.22 добавил в маршрутизацию `http.ServeMux` и как mux выбирает хендлер, если подходят два паттерна?

Теперь паттерн может содержать метод и wildcard-сегменты, например `GET /items/{id}`, а хендлер читает значение через `r.PathValue("id")`. Если подходят несколько паттернов, побеждает самый специфичный; два пересекающихся паттерна, из которых ни один не специфичнее, вызывают панику при регистрации.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71002)

### 6. Как `net/http` обслуживает много запросов одновременно и что это значит для состояния, общего для хендлеров?

Сервер обслуживает каждое соединение в отдельной горутине, а в HTTP/2 отдельную горутину получает ещё и каждый поток запроса, так что один хендлер выполняется параллельно для множества запросов. Всё, что хендлеры делят между собой, должно быть безопасно для конкурентного доступа.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-70819)

### 7. Что такое middleware в Go и как написать middleware, которое логирует метод, путь, статус и длительность и передаёт ID запроса по цепочке?

Middleware представляет собой функцию `func(http.Handler) http.Handler`, которая оборачивает следующий хендлер и выполняет код до и после него. Чтобы залогировать статус, нужна обёртка над `ResponseWriter`, а ID запроса передаётся по цепочке в `r.Context()`.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/what-is-middleware-in-go/)

### 8. В каком порядке выполняется цепочка middleware вида `a(b(c(mux)))` и где в ней должны стоять request ID, логирование, recovery, CORS и auth?

Самая внешняя обёртка выполняется первой на входе и последней на выходе: в `a(b(c(mux)))` слой `a` видит запрос раньше `b` и `c`. Поэтому каждый слой должен стоять снаружи тех слоёв, которые от него зависят.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71005)

### 9. Найдите баг: после паники в хендлере экспорта часть клиентов получает `200` с оборванным JSON, оканчивающимся на `internal error`.

```go
func recoverPanics(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if v := recover(); v != nil {
				slog.Error("panic", "err", v)
				http.Error(w, "internal error", http.StatusInternalServerError)
			}
		}()
		next.ServeHTTP(w, r)
	})
}
func export(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, `{"rows":[1,2,`)
	var m map[string]int
	m["x"] = 1 // panics mid-response
}
```

Middleware отправляет `http.Error`, хотя хендлер уже записал часть тела, поэтому `500` не заменит зафиксированный `200`: сервер пишет `superfluous response.WriteHeader call`, а `internal error` дописывается к недописанному JSON.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-70826)

### 10. Как безопасно декодировать JSON-тело запроса и что не так с `body, _ := io.ReadAll(r.Body)` и последующим `json.Unmarshal`?

`io.ReadAll` буферизует всё, что прислал клиент, так что одно огромное тело может исчерпать память, а проигнорированная ошибка скрывает оборванную загрузку. Ограничьте тело через `http.MaxBytesReader`, декодируйте через `json.NewDecoder` и превращайте каждый вид ошибки в правильный 4xx.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71009)

### 11. Как JSON API должен сообщать об ошибках и ошибках валидации по полям и почему `http.Error(w, err.Error(), 500)` для этого не подходит?

Возвращайте стабильное JSON-тело ошибки в стандартной форме RFC 9457 problem details (`application/problem+json`) со статусом, который говорит, чья это вина. `http.Error` пишет `text/plain`, а с `err.Error()` ещё и раскрывает внутренности вроде SQL и имён таблиц.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71004)

### 12. Как бы вы разделили REST-сервис на Go на слои хендлеров, сервисов и репозиториев и как хендлеры получают свои зависимости?

Хендлеры занимаются только HTTP, сервисный слой держит бизнес-правила, а репозиторий прячет базу данных. Зависимости направлены внутрь и передаются как поля структур, которые один раз собираются в `main`, без глобальных переменных пакета, поэтому каждый тест может собрать свою копию.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/how-would-you-structure-a-go-rest-service-into-handler-service-and-repository/)

### 13. Как бы вы спроектировали REST API для ресурса вроде постов блога: URL, методы, пагинацию и версионирование?

Моделируйте существительные как ресурсы (`/posts`, `/posts/{id}`, `/posts/{id}/comments`), пусть действие передаёт HTTP-метод, возвращайте честные коды ответа, пагинируйте каждый список и версионируйте API так, чтобы существующие клиенты никогда не ломались.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/how-would-you-design-a-rest-api-for-a-resource-such-as-blog-posts/)

### 14. Что бы вы взяли для нового сервиса (стандартный mux из `net/http`, chi, gin, echo или fiber) и чем платите за каждый выбор?

Начиная с Go 1.22 стандартный mux умеет методы и параметры пути, так что чистого `net/http` или chi, если нужны группы маршрутов и middleware на маршрут, хватает большинству сервисов. Gin и echo добавляют свой тип контекста и удобства; fiber быстр на бумаге, но работает на `fasthttp`, вне экосистемы `net/http`.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-70822)

### 15. Как реализовать rate limiting в виде HTTP-middleware и что должен получить клиент, когда упёрся в лимит?

Держите token bucket на каждого клиента (его даёт `golang.org/x/time/rate`) и проверяйте его в middleware до хендлера. При превышении лимита отвечайте `429 Too Many Requests` с заголовком `Retry-After` и не делайте никакой другой работы.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-70824)

### 16. Какие таймауты должен задавать продакшен-`http.Server` и почему `http.ListenAndServe(":8080", mux)` опасен на публичном порту?

`http.ListenAndServe` создаёт сервер со всеми таймаутами, равными нулю, поэтому клиент, который шлёт заголовки по байту в минуту (Slowloris), держит соединение и горутину вечно. Создайте свой `http.Server` и задайте как минимум `ReadHeaderTimeout`.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71007)

### 17. Как корректно остановить HTTP-сервер на Go по `SIGTERM`, не оборвав запросы, которые сейчас выполняются?

Поймайте сигнал через `signal.NotifyContext`, затем вызовите `srv.Shutdown(ctx)` с новым контекстом с таймаутом: он перестаёт принимать соединения, закрывает простаивающие и ждёт завершения активных запросов. `srv.Close()`, наоборот, рвёт живые соединения, отчего и обрываются текущие запросы.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/how-do-you-shut-down-a-go-http-server-gracefully-on-sigterm-without-dropping/)

### 18. Этот хендлер запускает медленный экспорт в фоне и отвечает `202 Accepted`. Что с ним не так?

```go
func (s *Server) startExport(w http.ResponseWriter, r *http.Request) {
	go func() {
		data, err := s.buildExport(r.Context())
		if err != nil {
			log.Println(err)
			return
		}
		w.Write(data)
	}()
	w.WriteHeader(http.StatusAccepted)
}
```

Горутина переживает запрос: `r.Context()` отменяется, как только хендлер возвращается, поэтому экспорт обычно обрывается с `context canceled`, а писать в `w` после этого момента нельзя. Вдобавок паника внутри горутины роняет весь сервер.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71010)

### 19. Как сервису создавать свой `http.Client` и как задать каждому исходящему запросу собственный дедлайн?

Создайте один `*http.Client` при старте с настроенным `Transport` и переиспользуйте его везде, потому что пул соединений живёт в `Transport`. Дедлайн каждому вызову задавайте через контекст запроса, производный от `r.Context()`, чтобы отключение клиента отменяло и запрос к апстриму.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71012)

### 20. Как стримить Server-Sent Events из хендлера на Go и почему события могут приходить все разом или стрим обрывается по `WriteTimeout`?

Пишите события в формате `text/event-stream` и сбрасывайте каждое через `http.NewResponseController(w).Flush()`. События, приходящие одним куском, застряли в буфере (в буфере `net/http` или прокси), а стрим умирает по `WriteTimeout`, потому что в HTTP/1.x он покрывает весь ответ.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71013)

### 21. Клиент переиспользует один `http.Client`, но когда апстрим часто отвечает `404`, почти каждый вызов открывает новое TCP- и TLS-соединение. Почему?

```go
func fetchUser(ctx context.Context, id string) (*User, error) {
	req, _ := http.NewRequestWithContext(ctx, http.MethodGet, baseURL+"/users/"+id, nil)
	resp, err := client.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("upstream: %s", resp.Status)
	}
	var u User
	return &u, json.NewDecoder(resp.Body).Decode(&u)
}
```

На ветке ошибки функция закрывает тело, не прочитав его. `Transport` возвращает HTTP/1.1-соединение в пул, только если тело прочитано до EOF и закрыто, поэтому каждый ранний `Close` выбрасывает соединение, и следующий вызов подключается заново.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71011)

### 22. Как настроить `http.Transport` на тысячи запросов в секунду к одному апстриму и чем переиспользование соединений в HTTP/1.1 отличается от HTTP/2?

Увеличьте `MaxIdleConnsPerHost`: по умолчанию он равен 2, поэтому при параллельной нагрузке почти каждое соединение после использования закрывается, а не возвращается в пул, и каждый запрос платит за новое TCP- и TLS-рукопожатие. Начните с клона `http.DefaultTransport` и подберите размер пула под устойчивый параллелизм.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71014)

### 23. Как сделать `POST /charges` безопасным для ретраев и какие запросы `http.Transport` в Go повторяет сам?

Отправляйте один `Idempotency-Key` на операцию, общий для всех её повторов, а сервер пусть хранит результат под этим ключом, чтобы повтор возвращал сохранённый ответ, а не списывал деньги снова. Кроме того, `Transport` сам повторяет некоторые запросы, когда соединение из пула умирает.

[Полный ответ →](https://irbisa.com/ru/topic/go-http-services/#q-71015)
