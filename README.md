<picture>
  <source media="(max-width: 640px)" srcset="assets/layers-narrow.svg">
  <img src="assets/layers.svg" width="100%" alt="Alireza Mousavi — One layer down. A thread connects a line of code, a database row and the bytes underneath.">
</picture>

I’m [Alireza Mousavi](https://www.linkedin.com/in/alireza-msv), a backend engineer since 2021.<br>
I build payment systems in **PHP and Laravel** and tools in **Go**.

A teammate and I built a cashback wallet. I wrote the initial design and implemented the job queue.
The tricky part was deciding when to retry a transfer.

**A transfer times out. Did the money move?**

If you mail a registered letter and the receipt never comes back, you check the tracking number.
We save a reference before sending a transfer so a worker can look it up before trying again.

## Who sent `lloGET`?

<a href="https://github.com/alirezaudev/http-server-from-scratch/blob/2ca738d76ca60aca7fc3f5530577c681e8e4b067/app/server.go#L166-L188"><img src="assets/bytes.svg" width="100%" alt="The handler reads he from hello. The unread llo sits in front of the next GET request."></a>

The client sent `hello` as the body of one request and `GET` at the start of the next.
If the handler reads only `he`, the parser can see `lloGET`. My [HTTP/1.1 server][http]
drains up to 256 KiB of unread data. If there’s more, it closes the connection.
[See the boundary test](https://github.com/alirezaudev/http-server-from-scratch/blob/2ca738d76ca60aca7fc3f5530577c681e8e4b067/app/server_test.go#L34-L88).

All three servers here are CodeCrafters projects built with the Go standard library.

## Can both clients get `42`?

<a href="https://github.com/alirezaudev/redis-from-scratch/blob/4bf0ed94516df206a0773004727837bda4e57b37/app/db.go#L1045-L1074"><img src="assets/counter.svg" width="100%" alt="A counter starts at 41. The first INCR returns 42 and the second returns 43."></a>

Two clients send `INCR` for the same key at once. One goroutine owns the keys in my [Redis server][redis].
It finishes the first increment before starting the second, so only one client gets `42`.
Even commands for unrelated keys have to wait their turn.
[See the concurrency test](https://github.com/alirezaudev/redis-from-scratch/blob/4bf0ed94516df206a0773004727837bda4e57b37/app/db_test.go#L11-L47).

## Can two bytes keep a parser busy forever?

<a href="https://github.com/alirezaudev/dns-server-from-scratch/blob/fd3f31779d21a466aff565f63e0e22f46feb20f0/app/question.go#L81-L128"><img src="assets/pointer.svg" width="100%" alt="At offset 12 in a malformed DNS message, the bytes C0 0C point back to offset 12."></a>

A DNS compression pointer tells the parser where to continue reading a name.
`C0 0C` means “go to offset 12.” Put those bytes at offset 12 and the parser goes in circles.
My [DNS server][dns] stops after 20 hops, even if the next hop would have ended the chain.
[See the pointer tests](https://github.com/alirezaudev/dns-server-from-scratch/blob/fd3f31779d21a466aff565f63e0e22f46feb20f0/app/question_test.go#L31-L69).

## <a href="https://github.com/alirezaudev/ttype"><img src="assets/ttype-wordmark.svg" alt="ttype" height="40"></a>

I kept tabbing out to a browser to warm up, so I made a typing test for the terminal.
Try `ttype --mode go` and watch the replay. See how long you paused before that closing brace.

[Install ttype](https://github.com/alirezaudev/ttype#install) · [Source](https://github.com/alirezaudev/ttype)

[![A typing test in ttype with one typo and the results screen](https://raw.githubusercontent.com/alirezaudev/ttype/main/docs/demo.svg)](https://github.com/alirezaudev/ttype)

---

<sub><a href="https://github.com/laravel/framework/pull/62366">Laravel 13</a> · discard stale connection (merged) &nbsp; / &nbsp; <a href="https://github.com/nats-io/nats-server/pull/9089">NATS Server</a> · message retention on shutdown (proposed)</sub>

<sub><a href="https://quera.org/certificate/tbXa2fCE/">Silver medal, Quera Tech Olympics 2024</a> (PHP/Laravel) · <a href="https://github.com/alirezaudev-archive">Older projects</a></sub>

[http]: https://github.com/alirezaudev/http-server-from-scratch/blob/2ca738d76ca60aca7fc3f5530577c681e8e4b067/app/server.go#L166-L188
[redis]: https://github.com/alirezaudev/redis-from-scratch/blob/4bf0ed94516df206a0773004727837bda4e57b37/app/db.go#L100-L110
[dns]: https://github.com/alirezaudev/dns-server-from-scratch/blob/fd3f31779d21a466aff565f63e0e22f46feb20f0/app/question.go#L81-L128
