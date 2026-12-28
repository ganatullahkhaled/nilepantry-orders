# NilePantry Orders — Sprint 1: Networks & Web

**Live order-status page:** https://ganatullahkhaled.github.io/nilepantry-orders/web/order-status/

NilePantry is an online grocery store serving Cairo and Giza from four dark stores (Nasr City, Maadi, Dokki and 6th of October City). This repository is Sprint 1 of the new order platform: understanding how a customer's phone reaches our services (DNS, TCP, TLS, HTTP), testing a REST API, and building an accessible order-status page. There is no backend yet, so the public test API [JSONPlaceholder](https://jsonplaceholder.typicode.com) stands in for our API (`/users` = customers, `/todos` = delivery tasks).

## What's in this repository

| Folder | Contents |
|---|---|
| `web/order-status/` | The static order-status page: `index.html` (semantic HTML5) and `styles.css` (mobile-first, responsive, no CSS framework). Shows order NP-MAA-29874 with its 5 progress steps, items table, delivery details and a help form. |
| `network/` | `landscape-diagram.jpeg` — the network landscape diagram: the path from a customer's phone to the order service, with protocols, ports and where TLS starts and ends. |
| `network/curl/` | Saved `nslookup` and `curl` outputs (files 01–07): DNS lookup, request timing, GET, HEAD, POST, a 404, and plain HTTP. |
| `network/wireshark/` | Wireshark packet captures (`https-to-api.pcapng`, `plain-http.pcapng`) and annotated screenshots of the DNS, TCP handshake, TLS Client Hello and readable HTTP request. |
| `postman/` | The exported Postman collection `nilepantry-api-exploration.postman_collection.json` (v2.1): 9 requests against JSONPlaceholder using a `baseUrl` collection variable, each with tests. |
| `docs/` | `landscape_report.pdf` — the landscape report: diagram walk-through, DNS and timing, curl and Wireshark analysis, Postman results and REST table, proposed order API endpoints, and page accessibility checks. |

## How to run / view

- **Order-status page:** open the live link at the top, or open `web/order-status/index.html` in any browser. No build step and no JavaScript.
- **Postman collection:** import `postman/nilepantry-api-exploration.postman_collection.json` into Postman and run it with the Collection Runner. The `baseUrl` variable points to `https://jsonplaceholder.typicode.com`.
- **Captures:** open the `.pcapng` files in `network/wireshark/` with Wireshark.

## AI help

AI assistance was used to explain concepts and review work during this sprint, as allowed by the brief.
