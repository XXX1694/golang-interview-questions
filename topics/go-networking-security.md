# Networking & Security for Backend interview questions

TCP and the OSI model, DNS, TLS, HTTP/3 and QUIC, load balancers and proxies, WebSockets, CORS, password hashing, OAuth 2.0 and JWT, SSRF, mTLS. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-networking-security/)** · [All Go topics](../README.md#all-topics)

### 1. What are the layers of the OSI and TCP/IP models, and at which layer do IP, TCP, TLS, HTTP and a load balancer work?

OSI has seven layers: physical, data link, network, transport, session, presentation, application. TCP/IP, the model the internet runs on, has four: link, internet, transport, application. IP is layer 3, TCP and UDP layer 4, HTTP layer 7, and a load balancer works at 4 or 7.

[Full answer →](https://irbisa.com/topic/go-networking-security/what-are-the-layers-of-the-osi-and-tcp-ip-models-and-at-which-layer-do-ip-tcp/)

### 2. What happens, step by step, between typing `https://example.com/orders` into a browser and the first byte of the response?

The browser resolves `example.com` through DNS, opens a TCP connection to port 443, runs a TLS handshake and sends `GET /orders` over it. A load balancer or proxy usually terminates TLS and forwards the request to a backend, and the response comes back over the same connection.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74802)

### 3. How does HTTPS differ from HTTP, what does a TLS handshake do, and when would you pick UDP over TCP?

HTTPS is HTTP over TLS: the handshake agrees on a cipher and verifies the server's certificate, then both sides encrypt with a session key, so traffic is private and tamper-evident.

[Full answer →](https://irbisa.com/topic/go-networking-security/how-does-https-differ-from-http-what-does-a-tls-handshake-do/)

### 4. What is CORS, which requests trigger a preflight `OPTIONS`, and why does CORS not protect an API from `curl` or another server?

CORS is how a server tells the browser which other origins may read its responses, and the browser is what enforces it. So it only limits JavaScript from other sites inside a browser: `curl`, a script or another backend ignores CORS and gets the response anyway.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74803)

### 5. How does a WebSocket connection start from an HTTP request, and what must proxies and load balancers in front of a Go service support to keep it open?

The client sends an ordinary `GET` with `Upgrade: websocket` and `Connection: Upgrade`; the server answers `101 Switching Protocols`, and from then on the same TCP connection carries WebSocket frames both ways. Every proxy on the path must pass the upgrade on and let the connection live for hours.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74804)

### 6. How does TCP open a connection with the three-way handshake and close it, and why does a busy client pile up sockets in `TIME_WAIT`?

TCP opens with SYN, SYN-ACK, ACK, one round trip before any data, and closes with a FIN and an ACK in each direction. The side that closes first then holds the socket in `TIME_WAIT` for 60 s on Linux, so a client that opens a new connection per request piles them up.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74805)

### 7. How does DNS resolution work, and why can a Go service keep sending traffic to an old IP for minutes after the record changes?

A recursive resolver walks from the root to the TLD to the domain's authoritative servers, and every answer is cached for its TTL. Go resolves a name only when it dials, so pooled keep-alive connections keep going to the old IP until they close; under steady traffic they never do.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74806)

### 8. How does a TLS client decide that a certificate really belongs to `api.example.com`, and what should you do instead of `InsecureSkipVerify` for a private CA?

It builds a chain from the server's certificate through the intermediates to a root it already trusts, checks each certificate's validity dates, and checks that the hostname is in the leaf's Subject Alternative Names. For a private CA, add that CA to `RootCAs`; never switch verification off.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74807)

### 9. What does HTTP/3 over QUIC change compared with HTTP/2 over TCP (handshake, head-of-line blocking, connection migration), and does a Go API need it?

HTTP/3 runs over QUIC, a transport on UDP with TLS 1.3 built in: one round trip to connect instead of TCP's plus TLS's, streams that do not stall each other when a packet is lost, and connections that survive a change of IP. A Go API behind a load balancer rarely needs to speak it itself.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74808)

### 10. What is the difference between an L4 and an L7 load balancer, and what can each one see and do with a request?

An L4 balancer forwards TCP or UDP connections by IP and port without reading them, so it works for any protocol but balances whole connections. An L7 balancer terminates the connection and parses HTTP, so it can route by host, path or header and balance each request.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74809)

### 11. Forward proxy vs reverse proxy: what is the difference, and how does a Go service behind one get the client's real IP without trusting a spoofed `X-Forwarded-For`?

