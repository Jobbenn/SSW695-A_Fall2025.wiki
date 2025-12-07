<html>
<body>
<h1><strong>Testing Plan</strong></h1>
<h2><strong>1. Testing Objectives</strong></h2>
<ul>
<li>
<p>Validate that implemented features meet user stories and acceptance criteria.</p>
</li>
<li>
<p>Detect defects early during development and integration.</p>
</li>
<li>
<p>Ensure consistent behavior across platforms (Android/iOS).</p>
</li>
<li>
<p>Maintain code quality through linting and GitHub CI workflows.</p>
</li>
<li>
<p>Confirm UI flows, calculations, and data syncing behave correctly.</p>
</li>
</ul>
<hr>
<h2><strong>2. Scope of Testing</strong></h2>
<h3><strong>Included</strong></h3>
<ul>
<li>
<p>Dashboard (health score, goals, calorie/macros display)</p>
</li>
<li>
<p>Food logging and meal management</p>
</li>
<li>
<p>Goals setup and comparison logic</p>
</li>
<li>
<p>Nutritional history (Day/Week/Month/Year)</p>
</li>
<li>
<p>Navigation between screens</p>
</li>
<li>
<p>Supabase data operations</p>
</li>
</ul>
<h3><strong>Excluded or Limited</strong></h3>
<ul>
<li>
<p>Performance benchmarking</p>
</li>
<li>
<p>Stress/load testing</p>
</li>
<li>
<p>Accessibility testing</p>
</li>
<li>
<p>Automated UI testing (planned for future)</p>
</li>
</ul>
<hr>
<h2><strong>3. Testing Methods</strong></h2>
<h3><strong>3.1 Manual Functional Testing</strong></h3>
<ul>
<li>
<p>Executed using Android Emulator, iOS Simulator, and physical devices.</p>
</li>
<li>
<p>Followed acceptance criteria from each user story.</p>
</li>
<li>
<p>Logged detailed test steps and expected vs. actual results.</p>
</li>
<li>
<p>Validated recalculation logic (health score, totals, goals).</p>
</li>
<li>
<p>Confirmed navigation flows and error handling.</p>
</li>
</ul>
<h3><strong>3.2 Test Scripts (Sprints 2–4)</strong></h3>
<ul>
<li>
<p>Created structured test cases with:</p>
<ul>
<li>
<p>Test Steps</p>
</li>
<li>
<p>Expected Results</p>
</li>
<li>
<p>Preconditions (e.g., diary entries, goals)</p>
</li>
</ul>
</li>
<li>
<p>Covered:</p>
<ul>
<li>
<p>Dashboard scoring behavior</p>
</li>
<li>
<p>Goals target vs. actual values</p>
</li>
<li>
<p>Nutritional history filtering and drill-down</p>
</li>
<li>
<p>Missing-data scenarios (e.g., no goals, no logs)</p>
</li>
</ul>
</li>
</ul>
<h3><strong>3.3 Regression Testing</strong></h3>
<ul>
<li>
<p>Performed after major merges or branch updates.</p>
</li>
<li>
<p>Retested Dashboard, Goals, History, and logging flows after fixes.</p>
</li>
<li>
<p>Focused on detecting regressions such as:</p>
<ul>
<li>
<p>Incorrect totals</p>
</li>
<li>
<p>Broken navigation</p>
</li>
<li>
<p>Rendering inconsistencies</p>
</li>
<li>
<p>Data not syncing across branches</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>4. Code Quality Testing</strong></h2>
<h3><strong>4.1 ESLint Continuous Integration</strong></h3>
<ul>
<li>
<p>Added ESLint GitHub Actions workflow to run on:</p>
<ul>
<li>
<p>Push to <code inline="">main</code></p>
</li>
<li>
<p>Pull Requests</p>
</li>
<li>
<p>Scheduled weekly checks</p>
</li>
</ul>
</li>
<li>
<p>Ensured:</p>
<ul>
<li>
<p>No critical lint errors</p>
</li>
<li>
<p>Early detection of typing issues</p>
</li>
<li>
<p>Cleaner code quality and consistency</p>
</li>
</ul>
</li>
<li>
<p>Included TypeScript rules and React Hooks plugin.</p>
</li>
</ul>
<h3><strong>4.2 Local Linting</strong></h3>
<ul>
<li>
<p>Developers ran <code inline="">npx eslint .</code> before pushing changes.</p>
</li>
<li>
<p>Prettier was prototyped during Sprint 1 (not integrated into main branch).</p>
</li>
</ul>
<hr>
<h2><strong>5. Issue Reporting and Debugging Process</strong></h2>
<ul>
<li>
<p>Reproduced bugs and documented conditions clearly.</p>
</li>
<li>
<p>Reported findings to developers with screenshots or logs.</p>
</li>
<li>
<p>Retested features after patches.</p>
</li>
<li>
<p>Checked functionality across branches before merging.</p>
</li>
<li>
<p>Ensured stability before Sprint reviews.</p>
</li>
</ul>
<hr>
<h2><strong>6. Test Coverage Overview</strong></h2>

Feature | Status | Notes
-- | -- | --
Authentication | ✔ Tested | Basic login flows validated
Dashboard Health Score | ✔ Tested | Includes missing-data and recalculation cases
Food Logging | ✔ Tested | All meal types and edits
Goals | ✔ Tested | Target vs. actual logic validated
Nutritional History | ✔ Tested | All timeframes + drill-down
Account / Settings | Partial | Minor checks only


<hr>
<h2><strong>7. Future Testing Recommendations</strong></h2>
<ul>
<li>
<p>Add automated UI tests (Detox or React Native Testing Library).</p>
</li>
<li>
<p>Add snapshot tests for UI stability.</p>
</li>
<li>
<p>Improve performance monitoring (loading times, API latency).</p>
</li>
<li>
<p>Expand accessibility testing (color contrast, screen readers).</p>
</li>
<li>
<p>Strengthen ESLint + Prettier integration once code stabilizes.</p>
</li>
</body></html><!--EndFragment-->
</body>
</html>