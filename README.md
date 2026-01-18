Resolution – GitHub Public Interface Testing Challenge

Overview
This document contains the completed solution along with representative automation code snippets for the GitHub Public Interface Testing Challenge. The implementation uses Playwright with JavaScript to validate both UI and API functionality.

Technology Stack
- Language: JavaScript (Node.js 20+)
- Framework: Playwright (@playwright/test)
- API Client: Axios
- Logging: Winston
- Reporting: Playwright HTML Report
- Browser Mode: Non-headless (headless=false, slowMo=500)


Part 1: UI Test Resolution (microsoft/vscode)

Validated Scenarios:
- Repository name and owner
- Star count (>100k) and fork visibility
- README markdown rendering
- Source code navigation
- TypeScript file rendering with syntax highlighting




UI Test Code (Playwright)

import { test, expect } from '@playwright/test';

test('Validate vscode repository UI', async ({ page }) => {
  await page.goto('https://github.com/microsoft/vscode');

  await expect(page.locator('strong[itemprop="name"]')).toHaveText('vscode');
  await expect(page.locator('span[itemprop="author"]')).toHaveText('microsoft');

  const stars = await page.locator('#repo-stars-counter-star').innerText();
  expect(parseInt(stars.replace(/,/g, ''))).toBeGreaterThan(100000);

  await expect(page.locator('#readme')).toBeVisible();

  await page.click('a[title="src"]');
  await expect(page).toHaveURL(/src/);
});

Part 2: API Test Resolution

Validated API Endpoints:
- GET /repos/facebook/react
- GET /repos/facebook/react/contents
- GET invalid repository
- Rate limit headers

API Test Code

import axios from 'axios';

test('Validate GitHub react repository API', async () => {
  const response = await axios.get('https://api.github.com/repos/facebook/react');

  expect(response.status).toBe(200);
  expect(response.data.name).toBe('react');
  expect(response.data.owner.login).toBe('facebook');
  expect(response.data.stargazers_count).toBeGreaterThan(100000);
  expect(response.data.private).toBe(false);
});



Logging Configuration (Winston)

import winston from 'winston';

export const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.printf(({ timestamp, level, message }) =>
      `${timestamp} ${level}: ${message}`
    )
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'logs/tests.log' })
  ]
});

