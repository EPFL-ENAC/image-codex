FROM node:lts as build-stage
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY ./ .
RUN npm run build

# Apache on Wolfi with the layout of the official httpd image
# (/usr/local/apache2) and mod_auth_openidc in /usr/lib/apache2/modules.
# The digest pins the content of the tag.
FROM cgr.dev/chainguard/wolfi-base@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063 AS production-stage

# Take every fixed package. The image runs as uid 65532: give it the
# directories that Apache writes (pid file, mutex, OIDC cache), and
# listen on 8080 in the default httpd.conf (compose and the cluster
# mount their own httpd.conf).
RUN apk upgrade --no-cache \
    && apk add --no-cache apache2 apache2-compat mod-auth-openidc \
    && rm /usr/local/apache2/htdocs \
    && mkdir /usr/local/apache2/htdocs \
    && chown -R 65532:65532 /usr/local/apache2/logs /usr/local/apache2/run \
    && sed -i 's/^Listen 80$/Listen 8080/' /usr/local/apache2/conf/httpd.conf

COPY --from=build-stage /app/dist /usr/local/apache2/htdocs/

USER 65532
EXPOSE 8080
CMD ["httpd", "-f", "/usr/local/apache2/conf/httpd.conf", "-DFOREGROUND"]
