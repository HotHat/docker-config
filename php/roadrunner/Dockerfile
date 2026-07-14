FROM ghcr.io/roadrunner-server/roadrunner:2024.2.0 AS roadrunner
FROM php:8.3-cli

COPY --from=roadrunner /usr/bin/rr /usr/local/bin/rr

# Install and configure your application
# ...

# CMD rr serve -c .rr.yaml