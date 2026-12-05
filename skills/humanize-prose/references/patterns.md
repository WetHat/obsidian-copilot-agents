# AI writing patterns

Source: blader/humanizer v4.0.0, MIT, https://github.com/blader/humanizer, derived from Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup).

**Thresholds.** *One sighting*: act on a single occurrence. *Corroborate*: act only when another tell appears in the same passage.

| Checks | Group |
| --- | --- |
| 1–5 | Staging instead of stating |
| 6–11 | Rhythm by rule |
| 12–18 | Inflation and borrowed authority |
| 19–21 | Formatting by rule |
| 22–25 | Leftovers from chat and draft |
| 26 | Writing for the wrong reader |

## A. Staging instead of stating

### 1. Not-X-but-Y contrasts, split or clipped (one sighting)
State the positive claim directly; keep a contrast only when the negative half corrects a belief the reader holds or carries its own information.

- Before: It's not just a beat; it's a statement.
- After: The heavy beat makes the song sound more aggressive.

### 2. One-line closers, fragments, repeated verdicts (one sighting)
Cut closers, fragment rows, ALL-CAPS emphasis, and closing verdicts that repeat the paragraph; keep a short sentence that adds a fact or consequence.

- Before: Caching cuts repeat work. That is the real win.
- After: Caching cuts repeat work.

### 3. Aphorisms that sound deep (one sighting)
Replace "the real question is", "at its core", "X is the Y of Z", and "becomes a trap" with the specific claim they dress up.

- Before: Symmetry is the language of trust.
- After: Symmetric layouts often feel more predictable to users.

### 4. Staged run-ups (one sighting)
Delete "let's dive in", "here's the thing", and "the hard part is"; start with the point and name the thing instead of "the part".

- Before: Let's dive in. Here's what you need to know.
- After: Next.js caches data at several layers.

### 5. Arguing with no one (one sighting)
Delete "this isn't about", "to be clear", and "a tempting approach would be" when nobody raised the objection; state the claim.

- Before: This isn't about prompt length. The issue is timing.
- After: The issue is timing.

## B. Rhythm by rule

### 6. Forced triads (one sighting)
Merge or develop the strongest item unless all three carry distinct information.

- Before: A career can fail. A relationship can end. A skill can prove useless.
- After: A career can fail, and so can a relationship or a skill.

### 7. Repeated sentence openings (corroborate)
Merge the sentences or vary the opening; do not ban the repeated word.

- Before: She noted the door. She noted the lock.
- After: She noted the door and its lock.

### 8. Dashes as the universal connector (corroborate)
Replace each dash with a period, comma, colon, or parentheses unless the note uses dashes at a similar rate.

- Before: The policy — announced without warning — affects thousands.
- After: The policy, announced without warning, affects thousands.

### 9. Stacked qualifiers (corroborate)
Strip stacked hedges such as "could potentially" and "might arguably"; keep qualifiers the source supports, plus scope, legal, and safety wording.

- Before: It could potentially possibly be argued that the policy might have some effect.
- After: The policy may affect outcomes.

### 10. Hyphens kept after the noun (corroborate)
Drop the hyphen when the compound follows the noun; keep dictionary-fixed hyphens such as third-party.

- Before: The report is high-quality and well-documented.
- After: The report is high quality and well documented.

### 11. Passive voice and missing subjects (corroborate)
Name the actor and use active voice where that makes the action clearer.

- Before: No configuration file needed. Results are preserved automatically.
- After: You do not need a configuration file. The system preserves results.

## C. Inflation and borrowed authority

### 12. Overused vocabulary (one sighting)
Replace actually, additionally, align with, bolstered, crucial, deep dive, delve, enduring, enhance, garner, gate (figurative), highlight (verb), interplay, intricate, key (adjective), landscape (abstract), meticulous, pivotal, quietly, robust (figurative), showcase, tapestry, testament, underscore, valuable, and vibrant with the plain word the sentence needs; keep technical uses.

- Before: Additionally, the pivotal update enhances robust performance.
- After: The update improves performance.

