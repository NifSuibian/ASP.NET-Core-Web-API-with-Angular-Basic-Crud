FROM node:16-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build -- --prod

FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=build /app/dist /tmp/dist
RUN if [ -d /tmp/dist/angular ]; then cp -r /tmp/dist/angular/* /usr/share/nginx/html/; else cp -r /tmp/dist/*/* /usr/share/nginx/html/ 2>/dev/null || cp -r /tmp/dist/* /usr/share/nginx/html/; fi && rm -rf /tmp/dist
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
