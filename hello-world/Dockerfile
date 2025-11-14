FROM node:22-alpine AS build

# add more label for image
LABEL com.example.name="hello-world"
LABEL com.example.version="0.0.1-beta"
LABEL com.example.description="A simple hello world application"

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install

COPY . . 

RUN npm run build

FROM node:22-alpine AS runtime

WORKDIR /usr/src/app

COPY --from=build /usr/src/app/dist ./dist
COPY --from=build /usr/src/app/package*.json ./
COPY --from=build /usr/src/app/node_modules ./node_modules

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

USER appuser

EXPOSE 4173

CMD ["npm", "run", "preview"]