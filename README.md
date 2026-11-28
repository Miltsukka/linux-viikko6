# Linux Administration – Weekly Assignment 6

Docker, SearXNG, Nginx reverse proxy, DNS and HTTPS on the same CSC Pouta Linux server.

## Submission links

- [Week 6 screenshot page](http://128.214.254.249/viikko6/)
- [SearXNG search engine](http://128.214.254.249/salainenhakukone/)
- [Dynamic DNS – HTTP](http://srv002.dyn.oulu.net/)
- [Dynamic DNS – HTTPS](https://srv002.dyn.oulu.net/)
- [CSC virtual host – HTTP](http://fip-128-214-254-249.kaj.poutavm.fi/)

## Task A – Docker and reverse proxy

The deployment uses the `searxng/searxng:latest` image with a Docker port mapping from `127.0.0.1:8080` to container port 8080. The intended restart policy is `unless-stopped`. Nginx serves `/salainenhakukone/` through the reverse proxy, without exposing the application port directly.

### Docker ps

![Docker ps screenshot](docker-ps.png)

### Docker stats

![Docker stats screenshot](docker-stats.png)

Both screenshots are also published under `/viikko6/` on the server.

## Task B – DNS and virtual hosts

Both `srv002.dyn.oulu.net` and `fip-128-214-254-249.kaj.poutavm.fi` resolved to `128.214.254.249` in the recorded DNS checks. The supplied Let's Encrypt wildcard certificate matches `srv002.dyn.oulu.net` and is valid from 25 November 2026 until 23 February 2027 (UTC).

The planned Nginx virtual hosts use separate document roots:

| Host | Protocol | Document root |
| --- | --- | --- |
| srv002.dyn.oulu.net | HTTP and HTTPS | `/var/www/viikko6-https` |
| fip-128-214-254-249.kaj.poutavm.fi | HTTP | `/var/www/viikko6-http` |

The original default virtual host is retained for earlier assignments, screenshot evidence and the reverse proxy. No DNS passwords or TLS private keys are included in this repository.

## Final verification

Check the public search engine with a real search, both DNS names, the HTTPS certificate in the browser, the two different HTML pages, the Week 6 screenshot page and the earlier Week 4 page. Service persistence can be checked with `systemctl is-enabled nginx docker` and `docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' searxng`.
