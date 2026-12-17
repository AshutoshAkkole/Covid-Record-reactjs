# Covid Records: Frontend

A React app for managing Covid patient records: view them in a table, add new ones, edit and delete. It talks to a Spring Boot backend over REST.

## Features

- Records table
- Add, update and delete records
- Client-side routing between pages

## Stack

React 17 · React Router 6 · Axios

## Run it

```bash
npm install
npm start
```

Open `http://localhost:3000`. The backend must be running; its address is set in `src/components/Api.js`.

## Layout

```
src/components/
├── CovidTable.js     # list of records
├── AddRecord.js      # create
├── UpdateRecord.js   # edit
├── Navbar.js
└── Api.js            # Axios client
```
