# Selection Rules: Nonfiction Generalist Books

Status: **DRAFT v0.2**. These rules are still being worked out. Items marked **[OPEN]** are not decided yet.

## 0. Purpose

The goal is a large list of nonfiction **generalist** books, grouped by topic and subtopic.

- **Generalist** means a book written for an educated reader with no special training. It is not technical or academic.
- **Generalist does not mean mainstream.** Obscure, niche and out-of-print books are welcome.

The rules are written so that an AI can apply them one at a time and give a yes/no answer for each. Wherever possible a rule is a check, not a matter of taste.

---

## 1. Workflow (in order)

1. **Taxonomy first.** Agree on the topics and subtopics (`TAXONOMY.md`) before generating any books.
2. **Generate per subtopic.** Work on one subtopic at a time and apply every check in Section 2 to each candidate.
3. **Verify.** Confirm every entry against an outside source before it is accepted (Section 5).
4. **Deduplicate.** Each book appears once, under its primary subtopic.

---

## 2. Inclusion checks (a book must pass ALL of these)

| # | Check | Pass condition |
|---|-------|----------------|
| C1 | Nonfiction | It describes, explains or argues about the real world. Novels, poetry and fictionalised accounts fail. |
| C2 | General reader | Someone with no training in the field can follow it. It does not assume equations, jargon or prior coursework. |
| C3 | Read straight through | It is meant to be read cover to cover. Reference works, consulted manuals and exam prep fail. |
| C4 | Not mainly instructions | It is mostly explanation, argument or narrative, not step-by-step directions. (See the food exception in 3.4.) |
| C5 | Readable modern prose | It is in modern English or a modern English translation. See 3.3. |
| C6 | Real and verifiable | The title, author and first-publication year can be confirmed. See Section 5. |
| C7 | Book-length | It is a standalone book or a single essay collection. Articles, pamphlets under about 80 pages and anthologies of many authors fail. |

---

## 3. Specific rulings

### 3.1 Academic authors
- **Included** if the book is aimed at the general public. A test is whether a mainstream or trade publisher published it, or the publisher markets it to general readers.
- **Excluded** if it is a monograph, dissertation, textbook or edited academic volume, even when the subject is popular.

### 3.2 Always excluded
- Textbooks, monographs, journal-style edited volumes and exam prep.
- Technical manuals, programming books and professional handbooks.
- Dictionaries, encyclopedias, atlases and field guides.
- Pure how-to guides (DIY, fitness programmes and the like).

### 3.3 Language and age
- **Any original language is fine.** List the book by its English title and record the original language.
- **No archaic English.** A book written in English before **1900** is excluded unless a modernised edition exists. **[OPEN: confirm the 1900 cutoff]**
- An older book from another language is fine **if a modern English translation exists** (published 1950 or later). Record which translation.

### 3.4 Food and cooking (loose)
- Food writing is included: food history, food science, essays and memoir.
- A cookbook is included if a large share of it is prose meant to be read, such as essays, history or explanation, rather than a bare collection of recipes.
- A cookbook that is only recipes is excluded.

### 3.5 Self-help, business, productivity **[OPEN]**
- Proposed: include a book if it rests on real research, reporting or a sustained argument.
- Proposed: exclude a book that is mostly tips, frameworks or motivation.

### 3.6 Memoir and biography **[OPEN]**
- Proposed: include both, as their own topic area or placed under the subject they illuminate.

---

## 4. Controlling volume (instead of an influence test)

Influence is **not** required. There are far too many qualifying books, so volume is controlled this way:

- **Cap per subtopic:** a target of **10 to 20 books**. **[OPEN: confirm the numbers]**
- **Priority order when a subtopic has too many candidates:**
  1. Books that cover the subtopic well, rather than touching it in passing.
  2. Variety of angle, era and author background. Avoid five books making the same argument.
  3. Lesser-known books get a fair share. **At least a quarter of each subtopic should be books that are not bestsellers.**
- **No padding.** Better to list 6 good books than reach 20 with weak ones.

---

## 5. Rules for the AI generating the list

These exist because AI is prone to inventing books and to drifting toward the most famous titles.

1. **Never invent.** If you are not confident a book exists, with this exact title and author, leave it out.
2. **Verify every entry.** Check each one with a web search (a publisher page, library catalogue, Wikipedia or a review) before accepting it. Mark any that could not be checked `unverified` and keep them out of the final list.
3. **Fill every field** of the entry format (Section 6). An empty field means the entry is rejected.
4. **Give a reason.** The one-line reason must say something specific about this book, not a generic phrase like "a classic" or "must-read".
5. **Fight the popularity bias.** Before finishing a subtopic, check the quota in 4.3 and search actively for lesser-known titles.
6. **State the checks.** For any borderline book, note which check (C1 to C7) it was borderline on and why it passed.
7. **One subtopic per batch.** Do not generate the whole list in one go.

---

## 6. Entry format

```
- Title: 
  Author: 
  First published (year): 
  Original language: 
  Translator / edition (if relevant): 
  Primary subtopic: 
  Secondary tags: 
  Why it's here (one specific line): 
  Verified via: <URL or source>
```

---

## 7. Changelog
- v0.2: Added language and age rules, the food exception, volume control in place of influence, and AI rules. The taxonomy comes first.
- v0.1: First draft.
