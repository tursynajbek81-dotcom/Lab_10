# Lab 10.2: Deployment with Vercel/Netlify

Student Name: ____________________ Date: _______

## Overview

This lab covers deploying the Todo application to production using Vercel.

## Build Configuration

- Vite config optimized for production with terser minification
- Environment variables set in .env.production
- Git ignore updated for production files

## Deployment to Vercel

1. Install Vercel CLI: `npm install -g vercel`
2. Login: `vercel login`
3. Deploy: `vercel` (from project root)
4. Configure: vercel.json handles build and routing

## GitHub Actions CI/CD

- Workflow in .github/workflows/ci.yml
- Runs tests and build on push/PR to main
- Uploads coverage and build artifacts

## Live URL

[Deployed App URL] (to be filled after deployment)

## Instructions

1. Push code to GitHub repository
2. Connect repository to Vercel dashboard
3. Deploy automatically or via CLI
4. CI/CD runs tests before deployment