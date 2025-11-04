# Statistics-Easy
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Statistics Study Guide Infographic</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F0F8FF;
            color: #00407A;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 400px;
        }
        @media (max-width: 768px) {
            .chart-container {
                height: 300px;
                max-height: 350px;
            }
        }
        .stat-card {
            background-color: #0074D9;
            color: white;
            padding: 1.5rem;
            border-radius: 0.5rem;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            text-align: center;
        }
        .stat-card h3 {
            font-size: 1.125rem;
            font-weight: 600;
            color: #F0F8FF;
        }
        .stat-card p {
            font-size: 2.25rem;
            font-weight: 700;
            line-height: 1.2;
        }
        .term-item {
            border-bottom: 1px solid #7FDBFF;
        }
        .term-item:last-child {
            border-bottom: none;
        }
        dt {
            font-weight: 700;
            color: #00407A;
        }
        dd {
            margin-left: 1.5rem;
            margin-bottom: 1rem;
            color: #333;
        }
    </style>
</head>
<body class="antialiased">

    <header class="bg-[#00407A] text-white p-4 shadow-lg sticky top-0 z-50">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center">
            <h1 class="text-3xl font-bold">Your Statistics Study Guide</h1>
            <nav class="flex flex-wrap justify-center gap-x-4 gap-y-2 mt-4 md:mt-0">
                <a href="#intro" class="hover:text-[#7FDBFF] transition-colors">Start Here</a>
                <a href="#descriptive" class="hover:text-[#7FDBFF] transition-colors">Describing Data</a>
                <a href="#inferential" class="hover:text-[#7FDBFF] transition-colors">Inferences</a>
                <a href="#patterns" class="hover:text-[#7FDBFF] transition-colors">Patterns</a>
                <a href="#probability" class="hover:text-[#7FDBFF] transition-colors">Probability</a>
                <a href="#decisions" class="hover:text-[#7FDBFF] transition-colors">Decisions</a>
                <a href="#terms" class="hover:text-[#7FDBFF] transition-colors">Terminology</a>
            </nav>
        </div>
    </header>

    <main class="max-w-7xl mx-auto p-4 md:p-8">
        
        <section id="intro" class="my-8">
            <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                <h2 class="text-3xl font-bold text-[#0074D9] mb-4">What is Statistics? (Imagine You're a Detective!)</h2>
                <p class="text-lg text-gray-700 leading-relaxed">
                    You asked for an explanation like you're a 5th grader, so here it is!
                </p>
                <p class="text-lg text-gray-700 leading-relaxed mt-4">
                    Imagine your class is a big mystery. You want to know things like, "What's the most common hair color?" or "Does eating breakfast *really* help people get better grades?"
                </p>
                <p class="text-lg text-gray-700 leading-relaxed mt-4">
                    Statistics is just being a <strong class="text-[#0074D9]">number detective</strong>.
                </p>
                <ul class="list-disc list-inside mt-4 space-y-2 text-gray-700 text-lg">
                    <li><strong>You collect clues:</strong> This is <strong class="text-[#0074D9]">data</strong>. You might write down everyone's hair color or their grade on the last test.</li>
                    <li><strong>You organize your clues:</strong> You put all the "brown hair" clues in one pile and "blonde hair" in another. This is <strong class="text-[#0074D9]">summarizing data</strong>.</li>
                    <li><strong>You look for patterns:</strong> You notice that most of the kids who got an 'A' also said they ate breakfast. That's <strong class="text-[#0074D9]">identifying a relationship</strong>.</li>
                    <li><strong>You make a smart guess:</strong> You might not be able to ask *every* 5th grader in the world, but by looking at your class, you can make a good guess (an <strong class="text-[#0074D9]">inference</strong>) about all 5th graders.</li>
                    <li><strong>You solve the mystery:</strong> You can say, "It looks very likely that eating breakfast helps students do better!" This is <strong class="text-[#0074D9]">decision-making</strong>.</li>
                </ul>
                <p class="text-lg text-gray-700 leading-relaxed mt-4">
                    That's it! Statistics is the set of rules and tools detectives use to turn clues (data) into answers. This guide will show you how to use those tools.
                </p>
            </div>
        </section>

        <section id="descriptive" class="my-16">
            <h2 class="text-4xl font-bold text-center mb-8">Part 1: Summarizing & Describing Data</h2>
            <div class="bg-white rounded-lg shadow-xl p-6 md:p-8 mb-8">
                <p class="text-lg text-gray-700 leading-relaxed">
                    This is the first job of a statistician. Before you can make any guesses, you have to understand the data you *do* have. This is called <strong class="text-[#0074D9]">Descriptive Statistics</strong>. We use it to paint a picture of our data. Let's imagine we have test scores for a class of 30 students.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                <div class="stat-card">
                    <h3>Mean (The Average)</h3>
                    <p>81.5</p>
                    <span class="text-sm opacity-80">(Sum of all scores) / (Number of students)</span>
                </div>
                <div class="stat-card">
                    <h3>Median (The Middle)</h3>
                    <p>84.0</p>
                    <span class="text-sm opacity-80">(The score exactly in the middle of the list)</span>
                </div>
                <div class="stat-card">
                    <h3>Mode (The Most Frequent)</h3>
                    <p>91.0</p>
                    <span class="text-sm opacity-80">(The score that showed up more than any other)</span>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                    <h3 class="text-2xl font-bold text-center mb-4">How are the scores spread out? (Distribution)</h3>
                    <p class="text-gray-700 leading-relaxed mb-4">
                        A <strong class="text-[#0074D9]">Histogram</strong> is perfect for this. It groups scores into "bins" (like 70-75, 76-80, etc.) and shows how many students landed in each bin. This tells us the *shape* of our data. Here, we see a big cluster of students in the 81-90 range.
                    </p>
                    <div class="chart-container">
                        <canvas id="histogramChart"></canvas>
                    </div>
                </div>
                
                <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                    <h3 class="text-2xl font-bold text-center mb-4">What's the composition of grades?</h3>
                    <p class="text-gray-700 leading-relaxed mb-4">
                        A <strong class="text-[#0074D9]">Pie Chart</strong> (or Donut Chart) is great for showing <strong class="text-[#0074D9]">proportions</strong>, or "parts of a whole." Here, we can quickly see what percentage of the class got an A, B, C, or lower. This helps us understand the class's overall performance at a glance.
                    </p>
                    <div class="chart-container">
                        <canvas id="gradePieChart"></canvas>
                    </div>
                </div>
            </div>
        </section>

        <section id="inferential" class="my-16">
            <h2 class="text-4xl font-bold text-center mb-8">Part 2: Making Inferences & Predictions</h2>
            <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    This is where the real detective work begins. It's called <strong class="text-[#0074D9]">Inferential Statistics</strong>. We almost *never* have all the data (like the test scores of *every* student in the country). We only have a small piece, called a <strong class="text-[#0074D9]">Sample</strong>.
                </p>
                <p class="text-lg text-gray-700 leading-relaxed">
                    Our goal is to use that small sample to make an educated guess (an <strong class="text-[#0074D9]">inference</strong>) about the giant, unseen group (the <strong class="text-[#0074D9]">Population</strong>). This process involves hypothesis testing, finding p-values, and creating confidence intervals to say how "sure" we are of our guess.
                </p>
                <h3 class="text-2xl font-bold text-center my-6">The Process of Inference (Simplified)</h3>
                <div class="flex flex-col md:flex-row flex-wrap justify-around items-center space-y-4 md:space-y-0 text-center">
                    <div class="flex flex-col items-center p-4">
                        <div class="w-32 h-32 rounded-full bg-[#00407A] text-white flex items-center justify-center text-lg font-bold shadow-lg">Population</div>
                        <p class="w-48 mt-2 text-sm text-gray-600">(All students in the country)</p>
                    </div>
                    <div class="text-4xl font-bold text-[#0074D9] transform rotate-90 md:rotate-0">→</div>
                    <div class="flex flex-col items-center p-4">
                        <div class="w-24 h-24 rounded-full bg-[#0074D9] text-white flex items-center justify-center text-lg font-bold shadow-lg">Sample</div>
                        <p class="w-48 mt-2 text-sm text-gray-600">(We take a random, fair sample. E.g., 500 students)</p>
                    </div>
                    <div class="text-4xl font-bold text-[#0074D9] transform rotate-90 md:rotate-0">→</div>
                    <div class="flex flex-col items-center p-4">
                        <div class="w-32 h-32 rounded-lg bg-[#7FDBFF] text-[#00407A] flex items-center justify-center text-lg font-bold shadow-lg p-2">Analyze Sample</div>
                        <p class="w-48 mt-2 text-sm text-gray-600">(We find the sample's average score is 81.5)</p>
                    </div>
                    <div class="text-4xl font-bold text-[#0074D9] transform rotate-90 md:rotate-0">→</div>
                    <div class="flex flex-col items-center p-4">
                        <div class="w-32 h-32 rounded-lg border-4 border-dashed border-[#0074D9] text-[#00407A] flex items-center justify-center text-lg font-bold p-2">Infer Parameter</div>
                        <p class="w-48 mt-2 text-sm text-gray-600">("We are 95% confident the *true* average for all students is between 79.5 and 83.5")</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="patterns" class="my-16">
            <h2 class="text-4xl font-bold text-center mb-8">Part 3: Identifying Patterns & Relationships</h2>
            <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    Remember our breakfast mystery? This is how we solve it. We want to know if two things (called <strong class="text-[#0074D9]">variables</strong>) are related. Does "Hours Studied" affect "Test Score"?
                </p>
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    A <strong class="text-[#0074D9]">Scatter Plot</strong> is the best tool for this. Each dot represents one student. Its horizontal position (x-axis) is how many hours they studied, and its vertical position (y-axis) is their score.
                </p>
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    The chart below shows a <strong class="text-[#0074D9]">positive correlation</strong>: as one variable goes up, the other tends to go up too. A <strong class="text-[#0074D9]">negative correlation</strong> would slope downwards. No pattern at all means <strong class="text-[#0074D9]">no correlation</strong>. This is the foundation of <strong class="text-[#0074D9]">Regression Analysis</strong>, which tries to create a formula to predict one variable from the other.
                </p>
                <div class="chart-container">
                    <canvas id="scatterPlot"></canvas>
                </div>
            </div>
        </section>

        <section id="probability" class="my-16">
            <h2 class="text-4xl font-bold text-center mb-8">Part 4: Understanding Uncertainty & Chance</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                    <h3 class="text-2xl font-bold text-center mb-4">The Foundation: Probability</h3>
                    <p class="text-gray-700 leading-relaxed mb-4">
                        <strong class="text-[#0074D9]">Probability</strong> is the language we use to describe uncertainty. It's a number between 0 (impossible) and 1 (certain) that says how likely something is to happen.
                    </p>
                    <p class="text-gray-700 leading-relaxed mb-4">
                        A simple coin flip is the classic example. There are two possible outcomes (Heads, Tails), and each is equally likely. So, the probability of Heads is 1 out of 2, or 0.5 (50%).
                    </p>
                    <p class="text-gray-700 leading-relaxed mb-4">
                        We use probability to answer questions like:
                    </p>
                    <ul class="list-disc list-inside space-y-2 text-gray-700">
                        <li>What are the chances of rolling two 6s on a pair of dice?</li>
                        <li>If 10% of a population has a disease, what's the chance a random person has it?</li>
                        <li>How likely is it that our sample *just happened* to look this way by pure chance? (This is the basis of the p-value!)</li>
                    </ul>
                </div>
                <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                    <h3 class="text-2xl font-bold text-center mb-4">Visualizing a Simple Probability</h3>
                    <p class="text-gray-700 leading-relaxed mb-4">
                        Just like with descriptive stats, a <strong class="text-[#0074D9]">Pie Chart</strong> can perfectly show the <strong class="text-[#0074D9]">probability distribution</strong> for a simple event like a coin flip. The "whole" (the entire circle) represents all possible outcomes.
                    </p>
                    <div class="chart-container h-80 max-h-96">
                        <canvas id="probabilityPieChart"></canvas>
                    </div>
                </div>
            </div>
        </section>

        <section id="decisions" class="my-16">
            <h2 class="text-4xl font-bold text-center mb-8">Part 5 & 6: Critical Thinking & Decision-Making</h2>
            <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    This is the "so what?" of statistics. Why do we do all this? To make better, data-driven decisions and to think critically about claims we hear every day.
                </p>
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    <strong class="text-[#0074D9]">Example: A/B Testing.</strong> A company wants to know if their new website design (Design B) is better than the old one (Design A).
                </p>
                <ul class="list-disc list-inside space-y-2 text-gray-700 mb-4">
                    <li>They show Design A to 1,000 random visitors and 100 of them sign up (a 10% conversion rate).</li>
                    <li>They show Design B to 1,000 other random visitors and 130 of them sign up (a 13% conversion rate).</li>
                </ul>
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    <strong class="text-[#0074D9]">The Question:</strong> Is Design B *really* better? Or did they just get lucky with that group of 1,000 people?
                </p>
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    <strong class="text-[#0074D9]">The Statistical Answer:</strong> We use an <strong class="text-[#0074D9]">inferential test</strong> (like a "two-proportion z-test") to find the <strong class="text-[#0074D9]">p-value</strong>. This p-value tells us the probability of seeing a difference this big (or bigger) *if the designs were actually the same*.
                </p>
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    If the p-value is very low (e.g., 0.02), we conclude: "It's very unlikely this was a fluke. We have statistically significant evidence that Design B is better."
                </p>
                <p class="text-lg text-gray-700 font-bold mb-4">
                    <strong class="text-[#0074D9]">The Decision:</strong> The company switches to Design B, confident that data (not just a guess) supports the change.
                </p>
                <div class="chart-container">
                    <canvas id="abTestChart"></canvas>
                </div>
            </div>
        </section>

        <section id="terms" class="my-16">
            <h2 class="text-4xl font-bold text-center mb-8">Meticulous Terminology List</h2>
            <div class="bg-white rounded-lg shadow-xl p-6 md:p-8">
                <p class="text-lg text-gray-700 leading-relaxed mb-4">
                    Here is a foundational list of key terms. Use the search bar to filter the list instantly. I've included a robust starting set; your textbooks will help you expand this to 200 and beyond!
                </p>
                <input type="text" id="termSearch" placeholder="Search for a term (e.g., 'p-value', 'mean', 'regression')" class="w-full p-3 border border-[#0074D9] rounded-lg shadow-inner focus:outline-none focus:ring-2 focus:ring-[#0074D9]">
                
                <div id="termList" class="h-96 overflow-y-scroll mt-6 pr-4">
                    <dl>
                        <div class="term-item py-2">
                            <dt>Alpha (α)</dt>
                            <dd>The significance level in a hypothesis test. It's the probability of making a Type I Error (rejecting a true null hypothesis). Common values are 0.05, 0.01, or 0.10.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Alternative Hypothesis (H<sub>a</sub> or H<sub>1</sub>)</dt>
                            <dd>The hypothesis that the researcher is trying to provide evidence for; it's the opposite of the null hypothesis. E.g., "The mean is *not* equal to 50" or "The mean is *greater than* 50."</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Bar Chart</dt>
                            <dd>A graph that uses rectangular bars to represent the frequencies or values of categorical data.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Bias</dt>
                            <dd>A systematic error in a study that leads to an incorrect estimate of a parameter or relationship. E.g., sampling bias, measurement bias.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Bimodal Distribution</dt>
                            <dd>A distribution with two distinct peaks (modes).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Categorical Data</dt>
                            <dd>Data that can be sorted into categories, such as hair color, brand name, or yes/no. (Also called Qualitative Data).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Central Limit Theorem (CLT)</dt>
                            <dd>A fundamental theorem stating that the sampling distribution of the sample mean (x̄) will be approximately normal, regardless of the population's shape, as long as the sample size (n) is large enough (usually n ≥ 30).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Chi-Square Test (χ²)</dt>
                            <dd>An inferential test used to determine if there is a significant association between two categorical variables (Test for Independence) or if observed frequencies differ from expected frequencies (Goodness-of-Fit Test).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Confidence Interval (CI)</dt>
                            <dd>A range of values calculated from sample data that is likely to contain the true population parameter. E.g., "We are 95% confident the true mean is between 10 and 12."
                            <br>Formula (for mean, z): `x̄ ± z*(σ/√n)`
                            <br>Formula (for mean, t): `x̄ ± t*(s/√n)`</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Confounding Variable</dt>
                            <dd>A variable, other than the explanatory variable, that is related to *both* the explanatory and response variables, making it difficult to isolate the true effect. (Also called a lurking variable).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Continuous Data</dt>
                            <dd>Quantitative data that can take on any value within a range. E.g., height, temperature, time. (Compare to Discrete Data).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Correlation (r)</dt>
                            <dd>A measure of the strength and direction of a *linear* relationship between two quantitative variables. 'r' is always between -1 (perfect negative) and +1 (perfect positive). An 'r' near 0 means no linear relationship.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Data</dt>
                            <dd>Information collected from observations, counts, measurements, or responses.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Degrees of Freedom (df)</dt>
                            <dd>The number of values in a calculation that are free to vary. It's a key component in t-distributions and chi-square distributions. For a 1-sample t-test, `df = n - 1`.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Dependent Variable</dt>
                            <dd>The response variable (y-axis) in a regression analysis; it's the variable you are trying to predict.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Descriptive Statistics</dt>
                            <dd>The branch of statistics focused on organizing, summarizing, and displaying data. (E.g., mean, median, histogram).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Discrete Data</dt>
                            <dd>Quantitative data that can only take on specific, countable values. E.g., number of siblings, number of cars. (Compare to Continuous Data).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Experiment</dt>
                            <dd>A study in which a treatment is deliberately imposed on subjects to observe their responses. Only a well-designed experiment can determine cause-and-effect.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Explanatory Variable</dt>
                            <dd>The independent variable (x-axis) in a regression analysis; it's the variable used to make predictions.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Histogram</dt>
                            <dd>A bar graph showing the frequency distribution of quantitative data.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Hypothesis Test</dt>
                            <dd>A statistical procedure used to determine whether a claim about a population parameter is supported by the sample data.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Independent Variable</dt>
                            <dd>See Explanatory Variable.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Inferential Statistics</dt>
                            <dd>The branch of statistics focused on using sample data to draw conclusions (inferences) about a larger population.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Interquartile Range (IQR)</dt>
                            <dd>A measure of variability, resistant to outliers.
                            <br>Formula: `IQR = Q3 - Q1` (where Q3 is the 75th percentile and Q1 is the 25th percentile).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Margin of Error (ME)</dt>
                            <dd>The "plus or minus" part of a confidence interval. It represents the maximum likely difference between the sample statistic and the population parameter.
                            <br>Formula (for mean, z): `ME = z*(σ/√n)`</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Mean (μ for population, x̄ for sample)</dt>
                            <dd>The average of a dataset.
                            <br>Formula: `x̄ = (Σx) / n` (Sum of all values divided by the number of values).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Median</dt>
                            <dd>The middle value in a dataset when it is ordered from least to greatest. It is resistant to outliers.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Mode</dt>
                            <dd>The value that occurs most frequently in a dataset.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Normal Distribution</dt>
                            <dd>A symmetric, bell-shaped distribution defined by its mean (μ) and standard deviation (σ). Many natural phenomena follow this distribution.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Null Hypothesis (H<sub>0</sub>)</dt>
                            <dd>The "status quo" or "no effect" hypothesis. It's the claim that is assumed to be true until evidence suggests otherwise. E.g., "The mean is equal to 50."</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Observational Study</dt>
                            <dd>A study in which researchers observe and measure variables without imposing any treatment. Cannot determine cause-and-effect.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Outlier</dt>
                            <dd>A data point that is significantly different from other observations. Can be identified using the 1.5*IQR rule.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>p-value</dt>
                            <dd>The probability of observing a sample statistic as extreme as (or more extreme than) the one obtained, *assuming the null hypothesis is true*. A small p-value (e.g., < 0.05) provides evidence *against* the null hypothesis.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Parameter</dt>
                            <dd>A numerical description of a *population* characteristic. (E.g., population mean μ). We usually estimate this.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Population</dt>
                            <dd>The entire group of individuals or objects about which information is desired.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Probability</dt>
                            <dd>A number between 0 and 1 that describes the likelihood of an event occurring.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Quantitative Data</dt>
                            <dd>Data that consists of numbers representing counts or measurements. (E.g., height, age, score).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Random Sample</dt>
                            <dd>A sample in which every member of the population has an equal chance of being selected. This is crucial for making valid inferences.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Range</dt>
                            <dd>A simple measure of variability.
                            <br>Formula: `Range = Maximum value - Minimum value`.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Regression Line (Line of Best Fit)</dt>
                            <dd>A line that describes how a response variable (y) changes as an explanatory variable (x) changes.
                            <br>Formula: `ŷ = b₀ + b₁x` (where ŷ is the predicted y, b₀ is the y-intercept, and b₁ is the slope).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Residual</dt>
                            <dd>The difference between an observed value of y and the value predicted by the regression line (ŷ).
                            <br>Formula: `Residual = y - ŷ`</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Response Variable</dt>
                            <dd>See Dependent Variable.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Sample</dt>
                            <dd>A subset of the population from which data is actually collected.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Sampling Distribution</dt>
                            <dd>The probability distribution of a statistic (like x̄ or p̂) if you were to take all possible samples of a given size from a population.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Scatter Plot</dt>
                            <dd>A graph of plotted points that shows the relationship between two quantitative variables.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Significance Level</dt>
                            <dd>See Alpha (α).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Skewed Distribution</dt>
                            <dd>A distribution that is not symmetric. Skewed Left (negatively skewed) has a long tail to the left. Skewed Right (positively skewed) has a long tail to the right.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Standard Deviation (σ for population, s for sample)</dt>
                            <dd>The most common measure of variability. It describes the typical distance a data point is from the mean. It's the square root of the variance.
                            <br>Formula (sample): `s = √[ Σ(x - x̄)² / (n - 1) ]`</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Standard Error (SE)</dt>
                            <dd>The standard deviation of a *sampling distribution*. It measures the variability of a statistic (like x̄).
                            <br>Formula (for x̄): `SE = σ/√n` (or `s/√n` if σ is unknown).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Statistic</dt>
                            <dd>A numerical description of a *sample* characteristic. (E.g., sample mean x̄). We calculate this from data.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>t-Distribution</dt>
                            <dd>A probability distribution that is similar to the normal distribution but has heavier tails. It is used when the population standard deviation (σ) is unknown and we must use the sample standard deviation (s). Its shape depends on degrees of freedom (df).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Type I Error</dt>
                            <dd>Rejecting the null hypothesis (H<sub>0</sub>) when it is actually true. The probability of this is α.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Type II Error</dt>
                            <dd>Failing to reject the null hypothesis (H<sub>0</sub>) when it is actually false. The probability of this is β (beta).</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Variable</dt>
                            <dd>A characteristic that can vary among individuals in a sample or population.</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>Variance (σ² for population, s² for sample)</dt>
                            <dd>A measure of variability. It is the average of the squared deviations from the mean.
                            <br>Formula (sample): `s² = Σ(x - x̄)² / (n - 1)`</dd>
                        </div>
                        <div class="term-item py-2">
                            <dt>z-score</dt>
                            <dd>A standardized value that indicates how many standard deviations a data point (x) is from its mean (μ).
                            <br>Formula: `z = (x - μ) / σ`</dd>
                        </div>
                    </dl>
                </div>
            </div>
        </section>

    </main>

    <footer class="text-center p-8 mt-12 border-t border-[#7FDBFF]">
        <p class="text-[#00407A] opacity-75">Good luck with your studies! You've got this.</p>
    </footer>

    <script>
        window.addEventListener('DOMContentLoaded', () => {

            const tooltipCallback = {
                plugins: {
                    tooltip: {
                        callbacks: {
                            title: function(tooltipItems) {
                                const item = tooltipItems[0];
                                let label = item.chart.data.labels[item.dataIndex];
                                if (Array.isArray(label)) {
                                  return label.join(' ');
                                } else {
                                  return label;
                                }
                            }
                        }
                    }
                }
            };

            if (document.getElementById('histogramChart')) {
                const ctx = document.getElementById('histogramChart').getContext('2d');
                new Chart(ctx, {
                    type: 'bar',
                    data: {
                        labels: ['<70', '71-75', '76-80', '81-85', '86-90', '91-95', '96-100'],
                        datasets: [{
                            label: 'Number of Students',
                            data: [2, 3, 5, 7, 8, 4, 1],
                            backgroundColor: '#0074D9',
                            borderColor: '#00407A',
                            borderWidth: 1
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        ...tooltipCallback,
                        scales: {
                            y: {
                                beginAtZero: true,
                                title: { display: true, text: 'Frequency (Students)' }
                            },
                            x: {
                                title: { display: true, text: 'Test Score Bins' }
                            }
                        }
                    }
                });
            }

            if (document.getElementById('gradePieChart')) {
                const ctx = document.getElementById('gradePieChart').getContext('2d');
                new Chart(ctx, {
                    type: 'pie',
                    data: {
                        labels: ['A (90-100)', 'B (80-89)', 'C (70-79)', ['D/F (<70)', '(Needs Improvement)']],
                        datasets: [{
                            label: 'Grade Composition',
                            data: [5, 15, 8, 2],
                            backgroundColor: [
                                '#0074D9',
                                '#7FDBFF',
                                '#00407A',
                                '#BDBDBD' 
                            ],
                            hoverOffset: 4
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        ...tooltipCallback
                    }
                });
            }
            
            if (document.getElementById('scatterPlot')) {
                const ctx = document.getElementById('scatterPlot').getContext('2d');
                new Chart(ctx, {
                    type: 'scatter',
                    data: {
                        datasets: [{
                            label: 'Student (Hours Studied vs. Score)',
                            data: [
                                {x: 1, y: 65}, {x: 0, y: 58}, {x: 3, y: 80}, {x: 5, y: 92},
                                {x: 2, y: 75}, {x: 4, y: 88}, {x: 1.5, y: 70}, {x: 2.5, y: 78},
                                {x: 6, y: 95}, {x: 3, y: 82}, {x: 0.5, y: 60}, {x: 3.5, y: 85}
                            ],
                            backgroundColor: '#0074D9'
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        ...tooltipCallback,
                        scales: {
                            x: {
                                type: 'linear',
                                position: 'bottom',
                                title: { display: true, text: 'Hours Studied' }
                            },
                            y: {
                                title: { display: true, text: 'Test Score' }
                            }
                        }
                    }
                });
            }

            if (document.getElementById('probabilityPieChart')) {
                const ctx = document.getElementById('probabilityPieChart').getContext('2d');
                new Chart(ctx, {
                    type: 'pie',
                    data: {
                        labels: ['Heads (P=0.5)', 'Tails (P=0.5)'],
                        datasets: [{
                            data: [50, 50],
                            backgroundColor: ['#0074D9', '#7FDBFF'],
                            hoverOffset: 4
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        ...tooltipCallback
                    }
                });
            }

            if (document.getElementById('abTestChart')) {
                const ctx = document.getElementById('abTestChart').getContext('2d');
                new Chart(ctx, {
                    type: 'bar',
                    data: {
                        labels: ['Website Version'],
                        datasets: [
                            {
                                label: 'Design A (Old)',
                                data: [10], 
                                backgroundColor: '#7FDBFF',
                            },
                            {
                                label: 'Design B (New)',
                                data: [13],
                                backgroundColor: '#0074D9',
                            }
                        ]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        ...tooltipCallback,
                        scales: {
                            y: {
                                beginAtZero: true,
                                title: { display: true, text: 'Conversion Rate (%)' }
                            }
                        }
                    }
                });
            }

            const searchInput = document.getElementById('termSearch');
            const termList = document.getElementById('termList');
            const items = termList.querySelectorAll('div.term-item');

            searchInput.addEventListener('input', (e) => {
                const searchTerm = e.target.value.toLowerCase();
                items.forEach(item => {
                    const dt = item.querySelector('dt');
                    const dd = item.querySelector('dd');
                    const isVisible = dt.textContent.toLowerCase().includes(searchTerm) || 
                                      dd.textContent.toLowerCase().includes(searchTerm);
                    item.style.display = isVisible ? 'block' : 'none';
                });
            });

        });
    </script>
</body>
</html>
