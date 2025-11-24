

# Concert Ticket

## About The Project

A full-stack web application for browsing, reserving, and managing concert tickets. Built with Next.js, NestJS.

### Built With
* [NestJS](https://nestjs.com/)
* [Next.js](https://nextjs.org/)
* [Postgresql](https://www.postgresql.org/)
* [Ant Design](https://ant.design/)
* [Redux Toolkit](https://redux-toolkit.js.org/)

## Repository Structure

```
concert-ticket/
├─ concert-ticket-frontend/    # Next.js frontend
├─ concert-ticket-backend/     # NestJS backend
└─ README.md                   # This file
```

## Features
* Browse upcoming concerts
* Reserve tickets
* Admin dashboard for managing concerts
* Pagination and filtering
* JWT authentication

## Getting Started

```bash
  git clone https://github.com/poom-ytthpch/concert-ticket.git

  cd concert-ticket

  git submodule update --init 
```

## Installation

### Backend NestJS

```bash
cd concert-ticket-backend

git checkout main

cd docker/database

cp example.env .env

docker compose up -d

cd ../../

cp example.env .env

npm install

npm run migrate:dev # only first time

npm run prisma:gen # optional

npm run seed

npm run start:dev
```

### Fronted NextJS

```bash
cd concert-ticket-fronted

git checkout main

cp example.env .env

npm install

npm run dev
```

## Running Tests

To run tests, run the following command

### Backend NestJS

```bash
 npm run test:cov

 #sonar scan
 cd docker/sonarqube

 docker compose up -d

 set up following url https://codinggun.com/sonarqube/sonar-scanner

 sonar-scanner
```

## Acknowledgements
This project is inspired and supported by various great tools and communities. Special thanks to:
 - [NestJS](https://nestjs.com/) NestJS Framework – For providing a clean, structured, and production-ready architecture
 - [Next.js](https://nextjs.org/) Next.js Framework – For its powerful SSR/SSG capabilities and modern web development experience
 - [SonarQube](https://codinggun.com/sonarqube/sonar-scanner/) SonarQube – For enabling high-quality code through powerful static analysis tools
 - [UseEffectOnce](https://gist.github.com/SaKKo/9b00e2b5f0739f1e5f8cf094d34b2d5c) UseEffectOnce Hook Idea – Originally from frontend development but helpful in improving overall workflow
