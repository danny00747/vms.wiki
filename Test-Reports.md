## E2E

## End to End Tests

E2E tests report available [here](https://e2e-report.netlify.app/ "e2e tests")

E2E tests live demo [here](https://www.youtube.com/watch?v=mJZop5IRazU&feature=youtu.be "live demo")

### Prerequisites & Tools

- **Puppeteer**

**`npm install --save-dev puppeteer`**

Puppeteer is a browser automation Node library from the Google Chrome team which enables de‑
velopers to control Chrome/Chromium and execute common actions, much like in a real browser ‑
programmatically, through a decent API. Simply put, it’s a super useful and easy tool for automating,
testing and scraping web pages. It runs headlessly by default, but can be configured to run in headful
mode which helps while debugging.

It’s important to note that puppeteer is not a testing tool. It doesn’t come with built‑in testing
assertions, it’s just a tool for controlling the browser. But if it’s used along with real testing tools
such as Mocha & Chai, we get a fascinating framework that can test the application as if it was being
used by a customer. In other words the combination of Mocha & Chai and Puppeteer helps test an
application from the costumer’s perspective.

- **Example of an E2E Test**

```js
 describe('/POST Login', async () => { 
    
       it('it should login a user', async () => {

            expect(await page.$eval('#formTitle', e => e.innerText))
                .to.eql("Log in to your account");

            expect(await page.$eval('#submitBtn', btn => btn.disabled)).eql(true);

            const pseudo = await page.$('#pseudo'); //
            const password = await page.$('#password');
            const submit = await page.$('#submitBtn');

            await pseudo.click({ clickCount: 3 });
            await pseudo.type('dan500@gmail.com');

            await password.click({ clickCount: 3});
            await password.type('az#azx=3*ùâzH2é01');

            expect(await page.$eval('#submitBtn', btn => btn.disabled)).eql(false);

            await submit.click();
            await page.waitForNavigation();

            expect(page.url()).eql('http://localhost:4200/dashboard');

            const logoutBtn = await page.$('#logoutBtn');
            await logoutBtn.click();
            await page.waitForNavigation();

            expect(page.url()).eql('http://localhost:4200/login');

        });
 }); 
```