# 10. Answers from a local language model

Status: accepted, January 2027.

## Context

Readers want to ask a question, and not only search for words. A language model can read passages and answer. It can also invent, misread, or follow an instruction that somebody hid in a document. No paid service may be needed, and the development machine has a graphics card with 4 GB.

## Decision

**The model reads passages that the reader may see, and nothing else.** They come from the same search index, with the same rule inside the question ([ADR 8](0008-roles-and-search.md)). After the model has replied, the engine checks in PostgreSQL that the reader may still see every document that was used, in the same revision.

**Nothing that the model writes is taken on trust.** For each statement it has to copy the sentence that proves it. The engine looks for that sentence in the passages and shows the one from the document, never the copy. Every number in the statement must be in that sentence, or in the title or headings above it, with the same sign, percent sign and words such as "million". If one statement fails, there is no answer at all.

**It may say that it does not know**, and the page then leads to the search.

**The model runs in its own container without a route out.** Ollama serves it. Another container downloads it, and never sees a document. The model has no tools and no secrets.

**It answers one question at a time.** Others are told to come back, instead of waiting.

**Passages are found by words alone**, without vectors. In our measurements the right page was among the five passages nearly always ([results](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md)).

## Alternatives

- **The model names numbered sentences.** It cannot misquote then. But the small models we tried named wrong ones, and answered questions that the reports do not answer.
- **Only accept an exact copy.** Models repair small mistakes and leave out footnotes, so many right answers were refused.
- **A vector index.** One more model, more memory, and a third copy of restricted text. Worth it when questions and reports use different words, or languages.
- **A paid service.** Better answers, but documents would leave the installation. The engine has one small class for the model, so an adopter can add one.
- **Ollama on the host.** Nothing would keep it from the internet, and every other program could use it.

## Consequences

- The check proves that the quote is real and the numbers are in it. It does **not** prove that the quote answers the question, or that the words of the statement are right. The page says so and always shows the quote.
- Other units, such as hectares, are not compared, and number words only in English. What is ambiguous is refused, so some right answers are lost.
- An answer takes about half a minute on the development machine. It was not tried without a graphics card, and probably takes longer there than the 90 seconds that the engine waits.
- Figures that the engine has already read are not used for answers yet.
- It needs about 11 GB of disk and 3 GB of memory, so the profile `ai` is off by default.
