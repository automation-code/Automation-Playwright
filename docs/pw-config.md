### Basic Configuration

| Option                          | Description                                                                      |
|---------------------------------|----------------------------------------------------------------------------------|
| [testConfig.forbidOnly](https://playwright.dev/docs/api/class-testconfig#test-config-forbid-only)           | Whether to exit with an error if any tests are marked as test.only. Useful on CI.|
| [testConfig.fullyParallel](https://playwright.dev/docs/api/class-testconfig#test-config-fully-parallel)        | have all tests in all files to run in parallel. See Parallelism and Sharding for more details.|
| [testConfig.globalTimeout](https://playwright.dev/docs/api/class-testconfig#test-config-global-timeout)        | Maximum time the whole test run can take. When reached, Playwright stops the run and reporters still produce a report. See Timeouts to learn more.|
| [testConfig.projects](https://playwright.dev/docs/api/class-testconfig#test-config-projects)             | Run tests in multiple configurations or on multiple browsers|
| [testConfig.reporter](https://playwright.dev/docs/api/class-testconfig#test-config-reporter)             | Reporter to use. See Test Reporters to learn more about which reporters are available.|
| [testConfig.retries](https://playwright.dev/docs/api/class-testconfig#test-config-retries)              | The maximum number of retry attempts per test. See Test Retries to learn more about retries.|
| [testConfig.testDir](https://playwright.dev/docs/api/class-testconfig#test-config-test-dir)              | Directory with the test files.|
| [testConfig.use](https://playwright.dev/docs/api/class-testconfig#test-config-use)                  | Options with use{}|
| [testConfig.webServer](https://playwright.dev/docs/api/class-testconfig#test-config-web-server)            | To launch a server during the tests, use the webServer option|
| [testConfig.workers](https://playwright.dev/docs/api/class-testconfig#test-config-workers)              | The maximum number of concurrent worker processes to use for parallelizing tests. Can also be set as percentage of logical CPU cores, e.g. '50%'.. See Parallelism and Sharding for more details.|
| [testConfig.testIgnore](https://playwright.dev/docs/api/class-testconfig#test-config-test-ignore)	          | Glob patterns or regular expressions that should be ignored when looking for the test files. For example, '*test-assets'|
| [testConfig.testMatch](https://playwright.dev/docs/api/class-testconfig#test-config-test-match)	          | Glob patterns or regular expressions that match test files. For example, '*todo-tests/*.spec.ts'. By default, Playwright runs **/*.@(spec|test).?(c|m)[jt]s?(x) files.|
| [testConfig.globalSetup](https://playwright.dev/docs/api/class-testconfig#test-config-global-setup)          | Path to the global setup file. This file will be required and run before all the tests. It must export a single function.|
| [testConfig.globalTeardown](https://playwright.dev/docs/api/class-testconfig#test-config-global-teardown)       | Path to the global teardown file. This file will be required and run after all the tests. It must export a single function.|
| [testConfig.outputDir](https://playwright.dev/docs/api/class-testconfig#test-config-output-dir)            | Folder for test artifacts such as screenshots, videos, traces, etc.|
| [testConfig.timeout](https://playwright.dev/docs/api/class-testconfig#test-config-timeout)              | Playwright enforces a timeout for each test, 30 seconds by default. Time spent by the test function, test fixtures and beforeEach hooks is included in the test timeout.|
| [testConfig.expect](https://playwright.dev/docs/api/class-testconfig#test-config-expect)               | Web first assertions like expect(locator).toHaveText() have a separate timeout of 5 seconds by default. This is the maximum time the expect() should wait for the condition to be met. Learn more about test and expect timeouts and how to set them for a single test.|
| [expect(page).toHaveScreenshot()](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-screenshot-1) | Configuration for the expect(locator).toHaveScreenshot() method.|
| [expect(value).toMatchSnapshot()](https://playwright.dev/docs/api/class-snapshotassertions#snapshot-assertions-to-match-snapshot-1) | Configuration for the expect(locator).toMatchSnapshot() method.|
| [testOptions.baseURL](https://playwright.dev/docs/api/class-testoptions#test-options-base-url)             | Base URL used for all pages in the context. Allows navigating by using just the path, for example page.goto('/settings').|
| [testOptions.storageState](https://playwright.dev/docs/api/class-testoptions#test-options-storage-state)        | Populates context with given storage state. Useful for easy authentication.|
| [testOptions.colorScheme](https://playwright.dev/docs/api/class-testoptions#test-options-color-scheme)	      | Emulates 'prefers-colors-scheme' media feature, supported values are 'light' and 'dark'|
| [testOptions.contrast](https://playwright.dev/docs/api/class-testoptions#test-options-contrast)	          | Emulates 'prefers-contrast' media feature, supported values are 'no-preference' and 'more'|
| [testOptions.forcedColors](https://playwright.dev/docs/api/class-testoptions#test-options-forced-colors)	      | Emulates 'forced-colors' media feature, supported values are 'active' and 'none'|
| [testOptions.geolocation](https://playwright.dev/docs/api/class-testoptions#test-options-geolocation)	      | Context geolocation|
| [testOptions.locale](https://playwright.dev/docs/api/class-testoptions#test-options-locale)	          | Emulates the user locale, for example en-GB, de-DE, etc.|
| [testOptions.permissions](https://playwright.dev/docs/api/class-testoptions#test-options-permissions)	      | A list of permissions to grant to all pages in the context.|
| [testOptions.reducedMotion](https://playwright.dev/docs/api/class-testoptions#test-options-reduced-motion)	      | Emulates 'prefers-reduced-motion' media feature, supported values are 'reduce' and 'no-preference'|
| [testOptions.timezoneId](https://playwright.dev/docs/api/class-testoptions#test-options-timezone-id)	      | Changes the timezone of the context.|
| [testOptions.viewport](https://playwright.dev/docs/api/class-testoptions#test-options-viewport)	          | Viewport used for all pages in the context.|
| [testOptions.acceptDownloads](https://playwright.dev/docs/api/class-testoptions#test-options-accept-downloads)	  | Whether to automatically download all the attachments, defaults to true. Learn more about working with downloads.|
| [testOptions.clientCertificates](https://playwright.dev/docs/api/class-testoptions#test-options-client-certificates)  | TLS Client Authentication allows the server to request a client certificate and verify it.|
| [testOptions.extraHTTPHeaders](https://playwright.dev/docs/api/class-testoptions#test-options-extra-http-headers)    | An object containing additional HTTP headers to be sent with every request. All header values must be strings.|
| [testOptions.httpCredentials](https://playwright.dev/docs/api/class-testoptions#test-options-http-credentials)	  | Credentials for HTTP authentication.|
| [testOptions.ignoreHTTPSErrors](https://playwright.dev/docs/api/class-testoptions#test-options-ignore-https-errors)	  | Whether to ignore HTTPS errors during navigation.|
| [testOptions.offline](https://playwright.dev/docs/api/class-testoptions#test-options-offline)	          | Whether to emulate network being offline.|
| [testOptions.proxy](https://playwright.dev/docs/api/class-testoptions#test-options-proxy)	              | Proxy settings used for all pages in the test.|
| [testOptions.serviceWorkers](https://playwright.dev/docs/api/class-testoptions#test-options-service-workers)	  | Whether to allow sites to register Service workers, defaults to 'allow'. Learn more about Service Workers and network mocking.|
| [testOptions.screenshot](https://playwright.dev/docs/api/class-testoptions#test-options-screenshot)	      | Capture screenshots of your test. Options include 'off', 'on' and 'only-on-failure'|
| [testOptions.trace](https://playwright.dev/docs/api/class-testoptions#test-options-trace)	              | Playwright can produce test traces while running the tests. Later on, you can view the trace and get detailed information about Playwright execution by opening Trace Viewer. Options include: 'off', 'on', 'retain-on-failure' and 'on-first-retry'|
| [testOptions.video](https://playwright.dev/docs/api/class-testoptions#test-options-video)	              | Playwright can record videos for your tests. Options include: 'off', 'on', 'retain-on-failure' and 'on-first-retry'.|
| [testOptions.actionTimeout](https://playwright.dev/docs/api/class-testoptions#test-options-action-timeout)	      | Timeout for each Playwright action in milliseconds. Defaults to 0 (no timeout). Learn more about timeouts and how to set them for a single test.|
| [testOptions.browserName](https://playwright.dev/docs/api/class-testoptions#test-options-browser-name)	      | Name of the browser that runs tests. Defaults to 'chromium'. Options include chromium, firefox, or webkit.|
| [testOptions.bypassCSP](https://playwright.dev/docs/api/class-testoptions#test-options-bypass-csp)	          | Toggles bypassing Content-Security-Policy. Useful when CSP includes the production origin. Defaults to false.|
| [testOptions.channel](https://playwright.dev/docs/api/class-testoptions#test-options-channel)	          | Browser channel to use. Learn more about different browsers and channels.|
| [testOptions.headless](https://playwright.dev/docs/api/class-testoptions#test-options-headless)	          | Whether to run the browser in headless mode meaning no browser is shown when running tests. Defaults to true.|
| [testOptions.navigationTimeout](https://playwright.dev/docs/api/class-testoptions#test-options-navigation-timeout)	  | Timeout for each navigation action in milliseconds. Defaults to 0 (no timeout). Learn more about timeouts.|
| [testOptions.testIdAttribute](https://playwright.dev/docs/api/class-testoptions#test-options-test-id-attribute)	  | Changes the default data-testid attribute used by Playwright locators.|


