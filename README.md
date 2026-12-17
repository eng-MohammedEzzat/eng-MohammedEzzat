# Hi, I’m Mohammed Elmadhoun 

I’m a software engineer focused on backend development. I build REST APIs with Node.js and Express and design databases for applications like QR-based public transport ticketing and learning platforms that support offline access.

[Portfolio](https://my-website-gazagate.vercel.app) · [GitHub repositories](https://github.com/eng-MohammedEzzat?tab=repositories)

## Tech stack

| Area | Technologies |
| --- | --- |
| Backend | JavaScript, Node.js, Express, REST APIs |
| Data | PostgreSQL, Prisma, MongoDB, Mongoose, MySQL, Sequelize |
| Frontend | React, Next.js, Vite |
| Testing and tooling | Jest, Playwright, Git, Docker Compose |

## Featured projects

| Project | What it does |
| --- | --- |
| [Gaza Gateway](https://github.com/Gaza-Gate/gaza-gate-backend) | Backend for the Gaza Gateway platform, built with Node.js, Express, MySQL, and Sequelize. |
| [Rukba](https://github.com/eng-MohammedEzzat/Rukba) | Public transport API for Gaza. Passengers find routes and book tickets with signed QR codes, drivers validate tickets, and administrators manage the route network. |
| [Noor Learning Platform](https://github.com/eng-MohammedEzzat/Noor-Platform) | Bilingual learning platform with courses, assignments, live classes, and offline access to selected lessons and files. [Live demo](https://noor-platform-pied.vercel.app) |

## How I build

- I model workflows around the people who use them. Rukba gives passengers, drivers, and administrators distinct roles from booking through boarding.
- I keep related data changes together. Rukba uses a MongoDB transaction for ticket creation and the wallet debit when running on a replica set.
- I account for limited connectivity. Noor lets students save selected course materials for later and supports both Arabic and English.
