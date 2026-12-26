# APIs and Datasets

The following APIs and datasets are available for consumption
by AllStarLink users and applications.

## Node Lookup Information

This information is needed for app\_rpt and other clients
to connect to all the nodes in the AllStarLink mesh network.

The **preferred** way to do lookups of node connection information
(i.e., IP address, port) is to use DNS. This is the most efficient
way for both your node's data consumption as well as being friendly
to the AllStarLink project's budget. New nodes and node
connection information changes are generally propagated to DNS
within 60 seconds of registration. More information on using
DNS can be found at [DNS Servers](../adv-topics/dns-servers.md).

!!! danger "asnodes.org"
    Please note that the `asnodes.org` domain is not related to,
    maintained by, or supported by the AllStarLink project. All
    users should use the `nodes.allstarlink.org` domain.

The following URLs can be used to retrieve a text file containing
the current directory in the "extnodes" legacy format. Files are
served from a Cloudflare CDN Cache and are only updated on
the listed "Cache Time" interval.

| URL | Cache Time | Notes |
| - | - | - |
| https://snodes.allstarlink.org/gennodes.php | 5m / 300s | |
| https://snodes.allstarlink.org/diffnodes.php | 5m / 300s | Identical to `gennodes.php` and retained for backwards compatibility. Use `gennodes.php` for new implementations. |

Do not retrieve these APIs more than once every ${CACHE TIME} per listed
URL.

!!! note "The `?hash=` Parameter"
    Previously, the `diffnodes.php` endpoint had a "differential" parameter
    `?hash=` that would download a diff/patch version that could be merged
    with a "full" version using the `patch(1)` too. This parameter has been retired
    to reduce server load and bandwidth consumption and will be completely ignored.
    Nodes concerned about bandwidth utilization downloading the node database
    should use DNS lookups or retrieve the data file no more than once every
    ${CACHE TIME} seconds as listed above.

## Node Description Directory
This information is the node description information, informally
called the "Allmon Database" or "Allmon DB". Files are
served from a Cloudflare CDN Cache and are only updated on
the listed "Cache Time" interval.

| URL | Cache Time | Notes |
| - | - | - |
| https://allmondb.allstarlink.org/allmondb.php | 15m / 900s | |

Do not retrieve these APIs more than once every ${CACHE TIME} per listed
URL.

## AllStarLink API

The AllStarLink API at `https://api.allstarlink.org` serves node statistics,
App Authentication, node registration and the Telephone Portal. Every endpoint,
with its parameters, responses and errors, is documented in the API reference:

