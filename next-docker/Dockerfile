FROM node:24-alpine

# run the app as a non-root user
RUN addgroup app && adduser -S -G app app

WORKDIR /app

# give the app user the /app directory, so npm and Next.js can write to it
RUN chown app:app .

USER app

# copy the package files first, so Docker can reuse the installed dependencies when only the code changes
# COPY makes files owned by root by default, so --chown gives them to the app user instead
COPY --chown=app:app package*.json ./

RUN npm install

COPY --chown=app:app . .

EXPOSE 3000

CMD npm run dev

# add your MongoDB connection string to .env as DB_URL, then run:
# docker compose up
