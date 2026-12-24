# Standard Library in Practice interview questions

io and bufio, encoding/json, time, strconv, regexp, embed. Middle · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-stdlib/)** · [All Go topics](../README.md#all-topics)

### 1. Which struct fields does `encoding/json` encode, and what can a `json:"..."` tag change about them?

`encoding/json` only sees **exported fields**: the ones whose name starts with a capital letter. A struct whose fields are all lowercase marshals to `{}` with a `nil` error.

[Full answer →](https://irbisa.com/topic/go-stdlib/which-struct-fields-does-encoding-json-encode/)

### 2. How do you read a file in Go (`os.ReadFile`, `os.Open` with `bufio`, or `io.Copy`), and when do you pick each?

`os.ReadFile` loads a whole file into memory in one call and suits small files such as configs. For anything large or unbounded, `os.Open` the file and stream it as an `io.Reader`: line by line with `bufio.Scanner`, or in chunks with `io.Copy`.

[Full answer →](https://irbisa.com/topic/go-stdlib/how-do-you-read-a-file-in-go-os-readfile-os-open-with-bufio-or-io-copy/)

### 3. What does a `bufio.Writer` do with the bytes you write into it, and why must you call `Flush` before closing the file?

`bufio.Writer` keeps your output in an in-memory buffer (4 KB by default) and writes to the underlying file only when the buffer fills or when you call **`Flush`**.

[Full answer →](https://irbisa.com/topic/go-stdlib/what-does-a-bufio-writer-do-with-the-bytes-you-write-into-it/)

### 4. What does this print, and what is the right way to turn a number into a string and back?

```go
func main() {
	n := 65
	a := string(n)
	b := strconv.Itoa(n)
	c, err := strconv.Atoi("65 ")
	fmt.Printf("%q %q %d %v\n", a, b, c, err)
}
```

It prints `"A" "65" 0 strconv.Atoi: parsing "65 ": invalid syntax`. `string(n)` treats an integer as a Unicode code point, not as a number to format; `strconv.Itoa` and `strconv.Atoi` are the conversions you want, and `Atoi` rejects the trailing space.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70618)

### 5. Why does Go format dates with the layout `2006-01-02 15:04:05` instead of `YYYY-MM-DD`?

A Go layout is **an example of one reference time**, `Mon Jan 2 15:04:05 MST 2006`, written the way you want the output to look. Anything that is not part of that timestamp is copied through literally, so `YYYY-MM-DD` formats as itself.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70802)

### 6. What does `//go:embed` do, which variable types can it fill, and why does it fix a file path that works from the project directory but fails on the server?

`//go:embed` copies files from the package directory into the binary at build time: into a `string`, a `[]byte` or an `embed.FS`. Code then reads them from memory, so the working directory of the process stops mattering.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70804)

### 7. When do you use `crypto/rand` instead of `math/rand`, and what changed with `math/rand/v2` and seeding?

`crypto/rand` is for anything an attacker must not guess: tokens, session ids, keys, reset links. `math/rand/v2` is a fast, non-cryptographic generator for jitter, sampling, shuffling and simulations.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70619)

### 8. How would you gzip, hash and count a file while uploading it (in one pass, without holding it in memory) using only the standard library?

Every streaming type in the standard library speaks the same two one-method interfaces, **`io.Reader` and `io.Writer`**, so compression, hashing and counting are wrappers you stack on each other, and `io.Copy` drives the whole chain.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70805)

### 9. What is the difference between `bufio.Scanner` and `bufio.Reader`, and why does a Scanner stop on some files with `token too long`?

`bufio.Scanner` is a convenient tokenizer (a line or a word per `Scan()`), but it refuses any token over **64 KB** (`bufio.MaxScanTokenSize`). `bufio.Reader` is a plain buffered reader with no such cap: you call `ReadString('\n')` or `ReadBytes` yourself.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70807)

### 10. What does `omitempty` treat as empty, and why is a zero `time.Time` still encoded?

`omitempty` skips only `false`, `0`, `""`, nil pointers and interfaces, and zero-length slices, maps and arrays; a struct is never empty to it, so a zero `time.Time` goes out as `"0001-01-01T00:00:00Z"`. `omitzero` (Go 1.24) skips a field holding its type's zero value.

[Full answer →](https://irbisa.com/topic/go-stdlib/what-does-omitempty-treat-as-empty/)

### 11. A webhook relay decodes payloads into `map[string]any` and re-encodes them. What does this print, and why do large ids come out changed?

```go
const raw = `{"order_id":12345678901234567}`

func main() {
	var m map[string]any
	json.Unmarshal([]byte(raw), &m)
	fmt.Printf("%T\n", m["order_id"])

	out, _ := json.Marshal(m)
	fmt.Println(string(out))
}
```

It prints `float64`, then `{"order_id":12345678901234568}` (one off). Decoding into `any` turns every JSON number into a `float64`, which holds integers exactly only up to 2^53, so the id was rounded on the way in and the rounded value was written back out.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70809)

### 12. Config key `max_conns` became `maxConnections` and the service booted silently with a zero pool. Which `encoding/json` rules allowed it, and how do you make it fail?

Unknown keys are **silently discarded**, so the renamed key vanished and `MaxConns` kept its zero value; known keys are also matched **case-insensitively**, which hides other typos.