### 13. Inflated significance and stock endings (one sighting)
Cut "stands as a testament", "pivotal moment", "plays a key role", stock challenges-and-outlook sections, and "the future looks bright"; keep the fact and end on the last concrete fact or stated plan.

- Before: Founded in 1989, marking a pivotal moment in regional statistics.
- After: The institute was founded in 1989 for regional statistics.

### 14. Vague connection (one sighting)
Name the relationship behind "associated with", "linked to", or "in connection with"; keep the vague wording only when the relationship is unknown.

- Before: He is associated with the orchestra he founded.
- After: He founded and conducts the orchestra.

### 15. Shallow -ing phrases (one sighting)
Cut highlighting, underscoring, ensuring, reflecting, symbolizing, and showcasing clauses unless the source supports what they claim.

- Before: The temple is blue, green, and gold, symbolizing Texas bluebonnets.
- After: The temple is painted blue, green, and gold to evoke Texas bluebonnets.

### 16. Sales language (one sighting)
Replace nestled, in the heart of, renowned, breathtaking, must-visit, stunning, rich, and profound with what the thing is.

- Before: Nestled in Gonder, Alamata Raya Kobo boasts stunning natural beauty.
- After: Alamata Raya Kobo is a town in the Gonder region of Ethiopia.

### 17. Borrowed authority (one sighting)
Name the source and what it said, or cut the unnamed experts, prestige outlet lists, and follower counts.

- Before: Experts believe the policy cuts emissions.
- After: A 2024 ministry review found the policy cuts emissions.

### 18. Avoiding is, are, and has (one sighting)
Use is, are, or has instead of serves as, stands as, boasts, features, or maintains.

- Before: Gallery 825 serves as the exhibition space and boasts over 3,000 square feet.
- After: Gallery 825 is the exhibition space and has over 3,000 square feet.

## D. Formatting by rule

### 19. Bold as decoration (one sighting)
Remove decorative bold; turn labelled lists whose labels add nothing into prose.

- Before: **UX:** improved. **Performance:** faster. **Security:** encrypted.
- After: The update adds a new interface, faster algorithms, and encryption.

### 20. Decorative headings (one sighting)
Use sentence case, name what the section holds, remove emoji, arrows, and horizontal rules, and let the title stand once.

- Before: ## Strategic Negotiations And Global Partnerships
- After: ## Strategic negotiations and global partnerships

### 21. Curly quotation marks (corroborate)
Match the note's quotation style; convert curly quotes only when the target uses straight ones.

- Before: He said “the project is on track”.
- After: He said "the project is on track".

## E. Leftovers from chat and draft

### 22. Chatbot residue (one sighting)
Delete "Great question", "I hope this helps", "Would you like...", and other chat wrappers, but keep salutations, sign-offs, and a plain "let me know" in a message.

- Before: Great question! Here is an overview. I hope this helps!
- After: The French Revolution began in 1789.

### 23. Knowledge-limit disclaimers and guesses (one sighting)
Cut "as of my last update", "not publicly available", and "likely" guesses: state what the source does not show, or cut the sentence.

- Before: Details are not widely documented, but it likely began in the 1990s.
- After: The sources do not give the company's founding date.

### 24. Heading repeated in the first sentence (one sighting)
Delete the sentence that restates the heading.

- Before: `## Caching` then "Caching avoids repeat work."
- After: `## Caching` then "It avoids repeat work."

### 25. Writing about the document (corroborate)
Describe the subject, keep source credits and caveats that change what the reader does, and mention a previous version only in a changelog, release note, or migration guide.

- Before: This function was added to replace the old O(n²) approach.
- After: This function uses a hash map for O(1) lookups.

## F. Writing for the wrong reader

### 26. Re-explaining what the reader knows (one sighting, replies only)
Lead with the decision; keep only the one fact the reader lacks and any link they need to act.

- Before: You're right, this is a workaround. The real fix belongs in MergeService.
- After: Agreed, this is a workaround. I'd rather open a separate ticket for MergeService.
