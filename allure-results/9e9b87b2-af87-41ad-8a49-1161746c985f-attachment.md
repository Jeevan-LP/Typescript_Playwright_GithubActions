# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: githubActionsTest.spec.ts >> Subscribe @jenkins
- Location: tests\githubActionsTest.spec.ts:32:5

# Error details

```
Error: locator.fill: Target page, context or browser has been closed
Call log:
  - waiting for locator('#Password')
    - locator resolved to <input id="Password" name="Password" type="password" class="password"/>
    - fill("Appu@123")
  - attempting fill action
    - waiting for element to be visible, enabled and editable

```

```
Error: locator.click: Target page, context or browser has been closed
```

# Test source

```ts
  1  | import { test, type Page } from "@playwright/test";
  2  | import dotenv from "dotenv"; //npm install dotenv npm install -D @playwright/test need to be installed for this to work
  3  | 
  4  | dotenv.config({path: "./configuration/.env",override: true,});
  5  | 
  6  | const user = process.env.APP_USER!;
  7  | const pass = process.env.APP_PASS!;
  8  | let testPage: Page;
  9  | 
  10 | test.beforeAll("Launching Browser", async({browser})=>{
  11 |     testPage=await browser.newPage();
  12 |     await testPage.goto("/");
  13 |     console.log("Browser Launched Successfully");
  14 | });
  15 | 
  16 | test.afterAll("Closing Browser", async()=>{
  17 |     await testPage.close();
  18 |     console.log("Browser Closed Successfully");
  19 | });
  20 | 
  21 | test.beforeEach("Login to Application", async()=>{
  22 |     await testPage.locator(".ico-login").click();
  23 |     await testPage.locator("#Email").fill(user);
  24 |     await testPage.locator("#Password").fill(pass);
  25 |     await testPage.locator("[value='Log in']").click();
  26 | })
  27 | 
  28 | test.beforeEach("Logout to Application", async()=>{
> 29 |     await testPage.locator(".ico-logout").click();
     |                                           ^ Error: locator.click: Target page, context or browser has been closed
  30 | })
  31 | 
  32 | test("Subscribe @jenkins", async()=>{
  33 |         await testPage.locator("#newsletter-email").fill(process.env.APP_USER!);
  34 |         await testPage.locator("#newsletter-subscribe-button").click();
  35 |         await testPage.locator("#pollanswers-2").check();
  36 |         await testPage.locator("#vote-poll-1").click();
  37 | })
```