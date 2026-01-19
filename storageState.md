## What is *storageState* in playwright? 

Ans: *storageState* is just a snapshot of your browser context's storage, includes: 
    - cookies
    - LocalStorage
    - SessionStorage
Here, the snapshot in playwright folder/files is stored to a file like: auth.json

So, what does *storageState* gives you ? -> it gives us the (login speed + test isolation).

## Importance of using *storageState* in your playwright folder? 

Without *storageState*: 
- your every test logs-in.
- test becomes slow.
- tests hammer your bakend with multiple login requests.
- CI pipeline becomes long and too heavy. 
- login failure cause flaky builds. 
- you waste time typing login forms again-and-again. 
But, with using *storageState*: 
- your login happens only once.
- all tests start with a fresh new logged-in session.
- no session leakage.
- no slow login steps.
- CI becomes super fast and light weight.

## How many ways / How to use *storageState* in playwright ? 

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

Option B: HardCode a storageState for specific tasks
eg: 
``` test.use({storageState: 'auth.json'})
    test('Dashboard loads', async({page})=>{
    await page.goto('/dashboard')
    })
``` 
(which means, only these test use the logged-in state. (no one else) )

## But question comes, how playwright using storageState internally? 

When using storageState: 
## Playwright creates a browserContext (fresh new one) 
## It injects the cookies and localStorage from auth.json
## The test now starts as an authenticated user. 
## After test completes -> context is destroyed. 
## Next test gets another fresh context loaded with the same session. 
So, in-result: 
- Full isolation
- Full Speed
- No shared state acrsso tests.
- Login is done only once.

## Where your storageState shines in (real-world usecases) ?? 

- Logging in only once. 
(eg: Perfect for apps where login is slow or requires **2FA**) 
- Run all tests are an authenticated user. 
- Reduce CI time from minutes -> seconds. 
- Keep each test fully isolated. 
- Multi-worker parallel testing.

⭐Bonus: 
1st, Look how will you be creating separate users: admin.json, user.json, guest.json. 
2nd, How you would be using storageState for **API** login functionality and using that in your UI test-cases , **API** test-cases.