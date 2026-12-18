# Lesson 1 — From a question to a data science project

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anacaballero/DataScience_Specialization_Python/blob/main/01-data-scientists-toolbox/01-data-scientists-toolbox.ipynb)

[Open the executed chapter notebook](01-data-scientists-toolbox.ipynb).

## Learning objectives

By the end of this lesson you should be able to:

- distinguish a business question from a measurable analytical question;
- identify observations, variables and a target population;
- explain the difference between describing, predicting and estimating an effect;
- follow a data science workflow and recognise common sources of error;
- calculate and interpret a small summary in Python.

## 1. What does a data scientist do?

Data science uses data, domain knowledge and computational methods to answer questions and support decisions. The work includes defining the problem, collecting and checking data, analysing it, communicating what it means and, sometimes, maintaining a system that makes predictions.

A useful analysis starts with a decision, not a model. Imagine that an online learning platform asks:

> “How can we improve course completion?”

That is a business question. It is important, but it does not yet specify what to measure, for whom, or over what period. A more precise descriptive question might be:

> “What proportion of learners who enrolled in the Python course in January completed it within 30 days?”

This version identifies a population, a time window and an outcome. Before calculating anything, we must still agree on what counts as an enrolment and what counts as completion.

**Why definitions matter:** if “completed” means watching the last video for one team and passing the final test for another, their completion rates are not measuring the same thing.

## 2. From a question to measurable variables

A **population** is the group about which we want to draw conclusions. A **sample** is the group for which we actually have data. An **observation** is the unit represented by one record, and a **variable** is a characteristic recorded for that unit.

For the course example:

| Concept | Example |
|---|---|
| Population | People who enrolled in the Python course in January |
| Observation | One learner's enrolment in the course |
| Variable | Whether that enrolment was completed within 30 days |
| Possible values | Completed or not completed |
| Metric | Number completed divided by number enrolled |

The unit matters: if one person enrolled twice, one row per enrolment is different from one row per person. Choosing the wrong unit can lead to double counting.

### Types of variables

A **numerical** variable represents a quantity, such as minutes spent studying. A **categorical** variable represents a group or label, such as subscription type. A variable can be stored as a number without being numerical in meaning: a learner ID is an identifier, not a measurement that should be averaged.

Missing values also need interpretation. If study time is missing, it does not necessarily mean zero minutes. It might mean the tracking system failed or the learner used an untracked device.

## 3. Different questions need different answers

| Question type | Example | What it can tell us |
|---|---|---|
| Descriptive | What was the completion rate? | What happened in the observed data |
| Exploratory | Which learner groups have different completion rates? | Patterns worth investigating |
| Inferential | What might the rate be in a wider population? | An estimate, with uncertainty and assumptions |
| Predictive | Which new learners are likely to complete? | A prediction, not necessarily a cause |
| Causal | Would sending a reminder increase completion? | An estimate of an intervention's effect under a suitable design and assumptions |

**Prediction is not causation.** Suppose learners who watch more videos complete courses more often. Video watching may be associated with completion, but motivated learners may both watch more videos and be more likely to finish. Motivation could be a **confounder**: a factor related to both the behaviour and the outcome. The association alone does not establish that forcing more video watching will improve completion.

A randomised experiment can help answer a causal question: randomly assign eligible learners to receive a reminder or not, define the outcome and measurement period in advance, and compare the groups. Randomisation reduces systematic differences between groups on average, but missing outcomes, noncompliance and poor implementation still require attention.

## 4. A practical workflow

### Step 1: Define the decision and the question

Ask who will use the answer, what decision it will inform and what a useful result would look like. Specify the population, outcome and time period.

### Step 2: Obtain relevant data

Identify sources such as enrolment records, learning activity and assessment results. Check whether the information covers the population and time period of interest. More data is not automatically better if it is incomplete, biased or unrelated to the decision.

### Step 3: Inspect and prepare it

Check column meanings, data types, duplicates, missing values and unexpected dates. Document changes. For example, investigate whether duplicate learner IDs indicate repeated enrolments or erroneous copies before deleting them.

### Step 4: Explore and analyse

Start with simple summaries and appropriate charts. Compare groups carefully and investigate unusual values. Use statistical models only when they help answer the question.

### Step 5: Validate and interpret