A forward proxy acts for clients and reaches any server, like a corporate egress proxy; a reverse proxy stands in front of servers, like nginx, an ingress or a load balancer. Behind one, `r.RemoteAddr` is the proxy, so read `X-Forwarded-For` and trust only the entries your own proxies added.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74810)

### 12. How should a Go service store user passwords, why is SHA-256 the wrong tool, and what do `bcrypt` and `argon2id` from `golang.org/x/crypto` do differently?

Store a slow, salted hash, never the password or a fast hash of it. SHA-256 is built for speed, so a leaked table falls to billions of guesses a second on one GPU; bcrypt and argon2id are slow on purpose, salted per password, and argon2id also needs a lot of memory for every guess.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74811)

### 13. JWT or server-side sessions: what are the trade-offs, where should a browser keep the token, and what is IDOR?

A session is a random ID that points to state on the server, so you can revoke it at once; a JWT is a signed token checked without a lookup, so it scales without shared state but stays valid until it expires.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-70823)

### 14. Find the bug: a JWT minted by a test script two years ago still authenticates against production.

```go
var secret = []byte(os.Getenv("JWT_SECRET"))

// userID authenticates every request to the orders API.
func userID(raw string) (string, error) {
	tok, err := jwt.Parse(raw, func(t *jwt.Token) (any, error) {
		return secret, nil
	})
	if err != nil {
		return "", err
	}
	return tok.Claims.GetSubject()
}
```

`golang-jwt` checks `exp` only when the token has one: the claim is optional by default, so the script's token, minted without `exp`, is valid forever. Require it with `jwt.WithExpirationRequired()`, and pin the issuer and the audience too.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74812)

### 15. How does the OAuth 2.0 authorization code flow with PKCE work, and what does OpenID Connect add on top of OAuth?

The app sends the user to the identity provider, which signs them in and redirects back with a one-time code; the backend exchanges the code, plus a PKCE verifier only it knows, for tokens. OAuth grants access to APIs; OpenID Connect adds an ID token, a signed JWT that says who signed in.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74813)

### 16. This function checks a webhook's HMAC signature before the handler trusts the body. Which two security bugs does it have, and how do you fix them?

```go
// The provider sends X-Signature: hex(HMAC-SHA256(secret, body)).
func verifyWebhook(r *http.Request, secret []byte) ([]byte, error) {
	body, err := io.ReadAll(io.LimitReader(r.Body, 1<<20))
	if err != nil {
		return nil, err
	}
	mac := hmac.New(sha256.New, secret)
	mac.Write(body)
	want := hex.EncodeToString(mac.Sum(nil))
	if r.Header.Get("X-Signature") != want {
		return nil, errors.New("bad signature")
	}
	return body, nil
}
```

It compares the signatures with `!=`, which is not constant-time, so timing can leak how much of a forged signature is right; and it signs only the body, so a captured request can be replayed forever. Compare with `hmac.Equal`, and have the sender sign a timestamp that you check.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74814)

### 17. Find the bug: a file download endpoint lets any user read `/etc/passwd` and the service's own config file.

```go
// filesDir is "/srv/app/uploads"; the config lives in /srv/app/config.yaml.
// Registered as mux.HandleFunc("GET /download", download).
func download(w http.ResponseWriter, r *http.Request) {
	name := r.URL.Query().Get("name") // "report.pdf"
	http.ServeFile(w, r, filepath.Join(filesDir, name))
}
```

The name from the query string goes straight into `filepath.Join`, which resolves `..`: `?name=../../../etc/passwd` becomes `/etc/passwd`, and `?name=../config.yaml` the service's config. Open user-supplied names through an `os.Root` (Go 1.24+), which refuses any path that leaves the directory.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74815)

### 18. Your service fetches a user-supplied webhook URL. What is SSRF, and how do you block `169.254.169.254` and internal hosts, including through DNS rebinding?

Server-side request forgery (SSRF) makes your server send requests the attacker cannot send directly: to the cloud metadata service, `localhost` admin ports or internal APIs. Check the IP at connect time in `net.Dialer.Control`, not the URL beforehand, so rebinding and redirects cannot slip past.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74816)

### 19. How does mutual TLS between two Go services work, and which `tls.Config` fields must each side set so that neither talks to an impostor?

In mTLS the server also asks for a certificate, and each side verifies the other's chain against a private CA: the server sets `ClientAuth: tls.RequireAndVerifyClientCert` and `ClientCAs`, the client `RootCAs`, its own `Certificates` and `ServerName`. Then each checks which identity it got.

[Full answer →](https://irbisa.com/topic/go-networking-security/#q-74817)
