<img src="./banner.svg" width="100%" alt="Joshika Sunku — AI, Machine Learning and Data Science">

<p align="center"><strong>Hi, I’m Joshika.</strong> I study AI and machine learning, and I like working with messy data.<br>I’m especially curious about what happens when people describe the same thing in different ways.</p>

<p align="center"><a href="https://github.com/24Sjoshika/OceanSentinel">Explore OceanSentinel</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/joshika-sunku-633476288/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:joshikasunku@gmail.com">Email me</a></p>

<h2>OceanSentinel &nbsp;·&nbsp; When do two reports mean one incident?</h2>

<p>Imagine someone reports a flooded road near a pier. Five minutes later, someone else describes water outside the shops by the jetty in another language. Should the map show one marker or two?</p>

<img src="./incidents.svg" width="100%" alt="OceanSentinel reads reports, groups them by incident and estimates severity.">

<p>OceanSentinel compares the meaning of each report with its location and time. Once reports are grouped, a logistic regression model estimates severity from the hazard type, the number of reports and how quickly new ones arrive.</p>

<blockquote><p><strong>84.4% balanced accuracy</strong> on 400 held-out, simulated incidents. The prototype learned patterns in synthetic data. Its performance on real coastal events is still an open question.</p></blockquote>

<p><a href="https://github.com/24Sjoshika/OceanSentinel/blob/main/ml/train.py">Read the training code ↗</a> &nbsp; · &nbsp; <a href="https://github.com/24Sjoshika/OceanSentinel/blob/main/ml/severity.csv">Inspect the dataset ↗</a></p>

<details>
<summary><strong>Why location and time matter</strong></summary>

<p>Two people can describe the same flood in different languages. Two similar messages can also refer to separate floods along the same coast. OceanSentinel uses distance and timing alongside meaning to help distinguish those cases. Splitting one event can inflate the incident count, while merging two can hide a hazard.</p>

</details>

<h2>Other things I’ve built</h2>

<p><strong>AGENTPASS</strong> &nbsp; · &nbsp; FastAPI, PostgreSQL, Redis<br>
How much freedom should an AI agent have with a budget? I built checks for payment intent and spending limits, then tested transactions in PayPal Sandbox.</p>

<p><strong>Study Habit Analyzer</strong> &nbsp; · &nbsp; Python, scikit-learn, Flask<br>
I trained a random forest to estimate productivity from study habits and built an app that suggests study sessions and breaks.</p>

<hr>

<p align="center"><strong>Learning more about multilingual NLP and model evaluation.</strong><br>Have a dataset or a tricky example I should try? <a href="mailto:joshikasunku@gmail.com">Send it my way.</a></p>
