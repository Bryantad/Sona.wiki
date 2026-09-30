# HTTP

HTTP communicates with network services. This is a Python compatibility contract; Native HTTP remains unavailable.

[Home](Home) · [Learning Path](Learning-Path) · [Release Status](What-Is-New-in-0.16.0)

Source: [docs/reference/stdlib/http.md](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/docs/reference/stdlib/http.md). Pinned to the actual 0.16.0 candidate source.

# HTTP (`http`)

Python-compatible execution provides bounded `get`, `post`, `put`, `patch`,
and `delete` operations. Options include `timeout`, `headers`, one of `body` or
`json`, `follow_redirects`, and `max_body_bytes`. Defaults are 10 seconds,
redirects enabled, and 10 MiB.

```sona
import http;

let response = http.get(
    "https://example.com/api",
    {timeout: 10, headers: {"Accept": "application/json"}}
);

if response.ok {
    print(response.body);
}
```

A response contains `status`, `ok`, UTF-8 `body`, lower-cased `headers`, and
the final `url`. An HTTP status outside 200-299 is still a response. Invalid
requests, timeouts, transports, body limits, and capability denials use
`SONA-HTTP-001` through `SONA-HTTP-005`. Diagnostic URLs omit credentials and
queries.

Native Core 0.16.0 can import `http`, but every request returns the stable
`SONA-HTTP-005` unavailable diagnostic. `--allow-network` grants policy only;
it does not claim a native transport implementation.
