# Pack template

Use these sections in this order. Leave out a section with nothing honest to put in it, and say why.

## 1. Project in 30 seconds
Three spoken sentences: the problem, what the project does, the user's part.

## 2. Resume bullets
Three to five. Verb, what was built or fixed, how, then the result if it is proven. Under 30 words each, in plain verbs.
Below each bullet, on its own line so the bullet can be copied cleanly:
`Proof: path:line, commit` and `Ownership: confirmed by user | git author | unconfirmed`

Example:
> Fixed an N+1 query in order listing by fetching items with a join, cutting it to one query per page. [ASK: response time before and after?]
> Proof: `OrderRepository.java:18`, `a1b2c3d` · Ownership: git author

## 3. Interview stories
Two or three in STAR form (Situation, Task, Action, Result), each about 60 to 90 seconds when spoken. Take the Action from diffs. Mark gaps with `[ASK: ...]`.

## 4. Questions they will ask
Eight to ten, specific to this code, ordered from likely to hard. Include at least two that attack a weakness.
For each: the question, answer notes with a citation, and the probable follow-up. Give notes, not a script, because memorised answers sound memorised.

## 5. Weak spots
What a careful interviewer would criticise, with the citation, and an honest way to talk about it: what you would change and why it is the way it is. Do not invent a reason.

## 6. LinkedIn post
Skip for employer code unless the user may publish. One specific problem, what was tried, what was learned. 120 to 200 words, first person, no hype, no pile of hashtags. Only facts from the sections above. Do not invent opinions, habits or future plans for the user; use `[ASK: ...]` if the post needs one.

## 7. Claims left out
List what was considered but not used, and why: no evidence, someone else's commit, or an unverified number. This stops the user from adding them back by accident.
