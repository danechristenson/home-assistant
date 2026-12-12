# lk-jwt-service: lets Matrix users into LiveKit calls (static binary)
# Stays on 0.10.x: 0.11+ checks room membership through the homeserver (MSC4502,
# plus MSC4512 for the new token path), which Continuwuity doesn't support yet, so
# every call would fail. Don't merge a 0.11+ major-update pull request until it does
# (continuwuity#1911, #2091; declined in #16).
FROM ghcr.io/element-hq/lk-jwt-service:0.10.1 AS jwt

FROM livekit/livekit-server:v1.14.0
COPY --from=jwt /lk-jwt-service /usr/local/bin/lk-jwt-service

COPY run.sh /run.sh
RUN chmod +x /run.sh
ENTRYPOINT ["/run.sh"]
