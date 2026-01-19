1. Playwright Test Architecture: 
(3) core objects: Browser/ Context / page: 
- Browser = global instance (means, launching Chrome/FireFox/ Safari)
    1. This browser won't be storing any kind of (cookies, sessions, storage by-itself) || because in playwright you never directly interact with browser, you talk with contexts. 
    [V.V.Imp] Whenever you launch "Playwright Test Runner", it launches the browser "once per worker" not per test. 
- Context = isolated sessions (like: incognito)
- page = single tab

⭐BONUS: Why playwright runs flaky-free tests? 
Because: Playwright is designed for "deterministic", where Each tests starts with a fresh browser context and every tests runs on an indivisual page (means: tab) 

2. Shared Contexts: 
- By Default in playwright, each test gets its own new BrowserContext (full isolation) 
But you can override this behavior and use: 
🫱 "One Browser context shared across multiple tests"
Which means: (Shared Cookies) || (Shared localStorage) || (Shared Session) || (Shared logged-in state) || (shared cache)
- Where does this is used? 
Useful when: 
- Many tests depend on being logged in. 
- Many tests use the same app state
- You want to reduce login time. 
- You want tests to run faster by avoiding repeated setup. 

⭐Bonus: So, what does the difference comes in between "shared context" and "shared browser" and what are real-time use-cases. 
Answer:  
- A shared browser = multiple tests share the same browser process.
    -but: 
        - each test still gets its own isolated context
        - session does not leak between tests. 
    - real time usecases: 
        - Reusing the browser (increases the speed) 
        - Parallel workers (each worker gets its own browser) (preventing resource conflicts and session mixing b/w workers) 
        - Memory & CPU optimization.
- A shared context = multiple tests share the same incognito-like session. 
    - meaning: 
        - same cookies, localStorage, login, user-data, tab's state, browser cache. 
    - real time use-case: 
        - Flow-Based E2E tests: 
            - eg: login -> add items to checkout -> checkout -> verify order. 

🍏 Best Practice Recommendation: 
1. For Speed + Safety -> use "storageState" 
(eg: login once -> save cookies -> every test stays isolated)
2. For workflows that must share a session -> use "shared context" 
(eg: multi-step flows, multi-tab scenarios) 
3. For general E2E testing -> rely on "default shared behavior" 

