# OCI deployment

Use sibling directories `~/mjw-service`, `~/atf-service`, and `~/shared-ingress-oci`. Get the latest app and Compose files before stopping the stacks. The app Compose files and shared Caddy must all use the fixed external bridge `oci_ingress`. Keep the ATF and MJW settings in `$HOME/.env`. Both ATF DNS records point to MJW's existing public IP.

## 1. Stop the old app stacks

Run on the app VM in one shell. Keep PostgreSQL running on the DB VM. Shared Caddy creates its own TLS and config volumes on first start. Preserve MJW’s old volumes for rollback.

```sh
export MJW_PROJECT="$(docker inspect -f '{{index .Config.Labels "com.docker.compose.project"}}' mjw_caddy_container)"

for container in mjw_caddy_container atf_caddy_container mjw_app_container mjw_service_container atf_app_container atf_service_container; do
  if [ "$(docker inspect -f '{{.State.Running}}' "$container" 2>/dev/null)" = true ]; then
    docker stop "$container" || break
  fi
done
docker ps
docker network inspect oci_ingress >/dev/null 2>&1 || docker network create --driver bridge oci_ingress
```

## 2. Start MJW, ATF, then Caddy

Run each block only after the preceding check succeeds.

```sh
cd ~/mjw-service
docker-compose -p "$MJW_PROJECT" --env-file "$HOME/.env" -f docker-compose-oci-apps.yml up -d --no-build --wait
curl -fsS http://127.0.0.1:8080/actuator/health
```

```sh
cd ~/atf-service
docker-compose --env-file "$HOME/.env" -f docker-compose-oci-apps.yml build atf_service
docker-compose --env-file "$HOME/.env" -f docker-compose-oci-apps.yml build atf_app
docker-compose --env-file "$HOME/.env" -f docker-compose-oci-apps.yml up -d --wait
docker exec atf_service_container curl -fsS http://127.0.0.1:8080/api/test
```

```sh
cd ~/shared-ingress-oci
docker-compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile
docker-compose up -d
curl -fsS https://oci.dev.app.myjourneywings.com/ -o /dev/null
curl -fsS https://oci.dev.service.myjourneywings.com/actuator/health
curl -fsS https://aimtofit.com/api/test
curl -fsS https://aimtofit-service.com/api/test
```

Caddy will obtain certificates for the four hostnames on first start. Check DNS and allow time for issuance before testing HTTPS. Both ATF checks should return `hello`. After verification, remove any stopped legacy Caddy containers with `docker rm` and remove the retired `mjw-service_mjw_network` and `atf_atf_network` bridges if present. Keep the named TLS volumes.
# shared-ingress-oci
# shared-ingress-oci