Ask whether the result makes sense, whether alternative explanations are plausible and whether the data supports the conclusion. For predictive models, evaluate on data not used to fit the model. For causal claims, examine the study design and its assumptions.

### Step 6: Communicate and act

Present the question, result, limitations and recommended action in language suitable for the audience. A decision-maker may need a concise conclusion; an analyst may also need code, definitions and checks.

### Step 7: Monitor when needed

If the analysis becomes part of a recurring report or product, check that data pipelines continue to work and that conclusions remain useful as circumstances change.

This is an iterative process. Discovering that dates are inconsistent may send you back to data preparation; finding that the question cannot be answered may lead you to revise the question or collect better data.

## 5. A first Python example

The example uses a small fictional dataset. Each dictionary represents one enrolment. A Boolean value, `True` or `False`, records completion within 30 days.

```python
enrolments = [
    {"learner": "A", "completed": True},
    {"learner": "B", "completed": False},
    {"learner": "C", "completed": True},
    {"learner": "D", "completed": True},
    {"learner": "E", "completed": False},
]

total = len(enrolments)
completed = sum(row["completed"] for row in enrolments)
completion_rate = completed / total

print(f"Completed: {completed} out of {total}")
print(f"Completion rate: {completion_rate:.0%}")
```

Output:

```text
Completed: 3 out of 5
Completion rate: 60%
```

Let's unpack the code:

1. `enrolments` is a list of dictionaries. Each dictionary contains a learner label and a completion value.
2. `len(enrolments)` counts the records: five enrolments.
3. The expression `row["completed"] for row in enrolments` reads the completion value from each record. In Python, Booleans can be summed: `True` contributes 1 and `False` contributes 0. The total is three.
4. `completed / total` gives 0.6. Formatting with `:.0%` displays this as 60%, rounded to zero decimal places.

**Interpretation:** three of these five fictional enrolments completed the course. This is a description of this small dataset. We cannot assume that 60% describes all learners or that it would remain the same for another month.

The example assumes every record has a valid Boolean completion value. Real data may contain missing or inconsistent values; those must be checked before computing the rate. An empty list would also cause division by zero.

### Run it yourself

Save the example in a file called `completion.py` and run it from a terminal:

```bash
python completion.py
```

Depending on your system, the command may be `python3 completion.py` or, on Windows, `py completion.py`. Alternatively, paste the code into a Python notebook cell and run it.

## 6. Common mistakes

- **Answering a different question:** a rate for all courses may not answer a question about a specific course.
- **Changing the denominator:** using active learners instead of all enrolled learners changes the metric.
- **Treating missing as zero:** no recorded activity is not always evidence of no activity.
- **Assuming correlation is causation:** a pattern can have alternative explanations.
- **Generalising too quickly:** a small or unrepresentative sample may not describe the broader population.
- **Ignoring the observation unit:** repeated enrolments and unique people are different things.

## 7. Practice

Try these before opening the solutions.

1. For the January course example, define the population, observation, outcome and time window.
2. A team reports that learners who receive reminders finish more often. Why does that not by itself prove that reminders cause completion?
3. Change learner B's completion value to `True`. Calculate the new completion rate by hand, then run the code to check it.
4. A dataset contains 100 enrolments: 50 completed, 40 did not and 10 have unknown completion status. Calculate the completion rate **among records with known status**. Why should the unknown records be reported?
5. The same learner enrolled in January and again in February. Explain why the number of learners and the number of enrolments can differ.

<details>
<summary>Show suggested answers</summary>

1. Population: January enrolments in the Python course; observation: one enrolment; outcome: completed or not; time window: within 30 days of enrolment. If the intended population is unique people rather than enrolments, the definition needs to change.
2. Learners who receive reminders may differ from those who do not. For example, the platform may target learners already at risk of dropping out. Compare groups using an appropriate experimental or observational design before making a causal claim.
3. Four of five completed: 4 / 5 = **80%**.
4. Among known records, 50 / 90 ≈ **55.6%**. The 10 unknown outcomes must be reported because they affect interpretation and could change the overall rate; they should not silently be treated as failures.
5. There are two enrolments but one unique learner. Counting rows measures enrolments; counting unique people answers a different question.

</details>

## Key takeaways

A good data science project starts with a clear decision and a measurable question. Define the population and observation unit, inspect the data, select methods suited to the question, and communicate both findings and limitations.
