# RankDevs

> Track, analyse, and increase your programming activity.

RankDevs is a developer productivity platform that helps developers understand their coding habits, track their progress, and showcase their journey through activity statistics, reports, integrations, and developer profiles.

The idea is simple: **make your coding journey visible.**

## Demo

Watch the RankDevs walkthrough:

<iframe width="560" height="315" src="https://www.youtube.com/embed/4X9HC_VI7Pg" title="RankDevs demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Recognition

<a href="https://www.producthunt.com/products/rankdevs/launches/rankdevs?embed=true&utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-rankdevs" target="_blank" rel="noopener noreferrer"><img alt="RankDevs - Track, analyse and increase your programming activity | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=972003&theme=light&t=1794892277782"></a>

<a href="https://www.producthunt.com/products/rankdevs/launches/rankdevs?embed=true&utm_source=badge-top-post-badge&utm_medium=badge&utm_campaign=badge-rankdevs" target="_blank" rel="noopener noreferrer"><img alt="RankDevs - Track, analyse and increase your programming activity | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/top-post-badge.svg?post_id=972003&theme=light&period=daily&t=1794892277782"></a>

RankDevs reached **#5 Product of the Day on Product Hunt**, with **203 points**, and attracted **250+ users** through community promotion.

- **Website:** https://www.rankdevs.com
- **Repository:** https://github.com/Tamalckb531/rankdevs
- **Product Hunt:** https://www.producthunt.com/products/rankdevs

> **Deployment status:** The hosted backend is currently offline. The repository is available for exploration and local development.

## Features

### Coding Activity Tracking
- Track daily coding activity through the VS Code extension.
- Monitor coding time and programming-language usage.
- Review coding consistency and activity history.

### Developer Dashboard
- Visualize coding activity with statistics and reports.
- Track progress over time.
- Get an overview of your developer journey.

### Developer Integrations
- Connect GitHub, LeetCode, and Codeforces.
- Bring different aspects of your development journey into one place.

### Profiles and Leaderboard
- Showcase your developer profile and coding activity.
- Compare progress through the community leaderboard.
- Make your development journey visible to others.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| State Management | Zustand |
| Data Fetching | TanStack Query |
| Forms and Validation | React Hook Form, Zod |
| Authentication | NextAuth.js |
| Backend | Hono.js |
| Database | PostgreSQL |
| Infrastructure | Docker, Nginx, AWS EC2 |
| Developer Tooling | VS Code Extension |

## Engineering Highlights

A few engineering decisions were especially interesting:

- **Leaderboard Optimization:** Implemented binary-search-based caching and lookup to improve leaderboard operations.
- **Distributed Computation:** Moved leaderboard timing-window calculations into the VS Code extension, allowing the user's machine to handle that work instead of repeatedly burdening the server.

These decisions helped reduce unnecessary server-side processing.

## Getting Started

### Prerequisites

- Git
- Docker
- Node.js

### 1. Clone the Repository

```bash
git clone https://github.com/Tamalckb531/rankdevs.git
cd rankdevs
cd server
```
### 2. Build Docker Image
```bash
../scripts/build.docker.sh
../scripts/run.docker.sh
```

rankdevs/
├── client/          # Web application
├── server/          # Backend application
├── vscode-rankdevs/ # VS Code extension
├── rankdevs-cli/    # CLI application
├── scripts/         # Build and deployment scripts
└── .github/         # GitHub workflows

