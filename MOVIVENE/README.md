# MOVIVENE

Multi-page static movie website for a DevOps Engineering project.

## Pages
- Home
- Movies
- Popular
- Upcoming
- About
- Contact

## Run directly
Open `index.html` in a browser.

## Run with Docker
```bash
docker build -t movivene:1.0 .
docker run -d -p 8080:80 --name movivene-container movivene:1.0
```
Open http://localhost:8080

## GitHub Actions
The workflow checks all website files and builds the Docker image.
