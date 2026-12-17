# Frontend: nginx sin root que sirve el panel y reenvía /api/ a la API
FROM nginxinc/nginx-unprivileged:1.31-alpine
USER root
RUN apk upgrade --no-cache
COPY --from=public.ecr.aws/awsguru/aws-lambda-adapter:0.8.4 /lambda-adapter /opt/extensions/lambda-adapter
USER 101
COPY nginx.conf /etc/nginx/nginx.conf
COPY sitio.conf.template /etc/nginx/templates/sitio.conf.template
COPY html/ /usr/share/nginx/html/
ENV NGINX_ENVSUBST_OUTPUT_DIR=/tmp
ENV API_URL=http://api:8000/
ENV AWS_LWA_PORT=8080
ARG VERSION=dev
ENV APP_VERSION=$VERSION
EXPOSE 8080
