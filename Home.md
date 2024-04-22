# Quick Start Guide

Quick, No Configuration Guide for Spinning Up LubeLogger in Docker

Run the following commands:
```
docker pull ghcr.io/hargata/lubelogger:latest
curl https://raw.githubusercontent.com/hargata/lubelog/main/.env -o .env
curl https://raw.githubusercontent.com/hargata/lubelog/main/docker-compose.yml -o docker-compose.yml
docker-compose up -d
```