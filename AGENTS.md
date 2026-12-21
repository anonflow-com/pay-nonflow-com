# AGENTS.md — anonflow-com/pay-nonflow-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-nonflow-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/nonflow.com/pay-nonflow-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
