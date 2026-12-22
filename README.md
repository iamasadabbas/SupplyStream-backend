# SupplyStream Backend

API for a university store's inventory system: stock levels, department requests, purchase demands, storage locations and user roles. The admin panel is in [SupplyStream-Frontend](https://github.com/iamasadabbas/SupplyStream-Frontend).

## Run it locally

You need Node.js and a MongoDB server.

```bash
npm install
npm start
```

Create a `.env` file with these values:

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `PORT` | Port the API listens on |
| `FRONTEND_URL` | Address of the admin panel |
| `JWT_SECRET`, `JWT_EXPIRE`, `COOKIE_EXPIRE` | Login tokens and cookies |
| `EMAIL_SERVICE`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_FROM` | Password reset emails |

## Built with

Node.js, Express 4, MongoDB with Mongoose, JWT, Multer for uploads and Nodemailer for email.

## Team

Built by Asad Abbas, Muneeb Ur Rehman and Muhammad Khalil as a university team project.
