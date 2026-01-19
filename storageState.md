1. What is "storageState" in playwright? 
Ans: "storageState" is just a snapshot of your browser context's storage, includes: 
    - cookies
    - LocalStorage
    - SessionStorage
Here, the snapshot in playwright folder/files is stored to a file like: auth.json

So, what does "storageState" gives you ? -> it gives us the (login speed + test isolation).

2. Importance of using "storageState" in your playwright folder? 
Without "storageState": 
- your every test logs-in.
- test becomes slow.
- tests hammer your bakend with multiple login requests.
- CI pipeline becomes long and too heavy. 
- login failure cause flaky builds. 
- you waste time typing login forms again-and-again. 
But, with using "storageState": 
- your login happens only once.
- all tests start with a fresh new logged-in session.
- no session leakage.
- no slow login steps.
- CI becomes super fast and light weight. 

3. How many ways / How to use "storageState" in playwright ? 
Option 1: Generate login state in a dedicated setup test. 
[create a test that logs in once, then save the session]
eg: 
test/auth.setup.ts
```
import {test} from '@playwright/test'
test('login and save storage state',async({page})=>{
    await page.goto('/login')
    await page.fill(''#user','admin')
    await page.fill('#password','pass')
    await page.click('#login')

    // save cookies + localStorage
    await page.context().storageState({path:'auth.json'})
})
```
What is happening in above code: 
- Playwright runs the setup test first. 
- Logs in once.
- Save session data
- All following tests: 
    - use a brand new context. 
    - But initialize it with the saved login session. 
    