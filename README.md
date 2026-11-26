# Exploring-NYC-Public-School-Test-Result-Scores
Used data manipulation and summary statistics to analyze test scores across New York City's public schools

## NYC Public School SAT Results: Top Math Schools, Top 10 Overall & Borough Variation | Python, pandas

Analysed SAT results for New York City public schools to find which schools score highest in math, which ten score highest overall and which borough has the widest spread in combined scores.

# CONTEXT
School test results matter to parents, policymakers and researchers. The brief was to turn a school-level table of average math, reading and writing scores into three clear answers.

# MY ROLE
I wrote the filtering, sorting and grouped statistics.

# WHAT I DID
• Filtered for schools with an average math score of at least 80% of the 800-point maximum (640) and ranked them: 10 schools, led by Stuyvesant High School at 754
• Created a combined SAT score per school (math plus reading plus writing) and ranked the top 10
• Grouped by borough to compute school count, mean and standard deviation of the combined score
• Selected the borough with the largest standard deviation, formatted it as a one-row table and rounded to 2 decimals

# RESULTS
• 10 schools reached 640 or more in math, from 754 down to 641
• Top overall school: Stuyvesant High School with a combined score of 754
• Largest spread in combined SAT: Manhattan, std 230.29, mean 1340.13, across 89 schools
• Largest average SAT: Staten Island, mean 1439 across 10 schools

# TECH STACK
Python, pandas (filtering, sorting, groupby, agg)
