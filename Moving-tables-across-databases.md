# Example
`docker exec -it postgis_1 bash`
1. pg_dump -U YOURPID -h localhost -t public.cdn_license_deduped oss > dump.sql
2. psql -U YOURPID -h postgis_2 -d ghtorrent_restore -f dump.sql