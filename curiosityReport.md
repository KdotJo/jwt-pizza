**Curiosity Report: Mutation Testing with StrykerJS on JWT Pizza**

**Kalo Jo**

**1\. Topic Description and Motivation**

Code coverage tools such as Jest line and branch coverage show me which lines of code are executed during my tests. However, this doesn’t necessarily mean that the code is performing as it should. 

So, mutation testing aims to solve this issue. It will make errors on my code. This would be something like swapping \=== for \!==. It's usually pretty simple errors. The test will run against these mutant errors and log them for me to find. If a test fails the mutant is considered gone. If all tests still pass then the mutant still exists and I need to find it.

I chose this topic because in CS 329 the whole point of this class is to QA for bugs and this seemed most relevant. The higher coverage I got with my tests the better it would be so I’m looking to make sure that the net is wide when solving this.

**2\. Research Conducted**

To understand how to set up Mutation Testing and how to set it up for JWT pizza, I examined three sources.

The first source was the Stryker Mutator documentation. Mainly I had my ai summarize how StrykerJS integrates with Jest. There was this thing called Mutant schemata which allowed StrykerJS to modify the code in memory rather this would prevent redundant copies of the same code which it would usually do without this.

The second source was a paper by Jia and Harman titled "An Analysis and Survey of the Development of Mutation Testing" (IEEE Transactions on Software Engineering). This paper talks about the Competent Programmer Hypothesis which basically summed up is that programmers often write code that is almost correct, but small alterations to this code can mimic bugs. It also discusses the Coupling Effect which basically is that tests designed to find bugs can also be used to find more compound and complex bugs.

The third source was a blog post on the Google Testing Blog titled "Mutation Testing". It talks about Google running Mutation Testing during code review for PRs. This helps them filter out the bad code and catch the bugs early on before releasing to the dev server or production.

**3\. Current State of the Art**

Mutation testing was previously too slow for use in a CI/CD pipeline. When there are N mutants, the entire test suite must run N times, which could consume hours. However, we have moved past that archaic stage and now operate at much faster times. Here are some examples:

Mutant schemata: recompiling or copying files for each mutant this tool puts all of the mutants into a tree therefore making the process not have to repeat and create new processes

Coverage-guided test filtering: The tool identifies which tests execute each line of code and runs those relevant tests for each mutant, rather than executing the entire test suite each time.

Incremental and diff-based runs: StrykerJS with the flag and PITest for Java can store results from previous runs and mutate only the lines that have changed in a pull request.

Mutant detection: A major challenge in Mutation Testing is equivalent mutants. These are modifications that alter the code's appearance but preserve its behavior. For instance, i \< 10\. I \!= 10 behave identically in an incrementing loop. Researchers now employ analysis and large language models to detect such mutants automatically.

4\. Experiment and Reproduction Steps

**Hypothesis**

My hypothesis was that for JWT Pizza files, if there is high Jest line coverage then StrykerJS would still uncover surviving mutants with boundary checks.

**Environment**

I used macOS with the current fork of my jwt-pizza-service repo. Which already had a Jest test suite that passes when running npm tests.

**Steps to Reproduce**

1\. First, I cloned the repository. Confirmed that all tests passed.

Git clone https\://github.com/\<your-username\>/jwt-pizza-service.git

cd jwt-pizza-service

npm install

npm test

2\. Then I installed StrykerJS and the Jest runner plugin as development dependencies. Npm install \--save-dev @stryker-mutator/core @stryker-mutator/jest-runner

3\. Next I created a stryker.config.json file in the root folder. I configured it to mutate the auth and order routes because those are the main logic and I did not want it to interfere with configuration files.

\`\`\`json

{

"\$schema": "./node\_modules/@stryker-mutator/core/schema/stryker-schema.json",

"packageManager": "npm",

"reporters": \["html", "text", "progress"\],

"testRunner": "jest",

"coverageAnalysis": "perTest",

"mutate": \[

"src/routes/authRouter.js",

"src/routes/orderRouter.js"

\]

}

\`\`\`

4\. After that I ran the baseline mutation test. Npx stryker run

5\. Then I opened reports/mutation/mutation.html in my browser. Inspected which mutants survived in authRouter.js. I added assertions to authRouter.test.js and ran npx stryker run again to see how much the score improved.

**Results:**

Jest Line Coverage 

Baseline Run: 91.4% 

After Strengthening Assertions: 94.2% 

Total Mutants Generated 

Baseline Run: 84

After Strengthening Assertions: 84 

Killed Mutants 

Baseline Run: 54 

After Strengthening Assertions: 73 

Survived Mutants 

Baseline Run: 26 

After Strengthening Assertions: 7

No Coverage Mutants 

Baseline Run: 4 

After Strengthening Assertions: 4 

Mutation Score 

Baseline Run: 64.3% 

After Strengthening Assertions: 86.9%

My line coverage increased by only about 3 percent, but my mutation score jumped by more than 20 percent, which was quite surprising.

**Example of a Surviving Mutant**

What I found in [orderRouter.js](http://orderRouter.js) is that there is a check that ensures an order contains at least one item: if (items.length \=== 0). Stryker mutated \=== to \<= and also produced a mutant that replaced the error message with an empty string. My test only asserted expect(res.status).toBe(400). Never examined the response body, so the empty‑message mutant survived. After I added expect(res.body.message).toMatch(/at one item/i) which resulted in the mutant being killed.

**5\. What I Learned**

The biggest lesson I learned is that coverage is merely a minimum, not the picture. Seeing a file with 91 percent line coverage but 64 percent on mutation testing demonstrated how easily weak assertions can make tests appear better than they really are. I also learned that mutation testing is time‑consuming. Running Stryker on the repository took more than four minutes, whereas running it only on the auth and order logic with coverageAnalysis perTest took about 28 seconds. If I were to use this in a DevOps it would only make sense to run mutation testing only on critical files or on important PR changes and not the entire repo.

Also, I learned that it is unnecessary to eliminate every mutant. There were some surviving mutants, but the effort of killing them wouldn’t benefit as much as the time spent. Not to mention trying to get a 100 percent mutation score would force me to write tests that would probably break. So I believe that 80-85% is good enough.