[Full answer →](https://irbisa.com/topic/go-stdlib/config-key-max-conns-became-maxconnections-and-the-service-booted-silently/)

### 13. Find the bug: some orders get a coupon the customer never entered.

```go
type Order struct {
	ID     string `json:"id"`
	Coupon string `json:"coupon"`
}

func parseOrders(lines [][]byte) ([]Order, error) {
	var out []Order
	var o Order
	for _, line := range lines {
		if err := json.Unmarshal(line, &o); err != nil {
			return nil, err
		}
		out = append(out, o)
	}
	return out, nil
}
```

`o` is declared once, outside the loop, and `json.Unmarshal` sets only the fields present in the input. A line without `coupon` keeps the previous order's `Coupon`, so that order is billed with someone else's discount.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70624)

### 14. This `MarshalJSON` should encode `Event.At` as a plain date. Why does the first call crash the whole process, and what is the fix?

```go
type Event struct {
	Name string    `json:"name"`
	At   time.Time `json:"at"`
}

func (e Event) MarshalJSON() ([]byte, error) {
	type payload = Event // "a copy of Event without the method"
	return json.Marshal(struct {
		payload
		At string `json:"at"`
	}{payload(e), e.At.Format(time.DateOnly)})
}
```

`json.Marshal` checks whether a type implements `json.Marshaler` **before** it looks at fields. `type payload = Event` is an alias (the same type with the same methods), and embedding it promotes `MarshalJSON` onto the anonymous struct, so the inner `json.Marshal` calls this method again, forever.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70813)

### 15. What does the experimental `encoding/json/v2` from Go 1.25 change compared with `encoding/json`, and when do teams still pick `easyjson` or `sonic`?

`encoding/json/v2` arrived in Go 1.25 as an experiment behind `GOEXPERIMENT=jsonv2`: a rewrite with strict defaults and fast decoding. `easyjson` and `sonic` are chosen when a profile shows JSON eating CPU on a hot path.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70620)

### 16. What is reflection in Go, where does the standard library rely on it, and what does it cost you?

Package `reflect` lets code inspect and change values whose type is known only at run time: their kind, fields, struct tags and methods. `encoding/json`, `fmt`, `text/template` and `database/sql` scanning are built on it, which is how they handle your types without generated code.

[Full answer →](https://irbisa.com/topic/go-stdlib/what-is-reflection-in-go-where-does-the-standard-library-rely-on-it/)

### 17. Why is Go's `regexp` guaranteed to run in linear time, and what can it not do?

Go's `regexp` implements RE2: it matches with automata instead of backtracking, so time is linear in the input and no pattern or string can trigger catastrophic backtracking (ReDoS). The price is no backreferences and no lookahead or lookbehind.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70811)

### 18. How do you load configuration in a Go service with only the standard library (defaults, environment variables, flags), and where does validation belong?

Start from a struct of defaults, let environment variables override them and command-line flags override both, then validate the finished struct once at start-up and refuse to boot if anything is wrong. `os.LookupEnv` and `flag` cover this without a framework.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70622)

### 19. How do you write a TCP server with `net.Listen` and `Accept`, and what must you add for deadlines and graceful shutdown?

`net.Listen("tcp", addr)` returns a listener; a loop calls `Accept` and hands each `net.Conn` to its own goroutine. For production you add deadlines so a silent client cannot hold a goroutine forever, and a shutdown that closes the listener, wakes idle handlers and waits for them.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70623)

### 20. NTP steps the clock back 400 ms: `time.Since(start)` stays right, `end.UnixNano() - start.UnixNano()` goes negative. What does `time.Time` carry that explains it?

A `time.Time` from `time.Now()` carries **two clocks**: a wall-clock reading and a monotonic one. `Sub`, `Since` and `Until` use the monotonic reading whenever both values have it, and that clock only moves forward.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70814)

### 21. How do you ingest a 40 GB NDJSON file whose `data` shape depends on each line's `type`, in constant memory and decoding each line into Go values once?

One `json.Decoder` over the reader decodes **one value at a time in constant memory**, and a `json.RawMessage` field parks the `data` bytes undecoded until `type` says which struct they belong in, so each line is decoded into Go values once.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70816)

### 22. What can `unsafe.Pointer` do that ordinary Go cannot, and why is a zero-copy `[]byte`-to-`string` conversion with `unsafe.String` a bug if the bytes change?

`unsafe.Pointer` converts to and from any pointer type and `uintptr`, letting code reinterpret memory and do pointer arithmetic outside the type system. `unsafe.String` makes a string over a slice's bytes without a copy, so when those bytes change, a supposedly immutable string changes with them.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70626)

### 23. Find the bug: `checksum` of a `gzip.Reader` usually does not match `sha256sum` of the unpacked file, yet it returns no error.

```go
// called as: zr, _ := gzip.NewReader(f); sum, err := checksum(zr)
func checksum(r io.Reader) ([]byte, error) {
	h := sha256.New()
	buf := make([]byte, 32*1024)
	for {
		n, err := r.Read(buf)
		if err == io.EOF {
			break
		}
		if err != nil {
			return nil, err
		}
		h.Write(buf[:n])
	}
	return h.Sum(nil), nil
}
```

The loop checks `err` before it uses `n`. `gzip.Reader` returns the last chunk of data together with `io.EOF`, so the loop breaks and drops those bytes, hashing a truncated stream without reporting an error.

[Full answer →](https://irbisa.com/topic/go-stdlib/#q-70625)
