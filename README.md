Names: Michael Sun

1. Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.

I would fit my tests within a Github action that runs whenever the code is pushed, as it makes testing automatic and very consistent. Doing this would make sure the necessary checks are run every time a push was made, so it would be very hard to unintentionally commit untested code. It avoids relying on the dev to remember to run each test manually.

2. Would you use an end to end test to check if a function is returning the correct output? (yes/no)

No, an end to end test wouldn't make sense here; E2E is for testing a complete user workflow not a small piece of code in isolation (a unit test would be good here).

3. What is the difference between navigation and snapshot mode?

Navigation mode analyzes the page after it loads and gives results for performance, accessibility, best practices, and SEO. Snapshot mode checks similar metrics, but only on the page in its current state; thus, it can't give results on Javascript performance or DOM changes over time.

4. Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.

  - The navigation/snapshot reports didn't find a lang attribute in the html code; adding more languages could expand accessibility of the site to other locales.
  - The navigation report for the performance category found a maximum critical path latency of 103 ms. One improvement would be to reduce the critical request chain by bundling or deferring JavaScript files such as main.js, storage.js, and product-item.js. This would reduce the number of separate files the browser has to request during initial page load and could improve loading performance.
  - The SEO section of the navigation/snapshot reports found that the document lacks a meta description. While this wouldn't affect users who reach the site by url directly, if the site was listed by a search engine, it would be potentially helpful to users to see a short summary before they click the link.