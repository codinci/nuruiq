# M3: figures from documents

## A number is easy, its meaning is not

"Forest area rose by 500 ha to 4,000 ha, against a target of 6,000 ha." Three numbers, one of them is the forest area. The other two look the same to a program. So the hard part is not finding numbers but leaving them out.

You could list the words that spoil a figure: *target*, *planned*, *rose by*. The list never ends. The finder turns it round: it lists the harmless words, and any other word is a doubt. **An allowlist fails by asking too often. A blocklist fails in silence.**

The same mistake returned in a small place. One pattern recognises "in thousands" and "1000 ha". To avoid false alarms it got exceptions, and three times in a row a reviewer found a scale that an exception let through. The fourth version has no exceptions. It was also compared with all versions before it on thousands of made-up spellings: a new pattern must match whatever an old one did. When a fix needs a third fix, change the approach.

## Confidence is an order, not a probability

Each doubt takes a share of the confidence. The result puts figures in order and nothing more. To say "accepted figures are right in 95% of cases", you have to count. The names of the doubts matter more than the number, because they tell a person what to look at.

## Measuring without fooling yourself

- **Precision:** of what was found, how much is right? **Recall:** of what is there, how much was found? A stricter rule often raises the first and lowers the second, so one of them alone says little. Publish both.
- **The set that you develop with flatters you.** The finder found 88% there, 51% in a second set, and 31% in a third that it had never seen. Only the last number says something about new reports.
- **You can look at an unseen set once.** After that you know its mistakes, and every fix makes it part of the development. So the labels were written first, frozen with a hash, and run when the finder was finished.
- **The one who counts is also the one who wants a good number.** The first version of the scoring left out two mistakes: a figure with the wrong place did not count if it was optional, and a figure without its year counted as a repetition of the one that had it. Each rule had a good reason. A reviewer who had not written the finder saw that both only ever helped it.
- **The labels are opinions too.** Is the average of a rainy season a yearly rainfall? Write the rule down. A second person should label the same pages alone. Where the two differ, one of them made a mistake or the rule is not clear, so they look at it together, decide, and write the rule down.

## Two that disagree are two rows

A database invites you to make `(indicator, place, year)` unique. Then the second report overwrites the first, and nobody ever learns that they disagree. Here a conflict is a query, not an error. It compares the same measure, unit, place and period, ignores differences of up to 1%, which are mostly rounding, and names five at most.

It can also be a leak. "Another report says 600" tells a stranger that a restricted report exists. The engine does not know who is asking, so it tells the CMS everything, and the CMS decides for each viewer.

## Decisions of people must outlive the machine

Somebody can have a file read again, for example after the engine got better, and then all figures get new IDs. What a person decided has to find its figure again. It belongs to the document, the hash of the file and a *fingerprint* of the figure: its indicator, measure, value, unit, period, place, original text, quote and position. If any of these is read in another way, the decision no longer holds. That loses some decisions, but does not move one to another figure. The headings and the doubts are not part of it, although the person saw them too.

A network makes it harder. The engine stores a decision, its answer gets lost, the CMS sends it again. In between, somebody decided the opposite. Without an ID for each decision, the repeat would undo that.

## Always lock in the same order

Withdrawing a document locked the document, then its version. A decision locked the version, and needed the document later, because a foreign key locks the row it points to. Each waited for the other. No single test shows such a *deadlock*: you have to stop one side in the middle and start the other. The cure is one order for all: document, job, version, figures.

## Interview questions

1. Why is an allowlist of words safer here than a blocklist, and what does it cost?
2. A finder has 100% precision. Why can that be bad news?
3. When does a test set stop being one?
4. What does a hash of the labels prove, and what does it not prove?
5. Why is a conflict between two reports not an error?
6. How can "there is a conflict" be a leak?
7. How do you attach a decision of a person to data that is computed again?
8. What is the difference between "no figures" and "nobody looked", and where does it get lost?
9. How does a foreign key take part in a deadlock?
10. When should a worker retry for ever, and when should it stop at once?
11. What does a partial index leave out, and who has to keep its condition true?

## Exercises

1. **Add an indicator.** Add a measure to `environment.toml` in the engine. Which code did you have to change? If any, that is a defect.
2. **Fool the finder.** Write a sentence with a wrong figure that is accepted. Then write the test, and only then the fix.
3. **Be the second reader.** Label five pages of `evaluation/third` without looking at `labels.csv`, and compare. Who was right?
4. **Make it deadlock.** Remove the lock on the document in `review()` in `observation_store.py`. Which test fails, and after how long?
5. **Move the threshold.** Accept from 0.6 instead of 0.8 and run `python -m evaluation.measure`. How many more are accepted, and how many of those are wrong?
