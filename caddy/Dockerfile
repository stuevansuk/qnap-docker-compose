# Caddy plus the DNSimple plugin, needed for the wildcard certificate.
FROM caddy:2-builder AS builder
RUN xcaddy build --with github.com/caddy-dns/dnsimple

FROM caddy:2
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
