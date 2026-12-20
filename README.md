# Authentication and mail service

The Express API handles registration and login. A separate Lambda consumes queued email jobs and sends messages through Nodemailer. Each directory has its own dependencies.

## Run the API

Use a disposable PostgreSQL database. Set `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER` and `DATABASE_PASSWORD` in the API environment. Configure `AWS_REGION`, `MAIL_QUEUE_URL`, `AWS_SQS_USER_ACCESS_KEY` and `AWS_SQS_USER_ACCESS_SECRET_KEY` for a dedicated test queue. Keep credentials outside Git.

```sh
cd backend
npm ci
npx sequelize-cli db:migrate
npm start
```

The API defaults to port 8000. Send POST requests to `/api/register` and `/api/login`. Inspect the payloads in `backend/src/controllers/UserController.js` before sending test requests.

## Mail worker

From the repository root run `cd lambdas/mail-service && npm ci`. Configure `MAIL_HOST`, `MAIL_PORT`, `MAIL_USER` and `MAIL_PASSWORD` for a test SMTP inbox. The handler lives in `handler.js` and its event wiring is in `serverless.yml`. Use a sandbox queue and inbox to avoid sending real mail.
