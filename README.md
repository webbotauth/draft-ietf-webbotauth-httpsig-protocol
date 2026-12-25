<!-- regenerate: off (set to off if you edit this file) -->

# HTTP Message Signatures for automated traffic

This is the working area for the IETF [WEBBOTAUTH Working Group](https://datatracker.ietf.org/group/webbotauth/documents/) Internet-Draft, "HTTP Message Signatures for automated traffic".

* [Editor's Copy](https://webbotauth.github.io/draft-ietf-webbotauth-httpsig-protocol/#go.draft-ietf-webbotauth-httpsig-protocol.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol)
* [Working Group Draft](https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol)
* [Compare Editor's Copy to Working Group Draft](https://webbotauth.github.io/draft-ietf-webbotauth-httpsig-protocol/#go.draft-ietf-webbotauth-httpsig-protocol.diff)

## Implementations

Updated: December 2026.

A public demonstration server is deployed at <https://http-message-signatures-example.research.cloudflare.com/>. It supports both Ed25519 (using the example key from [RFC 9421 Appendix B.1.4](https://www.rfc-editor.org/rfc/rfc9421#appendix-B.1.4)) and ML-DSA-44 (using the example key from [RFC 9881 Appendix C.1.1](https://www.rfc-editor.org/rfc/rfc9881#appendix-C.1.1)).

To add or update an implementation, open a pull request editing this file.

### Clients

| Implementation | Language | Draft | Status |
| --- | --- | --- | --- |
| [Cloudflare Rust crate & binaries](https://github.com/cloudflare/web-bot-auth/tree/main/crates/web-bot-auth) | Rust | `draft-ietf-webbotauth-httpsig-protocol-01` | Passing |
| [Linzer](https://github.com/nomadium/linzer) | Ruby | `draft-ietf-webbotauth-httpsig-protocol-01` | Passing |
| [Cloudflare TypeScript](https://github.com/cloudflare/web-bot-auth/tree/main/packages) | TypeScript | `draft-ietf-webbotauth-httpsig-protocol-01` | Passing |
| [Chrome MV3](https://github.com/cloudflare/web-bot-auth/tree/main/examples/browser-extension) | TypeScript | `draft-meunier-webbotauth-httpsig-protocol-00` | Broken |
| [Guzzle middleware](https://github.com/olipayne/guzzle-web-bot-auth-middleware) | PHP | `draft-meunier-webbotauth-httpsig-protocol-02` | Outdated |
| [Bot-Authentication](https://github.com/cyberstormdotmu/bot-authentication) | Python | `draft-meunier-web-bot-auth-architecture-03` | Outdated |
| [HTTPie plugin](https://github.com/cloudflare/web-bot-auth/tree/main/examples/httpie-web-bot-auth) | Python | `draft-meunier-web-bot-auth-architecture-03` | Outdated |
| [Web scrapers (scrapy/crawl4ai)](https://github.com/cyberstormdotmu/bot-authentication) | Python | `draft-meunier-web-bot-auth-architecture-03` | Outdated |
| [HUMAN Verified AI Agents](https://github.com/HumanSecurity/human-verified-ai-agent) | Python | `draft-meunier-web-bot-auth-architecture-03` | Outdated |
| [Python script](https://zenn.dev/oymk/articles/944069e5eddc27) | Python | `draft-meunier-web-bot-auth-architecture-03` | Outdated |
| [Puppeteer script](https://github.com/stytchauth/web-bot-auth-example) | JavaScript | `draft-meunier-web-bot-auth-architecture-03` | Outdated |

### Servers

| Implementation | Language | Draft | Status |
| --- | --- | --- | --- |
| [Cloudflare TypeScript](https://github.com/cloudflare/web-bot-auth/tree/main/packages) | TypeScript | `draft-ietf-webbotauth-httpsig-protocol-01` | Passing |
| [Storeware](https://storeware.ai/docs/agents/web-bot-auth) | TypeScript | `draft-ietf-webbotauth-httpsig-protocol-01` | Passing |
| [Agent Verifier](https://packet.guru/agents/reference) | TypeScript | `draft-ietf-webbotauth-httpsig-protocol-01` | Partial |
| [Caddy plugin](https://github.com/cloudflare/web-bot-auth/tree/main/examples/caddy-plugin) | Go | `draft-meunier-web-bot-auth-architecture-03` | Partial |
| [Apache module](https://github.com/garyillyes/web-bot-auth-apache) | C | `draft-meunier-web-bot-auth-architecture-03` | Broken |

### Test Vectors

See [Appendix E (Test Vectors)](https://webbotauth.github.io/draft-ietf-webbotauth-httpsig-protocol/draft-ietf-webbotauth-httpsig-protocol.html#test-vectors) of the draft.


## Contributing

See the
[guidelines for contributions](https://github.com/webbotauth/draft-ietf-webbotauth-httpsig-protocol/blob/main/CONTRIBUTING.md).

The contributing file also has tips on how to make contributions, if you
don't already know how to do that.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).