* **API reference:** [https://api.allstarlink.org/schema/swagger](https://api.allstarlink.org/schema/swagger)
* **OpenAPI description** (for generating clients): [https://api.allstarlink.org/schema/openapi.json](https://api.allstarlink.org/schema/openapi.json)

The reference lists only the endpoints that are enabled in production, and
explains how the API is versioned and how it reports errors.

### Rate Limits

Every limit below applies to each client IP address, or to each node or
`client-id` where the table says so. Except for the first row, all the API
servers share one count, so sending requests to different servers does not
raise the limit. Applications
and nodes behind the same NAT address share that address's limits.

| Endpoints | Limit | Counted Per |
| - | - | - |
| All requests | 30 requests / second (bursts up to 60) and 20 open connections | IP, on each server |
| `GET /v1/stats/{node}`, `GET /v1/stats/callsign/{callsign}`, `GET /v1/stats/versions`, `GET /v1/stats/mapData`, `GET /v1/stats/keyed`, `GET /v1/stats/keyed/html`, `POST /v1/stats/nodeList`, `GET /v1/stats/{node}/graph`, `GET /v1/stats/{node}/networkMap`, `GET /v1/stats/networkMap`, `GET /v1/stats/getstatus` | 30 requests / minute, one count for all of these endpoints together | IP |
| `GET /v1/stats`, `GET /v1/stats/summary`, `GET /v1/stats/graph` (whole-network downloads) | 2 requests / minute, one count for all three together | IP |
| `POST /v1/stats/multi-nodes` | 3,600 requests / hour | IP |
| Stats reports sent by app\_rpt (`GET /v1/stats/uhandler`, `POST /v1/stats/{node}`) | 60 full reports / 5 minutes, plus 60 keyed-state (keyup) reports / 5 minutes | Node |
| `POST /v1/appauth/request` | 1 request / second | `client-id` |
| `POST /v1/appauth/request` | 10 requests / second | IP |
| `GET /v1/appauth/validate` | 10 requests / second | IP |
| `POST /v1/appauth/request` and `GET /v1/appauth/validate` together | 20 requests / second | IP |
| `POST /v1/register` | 3,600 requests / hour | IP |
| `GET /v1/phone/nodes/{node}` | 60 requests / minute (the Telephone Portal is exempt) | IP |

A request over a limit gets HTTP `429`. For the per-minute and per-hour
limits, the `Retry-After` header gives the number of seconds until the count
resets; wait at least that long before trying again.

* **App Authentication:** a request over a limit gets `429` with the usual
  denial body and no `Retry-After` header. A client that stays over any App
  Authentication limit for 20 seconds is blocked (its `client-id` or IP) for
  5 minutes. See
  [ASL002](https://github.com/AllStarLink/Standards/blob/main/ASL002-App_Authentication.md).
* **Stats reports:** a node over its limit gets `429 Request too soon`. The
  keyed-state limit allows about 20 key-downs of at least 15 seconds each per
  5 minutes; quick-keying is not supported.
* **Repeated 429s:** an IP address that gets 30 `429` responses within 60
  seconds is blocked by the server's firewall for 10 minutes.
* **User-Agent:** the stats endpoints refuse some User-Agents with `403`,
  including `dart:io`, the default for Dart and Flutter apps, and some web
  crawlers. Send a User-Agent that names your application.

## Authentication APIs

These APIs let applications and services authenticate to nodes.

### AppAuth

AllStarLink AppAuth is the supported, modern way to connect a node-less application to a AllStarLinkNode. The system, including all implementation details, is documented at [ASL002 - App Authentication](https://github.com/AllStarLink/Standards/blob/main/ASL002-App_Authentication.md). Its endpoints are part of the [AllStarLink API](#allstarlink-api) and are documented in the [API reference](https://api.allstarlink.org/schema/swagger).

### WebTransceiver

!!! warning
    This system is deprecated and scheduled for removal on 2027-12-07

The original Web Transceiver (WT) was a browser-based Java applet that one could use from the AllStarLink website to call nodes directly. That feature itself has been long gone since browsers no longer support Java Applets. However, the background technology still exists and has been leveraged for other applications.

This method is deprecated and will be removed according to the following schedule:

| Date | What Happens |
| - | - |
| **December 5, 2026** | The one-year transition period begins. |
| **June 3, 2027** | Apps still using the old WebTransceiver login stop working. |
| **December 6, 2027** | Nodes that have not been updated can no longer accept connections from apps. |


### Simple Node Auth

!!! warning
    This system is deprecated and scheduled for removal on 2027-12-07

This API is for authenticating infrastructure clients such as node audio
test sites using the Node number and node password. This API is not "open"
in that arrangement to use them must be made with the AllStarLink
Infrastructure Administrators. Contact N8EI or WA8WCO
on [The ASL Community](https://community.allstarlink.org).

**URL:** https://allstarlink.org/api/simple-node-auth.php

**HTTP Method:** POST

**Input:**

```json
    {
        'api':'API_PASSWORD ,       <--- provided by ASL Infra Admins
        'node':'NODE_NUMBER' ,
        'passwd' : 'NODE_PASSWORD',
        'cookie' : 'COOKIE'         <--- any string desired by the app
    }
```

**Output:**

```json
      {
           'status' : "OK" | "ERR"
           'auth' : "1" | "0" ,    <---- 1 = Success, 0 = Failure
           'cookie' : 'COOKIE'     <---- As provided by input or empty string
           'msg' : 'MESSAGE'       <--- If status = Error, has the error, otherwise blank
      }
```
