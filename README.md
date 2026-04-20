# Portfolio App (Docker + AWS)

This is my personal portfolio deployed using Docker on AWS EC2.

## Tech Used
- Docker
- Nginx
- AWS EC2

## How to Run
docker build -t portfolio-app .
docker run -d -p 5000:80 portfolio-app
