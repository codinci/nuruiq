# 10. Answers from a local language model

Status: accepted, January 2027.

## Context

Readers want to ask a question, and not only search for words. A language model can read passages and answer. It can also invent, misread, or follow an instruction that somebody hid in a document. No paid service may be needed, and the development machine has a graphics card with 4 GB.

## Decision

**The model reads passages that the reader may see, and nothing else.** They come from the same search index, with the same rule inside the question ([ADR 8](0008-roles-and-search.md)). After the model has replied, the engine checks in PostgreSQL that the reader may still see every document that was used, in the same revision.

**The reader gets the words of the document, and never those of the model.** The model only chooses. It copies the sentence that answers the question, and the engine looks for that sentence in the passages and shows the one that is there. The model also writes its own short answer. Nobody sees it, but if it has a number that the quote, the title and the headings do not have, the model misread something, and there is no answer.

**It may say that it does not know**, and the page then leads to the search.

**The model runs in its own container without a route out.** Ollama serves it. Another container downloads it, and never sees a document. The model has no tools and no secrets.

**It answers one question at a time.** Others are told to come back, instead of waiting.

**Passages are found by words alone**, without vectors. In our measurements the right page was among the five passages nearly always ([results](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md)).

## Alternatives

- **Show the sentence of the model, if its numbers are in the quote.** We built that first. Three reviews found more and more sentences that passed and said something else, such as 5% for −5%, or 5 million for "5 cases per million". No list of such cases is ever complete.
- **Take the most similar sentence, if the copy is not exact.** "Approved" and "not approved" are nearly the same words. If a copy could be either of two sentences, there is no answer.
- **The model names numbered sentences.** It cannot misquote then. But the small models we tried named wrong ones, and answered questions that the reports do not answer.
- **Only accept an exact copy.** Models repair small mistakes and leave out footnotes, so many right answers were refused.
- **A vector index.** One more model, more memory, and a third copy of restricted text. Worth it when questions and reports use different words, or languages.
- **A paid service.** Better answers, but documents would leave the installation. The engine has one small class for the model, so an adopter can add one.
- **Ollama on the host.** Nothing would keep it from the internet, and every other program could use it.

## Consequences

- Every word and number of an answer is from a document. That does **not** prove that it answers the question. The page says so.
- The answer is in the language of the report, and a row of a table can be hard to understand alone. The link leads to its page.
- An answer takes about half a minute on the development machine. It was not tried without a graphics card, and probably takes longer there than the 90 seconds that the engine waits.
- Figures that the engine has already read are not used for answers yet.
- It needs about 11 GB of disk and 3 GB of memory, so the profile `ai` is off by default.
