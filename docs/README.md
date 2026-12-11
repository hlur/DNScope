# DNScope Beta

Look up DNS records on Windows and get an explanation from Gemini.

## Setup

Use Windows with PowerShell, Python 3.11 or later, and an internet connection. To enable Gemini, create a `.env` file next to `main.py` containing `GEMINI_API_KEY=your_api_key_here`. Replace the placeholder with your own key. [Google AI Studio](https://aistudio.google.com/apikey)

The `.env` file, virtual environment, and any older reports are excluded from Git. When AI is enabled, DNScope sends the domain and DNS results to Gemini for an explanation.

## Run DNScope

Open [main.py](../main.py) with Python, or run this command from the project folder in Command Prompt.

```bat
py main.py
```

On first launch, DNScope creates `.venv` and installs the packages in [requirements.txt](requirements.txt). When started from Command Prompt with Windows Terminal available, DNScope opens a new tab and closes the original Command Prompt once the new session is ready. If other processes share the original console, it stays open.

Choose `1` for US English (`en-US`), `2` for Brazilian Portuguese (`pt-BR`), or `3` for Spanish as used in Spain (`es-ES`). Press Enter to use English. This choice controls both the interface and Gemini explanations. Then choose whether to use Gemini and enter a domain or link.

The menu groups options under **DNS records** and **Modes**. Enter a number or an option name. Use `8` to toggle AI for the current session.

Choose **Summary** to look up `A`, `AAAA`, `MX`, `TXT`, and `CNAME` in one table with a single Gemini explanation. Choose **Quick** to look up an individual record type or the full summary without Gemini. Quick mode works without an API key.

After viewing a result, choose `1` to look up another record for the same domain, `2` to enter another domain, or `0` to exit.

## Record types

| Type | Meaning | Example value | Domain to try |
| --- | --- | --- | --- |
| `A` | IPv4 address. | `192.0.2.10` | `example.org` |
| `AAAA` | IPv6 address. | `2001:db8::10` | `example.net` |
| `MX` | Mail server. A lower number indicates higher priority. | `1 clone.registro.br` | `registro.br` |
| `TXT` | Text used for purposes such as domain verification and email policies like SPF. | `"v=spf1 -all"` | `example.com` |
| `CNAME` | The canonical domain name that an alias points to. | `ipv6.l.google.com` | `ipv6.google.com` |

## Domain endings

You can enter names ending in `.com`, `.cn`, `.de`, `.net`, `.org`, `.xyz`, `.uk`, `.co.uk`, `.top`, `.ru`, `.br`, `.com.br`, `.nl`, `.info`, `.fr`, `.shop`, `.online`, `.it`, `.eu`, `.au`, `.com.au`, `.ca`, `.store`, `.app`, `.io`, `.ai`, `.dev`, `.tech`, `.bv`, `.sj`, `.aq`, `.pn`, `.tf`, `.hm`, `.gs`, `.google`, `.apple`, `.netflix`, `.amazon`, `.microsoft`, `.bradesco`, `.itau`, `.vivo`, `.globo`, `.pru`, `.aramco`, `.dnp`, `.mtr`, and `.williamhill`. Enter the full name, such as `registro.br`. Results depend on the DNS records for that name.

The `.arpa` domain serves DNS infrastructure. `.example`, `.test`, `.invalid`, `.localhost`, and `.onion` are reserved for special use. Tor services use `.onion` outside the public DNS queried by DNScope. `.blanco`, `.bananarepublic`, `.ceb`, `.spreadbetting`, and `.onyourside` were absent from the public DNS root when checked. [IANA DNS root](https://data.iana.org/TLD/tlds-alpha-by-domain.txt) · [IANA special-use domain names](https://www.iana.org/assignments/special-use-domain-names) · [RFC 7686](https://www.rfc-editor.org/rfc/rfc7686.html)
