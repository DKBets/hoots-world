# Profile C tutor voice requests

Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)

Reference clips, same speaker:
- `assets/voice/kidc-greet.mp3`
- `assets/voice/kidc-praise.mp3`
- `assets/voice/kidc-reteach.mp3`
- `assets/voice/kidc-recap.mp3`

Format for every file: MP3, mono, 24,000 Hz, 64 kb/s, one spoken line per file.
Do not use Hoot's voice, browser speech synthesis, or any other speaker.
Do not say the tutor is Hoot. Do not use a child's personal name.

`kidc-greet.mp3` is listed only as a voice reference. Its current words are "Hi Kaitlyn, I'm Hoot, your tutor. Let's learn something new together." That line is no longer played. Until `pc-greet.mp3` is recorded, Profile C plays the existing Lily clip `tut-owl-hello.mp3` ("Hello, let's get started.") when the profile is picked.

Keep Kaitlyn's name out of every new recording below. Existing clips may already use her name; do not add it to new lines.

## Existing Lily clips reused now

These already-recorded clips play where the words fit. They are not new requests.

| Clip | Words | Where it plays |
| --- | --- | --- |
| `tut-owl-hello.mp3` | Hello, let's get started. | Profile C is picked |
| `std-watch.mp3` | Watch how this example works one step at a time. | Worked example |
| `std-together.mp3` | Now let's try two together. The hints are there if you want them. | Guided practice |
| `std-yourturn.mp3` | Your turn, five problems on your own. You've got this. | Quiz start |
| `std-notyet.mp3` | Not yet, try again. Here's a hint. | A missed try |
| `std-heres-how.mp3` | Here's how it works. | Worked solution, and homework help after a solved problem |
| `std-correct.mp3` | Correct. You got it. | A right answer |
| `std-correct-first.mp3` | Correct. First try. Well done. | A first-try right answer |
| `kidc-reteach.mp3` | That's okay. Let me show you that a different way. | Reteach, and homework help when the question needs another look |
| `kidc-recap.mp3` | So remember what you learned in this lesson. You did the hard part yourself. | Lesson recap |
| `std-{lesson}-learn1.mp3`, `learn2`, `vocab` | The recorded lesson explanation | Lesson start, and Hear the lesson explanation |

## Lines for Muse to record

These lines stay on screen. Until Muse records the matching file, that line is silent. The app plays the file as soon as it is in assets/voice. Do not use Hoot's voice or browser speech.

## New lines

### pc-greet.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Hi. I'm your tutor. Let's learn something new together.
- Plays: when Profile C is picked, in place of kidc-greet.mp3.

### pc-hw-intro.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Type your homework question. Your tutor will give you a hint first, then walk through the steps with you. Math, reading, science, and history all belong here.
- Plays: Homework help, Hear your tutor, before a problem is submitted.

### pc-hw-solved.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Here is the problem, one step at a time. Check each step before you move on.
- Plays: Homework help, after a typed Grade 7 math problem is solved.

### pc-hw-topic.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: I matched this to a lesson. Open that lesson and I will teach it, then check what you understood.
- Plays: Homework help, when the typed question matches a reading, science, or history topic.

### pc-hw-limit.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Type the question, including the numbers or the sentence. Your tutor will help you work it out step by step.
- Plays: Homework help, when the typed problem is outside the solver.

### pc-check.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Check yourself. Try one short question before the worked example. A miss just means we look again.
- Plays: Grade 7 course lesson, Check yourself, after the tutor notes.

### pc-struggle.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: These are the topics that were hard. Let's review them so they stick.
- Plays: reserved for the review strip. The current Hear your tutor button on that strip reuses kidc-reteach.mp3, whose words already fit a second explanation.

## Tutor-note lines

Each line plays from Hear the tutor notes on that Grade 7 course lesson.

### pc-teach-m7-unit-rate.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A unit rate answers one question: how much for exactly one? If 6 tickets cost $42, the unit rate is the price of 1 ticket. Worked example: 6 tickets cost $42. Divide the total cost by the number of tickets: 42 ÷ 6 = 7. The unit rate is $7 per ticket. Check: 7 × 6 = 42, so the unit rate rebuilds the original total. If you multiplied 42 × 6, you went the wrong direction. Same idea for speed: 180 miles in 3 hours is 180 ÷ 3 = 60 miles per hour.
- Plays: Unit rates lesson, Hear the tutor notes.

### pc-teach-m7-proportional.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A relationship is proportional when every y is the same multiple of its x. That multiple is k, and the equation is y = kx. Worked example: (2, 6), (4, 12), (5, 15). 6 ÷ 2 = 3, 12 ÷ 4 = 3, 15 ÷ 5 = 3. Every ratio is 3, so it is proportional and k = 3. If even one pair gives a different quotient, the table is not proportional. A graph of a proportional relationship is a straight line through the origin.
- Plays: Proportional or not lesson, Hear the tutor notes.

### pc-teach-m7-percent-of.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Percent means per hundred. 25% = 25/100 = 0.25. To find a percent of a number, change the percent to a decimal and multiply. Worked example: 25% of 80. 0.25 × 80 = 20. Another path: 10% of 80 is 8, so 25% is two tens and a half of a ten: 8 + 8 + 4 = 20. Common mix-up: multiplying by 25 instead of 0.25. Always divide the percent by 100 first.
- Plays: Percent of a number lesson, Hear the tutor notes.

### pc-teach-m7-tax-tip-discount.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A discount takes a percent off the price. Tax and tip add a percent on. First find the percent of the price, then subtract or add. Worked example: a $40 jacket is 25% off. 0.25 × 40 = 10, so $10 comes off. Sale price = 40 − 10 = $30. Worked example: a $40 meal with 8% tax. 0.08 × 40 = 3.20. Total = 40 + 3.20 = $43.20. If you stop after finding the discount or tax amount, you answered the first step, not the final price.
- Plays: Tax, tip and discount lesson, Hear the tutor notes.

### pc-teach-m7-percent-change.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Percent change = (amount of change ÷ original amount) × 100. The original amount is where you started. Worked example: a price goes from $50 to $40. Change = 10. 10 ÷ 50 = 0.20. 0.20 × 100 = 20% decrease. Do not divide by the new price. 10 ÷ 40 = 25%, which answers a different question.
- Plays: Percent increase and decrease lesson, Hear the tutor notes.

### pc-teach-m7-int-add.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: On a number line, adding a positive moves right and adding a negative moves left. Subtracting means adding the opposite. Worked example: 3 − (−5). Subtracting −5 is the same as adding 5, so 3 + 5 = 8. Worked example: −4 + (−3). Start at −4 and move 3 left: −7. Same signs keep the sign and add the sizes.
- Plays: Adding and subtracting integers lesson, Hear the tutor notes.

### pc-teach-m7-int-mul.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Multiply or divide the sizes first, then decide the sign. Same signs make a positive. Different signs make a negative. Worked example: (−6) × 4 = −24, because the signs are different. (−6) × (−4) = 24, because the signs are the same. Check division by multiplying back: if −24 ÷ 4 = −6, then −6 × 4 should return −24.
- Plays: Multiplying and dividing integers lesson, Hear the tutor notes.

### pc-teach-m7-rationals.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Rational numbers include signed fractions and decimals. The integer sign rules still apply. Worked example: −1.5 + 0.7. Different signs: subtract the sizes, 1.5 − 0.7 = 0.8, and keep the sign of the larger size: −0.8. Worked example: −3/8 + 5/8. Same denominator, so add numerators: −3 + 5 = 2, answer 2/8 = 1/4.
- Plays: Rational numbers lesson, Hear the tutor notes.

### pc-teach-m7-like-terms.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Like terms have the same variable part. 3x and 5x are like terms. 3x and 5 are not. Worked example: 4x + 7 − 2x + 3. Combine x-terms: 4x − 2x = 2x. Combine numbers: 7 + 3 = 10. Result: 2x + 10. You cannot add 2x and 10 into one term. They stay side by side.
- Plays: Combining like terms lesson, Hear the tutor notes.

### pc-teach-m7-distribute.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: a(x + b) means a groups of (x + b). Multiply a by every term inside the parentheses. Worked example: 3(x + 4) = 3·x + 3·4 = 3x + 12. Worked example: −2(x − 5) = −2·x + (−2)·(−5) = −2x + 10. A negative times a negative is positive.
- Plays: Distributive property lesson, Hear the tutor notes.

### pc-teach-m7-two-step.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Undo operations in reverse order. First undo addition or subtraction, then undo multiplication or division. Keep both sides balanced. Worked example: 3x + 5 = 20. Subtract 5: 3x = 15. Divide by 3: x = 5. Check: 3·5 + 5 = 20. If you stop at 3x = 15, you found the first step. Divide both sides by 3 to finish.
- Plays: Solving two-step equations lesson, Hear the tutor notes.

### pc-teach-m7-inequality.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Solve an inequality like an equation, with one extra rule: multiplying or dividing by a negative flips the inequality sign. Worked example: −2x + 3 > 9. Subtract 3: −2x > 6. Divide by −2 and flip: x < −3. The flip happens only when you multiply or divide by a negative, not when you add or subtract.
- Plays: Two-step inequalities lesson, Hear the tutor notes.

### pc-teach-m7-circles.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Circumference is the distance around: C = 2πr. Area is the space inside: A = πr². Use π ≈ 3.14 and round to the nearest tenth when asked. The radius goes from the center to the edge. The diameter goes all the way across and is twice the radius. Worked example: radius 5 cm. C = 2 × 3.14 × 5 = 31.4 cm. A = 3.14 × 5 × 5 = 78.5 cm². If the problem gives a diameter of 10 cm, the radius is 5 cm. Using 10 as r makes the answer too large.
- Plays: Circles lesson, Hear the tutor notes.

### pc-teach-m7-scale.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A scale tells how a map length stands for a real length. If 1 cm = 5 km, every centimeter on the map is 5 km in real life. Worked example: towns are 3.5 cm apart on a map where 1 cm = 5 km. Real distance = 3.5 × 5 = 17.5 km. Multiply map distance by the scale number. Dividing would shrink the real world, which is the wrong direction.
- Plays: Scale drawings lesson, Hear the tutor notes.

### pc-teach-m7-angles.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Complementary angles add to 90°. Supplementary angles add to 180°. Vertical angles, across from each other where two lines cross, are equal. Worked example: complementary to 35° is 90 − 35 = 55°. Supplementary to 35° is 180 − 35 = 145°. If the angles are vertical, do not subtract. The other angle is the same measure.
- Plays: Angle pairs lesson, Hear the tutor notes.

### pc-teach-m7-prism-volume.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Volume fills the inside of a rectangular prism: V = length × width × height, in cubic units. Surface area wraps the outside: add the areas of all 6 faces, or use SA = 2(lw + lh + wh), in square units. Worked example: 4 cm by 3 cm by 2 cm. Volume = 4 × 3 × 2 = 24 cm³. Surface area = 2(12 + 8 + 6) = 52 cm². Adding the three edges finds neither volume nor surface area.
- Plays: Prisms lesson, Hear the tutor notes.

### pc-teach-m7-probability.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Probability = favorable outcomes ÷ total outcomes. It is between 0 (impossible) and 1 (certain). Worked example: a bag has 3 red, 2 blue, and 5 green marbles. Total = 10. P(red) = 3/10. You can write 3/10 as 0.3 or 30%. The fraction, decimal, and percent name the same chance.
- Plays: Probability lesson, Hear the tutor notes.

### pc-teach-m7-compound-prob.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A compound event combines two events, such as flipping a coin and rolling a die. If the events are independent, multiply the probabilities. Worked example: P(heads and a 6) = 1/2 × 1/6 = 1/12. A tree diagram lists every pair. Count the matching branches, then divide by the total number of branches.
- Plays: Compound probability lesson, Hear the tutor notes.

### pc-teach-m7-data-stats.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Mean is the average: sum ÷ count. Median is the middle value after you sort. MAD is the average distance from the mean. Worked example: 4, 7, 7, 9, 13. Mean = 40 ÷ 5 = 8. Median = 7, the third value after sorting. For MAD, find each distance from the mean, add those distances, then divide by how many values there are. Distances are never negative.
- Plays: Mean, median and MAD lesson, Hear the tutor notes.

### pc-teach-e7-clauses.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A clause has a subject and a verb. A phrase is missing one of them. An independent clause can stand alone. A dependent clause cannot, often because it starts with because, when, if, although, or until. Worked example: \"because the bus was late\" is a dependent clause. \"Bus\" is the subject and \"was\" is the verb, but \"because\" makes the thought unfinished. \"After the long game\" is a phrase: no subject-verb pair.
- Plays: Phrases and clauses lesson, Hear the tutor notes.

### pc-teach-e7-sentence-types.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Simple: one independent clause. Compound: two independent clauses joined by a comma plus and, but, or, so, or by a semicolon. Complex: one independent clause and at least one dependent clause. Compound-complex: two independent clauses plus a dependent clause. Worked example: \"Although the rain stopped, the field was still muddy.\" The first part is dependent; the second can stand alone. That is complex. Count subject-verb pairs first, then ask which clauses can stand alone.
- Plays: Sentence types lesson, Hear the tutor notes.

### pc-teach-e7-modifiers.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A modifier should sit next to the word it describes. A misplaced modifier describes the wrong word. A dangling modifier has no clear word to describe. Worked example: \"Driving down the road, a deer appeared\" sounds as if the deer was driving. Better: \"While we were driving down the road, we saw a deer.\" Ask who is doing the action in the opening phrase, then put that person right after the comma.
- Plays: Misplaced and dangling modifiers lesson, Hear the tutor notes.

### pc-teach-e7-commas.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Use a comma between coordinate adjectives: adjectives that can switch places and still sound right, or that can take \"and\" between them. Worked example: \"a calm, clear evening\" works because \"a calm and clear evening\" and \"a clear, calm evening\" both sound right. Do not put a comma between a number and an adjective: \"three old castles,\" not \"three, old castles.\"
- Plays: Commas between adjectives lesson, Hear the tutor notes.

### pc-teach-e7-context.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: When a word is new, use the nearby words. Writers leave definition clues, example clues, cause-and-effect clues, and contrast clues. Worked example: \"Unlike his gregarious sister, who loved parties, Malik preferred to stay home.\" \"Unlike\" signals contrast, so gregarious means sociable. Plug each possible meaning back into the sentence. The right meaning should make the whole sentence sensible.
- Plays: Context clues lesson, Hear the tutor notes.

### pc-teach-e7-roots.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Many English words are built from Greek and Latin parts. A root carries the core meaning. Worked example: bio means life and logy means study of, so biology is the study of living things. Split the word, name each part, then rebuild the meaning.
- Plays: Greek and Latin roots lesson, Hear the tutor notes.

### pc-teach-e7-figurative.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A simile compares with like or as. A metaphor compares without like or as. Personification gives a human action to something not human. Hyperbole is an extreme exaggeration. Worked example: \"The classroom was a zoo\" is a metaphor. \"The classroom was like a zoo\" is a simile. Ask: is there like or as? Is something nonhuman acting human? Is the statement literally impossible on purpose?
- Plays: Figurative language lesson, Hear the tutor notes.

### pc-teach-e7-connotation.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Denotation is the dictionary meaning. Connotation is the feeling a word carries: positive, negative, or neutral. Worked example: \"relaxed\" and \"lazy\" can describe little activity, but relaxed sounds calm while lazy sounds critical. Choose the word whose feeling matches the writer's attitude.
- Plays: Connotation and word choice lesson, Hear the tutor notes.

### pc-teach-e7-central-idea.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The central idea is what the whole passage is mostly about, plus why it matters. A detail is only one supporting fact. Worked example: a passage about bees pollinating crops is mostly about why bees matter for food, not about one fact such as bees carrying pollen. Test a choice: do the other sentences support it? If a choice is true but covers only one sentence, it is a detail.
- Plays: Central idea lesson, Hear the tutor notes.

### pc-teach-e7-evidence.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: An inference is a conclusion built from text clues plus what you already know. Evidence is the exact detail that supports it. Worked example: if a character packs a coat, gloves, and a thermos, you can infer it is cold. The clothing details are the evidence. The best evidence is specific and comes from the passage, not from a guess the text never supports.
- Plays: Inferences and citing evidence lesson, Hear the tutor notes.

### pc-teach-e7-pov.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: First person uses I or we. Third person limited stays inside one character's thoughts. Third person omniscient can enter more than one character's mind. Worked example: \"I opened the letter\" is first person. \"Maya opened the letter and wondered who sent it\" is third person limited if we only know Maya's thoughts. Look at the pronouns and ask whose thoughts the reader can see.
- Plays: Point of view lesson, Hear the tutor notes.

### pc-teach-e7-claims.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A claim is an arguable position. Evidence is a fact, example, or quotation. Reasoning explains how the evidence supports the claim. Worked example: Claim: later school start times help students. Evidence: a study found 43 more minutes of sleep. Reasoning: extra sleep improves attendance and focus. A feeling is not evidence. A checkable fact is.
- Plays: Claims and evidence lesson, Hear the tutor notes.

### pc-teach-e7-cer-coach.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: CER means Claim, Evidence, Reasoning. Answer the question, cite a specific detail from the passage, then explain how that detail proves the claim. Use bridge words such as because, this shows, or therefore so the reader can see the connection. A complete Grade 7 CER has all three parts in complete sentences.
- Plays: CER coach lesson, Hear the tutor notes.

### pc-teach-s7-cells.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The cell is the smallest unit of life. Organelles are cell parts with jobs: the nucleus holds DNA, mitochondria release energy, and the cell membrane controls what enters and leaves. Plant cells also have a cell wall, chloroplasts, and a large vacuole. Animal cells do not have those three. Cell theory: all living things are made of cells, and new cells come from existing cells.
- Plays: Cells lesson, Hear the tutor notes.

### pc-teach-s7-body.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Organ systems work together. The circulatory system moves blood, the respiratory system brings in oxygen, the digestive system breaks down food, and the nervous system sends signals. Worked example: when you run, nerves signal muscles, lungs breathe faster, and the heart pumps faster to deliver oxygen. Name the job in the question, then pick the system that does that job.
- Plays: Body systems lesson, Hear the tutor notes.

### pc-teach-s7-photo.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Photosynthesis uses light, carbon dioxide, and water to make sugar and oxygen. It happens in chloroplasts. Cellular respiration happens in plants and animals. Cells use oxygen to break down sugar and release usable energy, carbon dioxide, and water. The products of one process are the starting materials of the other.
- Plays: Photosynthesis lesson, Hear the tutor notes.

### pc-teach-s7-ecosystems.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Producers make food, consumers eat other organisms, and decomposers recycle nutrients. Food-web arrows show energy moving from what is eaten to what eats it. Only about 10% of energy passes to the next level, so there are fewer organisms at the top. If one population changes, the rest of the web can change too.
- Plays: Ecosystems lesson, Hear the tutor notes.

### pc-teach-s7-matter.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Atoms join to make molecules. An element has one kind of atom. A compound has two or more elements chemically joined. A physical change keeps the same substance, such as ice melting. A chemical change makes a new substance, such as wood burning. In a closed system, mass stays the same because atoms are rearranged, not created or destroyed.
- Plays: Atoms and matter lesson, Hear the tutor notes.

### pc-teach-s7-earth.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Earth's outer layer is broken into tectonic plates. Earthquakes, volcanoes, and mountains are common where plates meet. Igneous rock forms from cooled melted rock. Sedimentary rock forms from pressed layers of sediment. Metamorphic rock forms under heat and pressure. Weathering breaks rock down. Erosion moves the broken pieces.
- Plays: Plate tectonics lesson, Hear the tutor notes.

### pc-teach-s7-weather.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The water cycle moves water through evaporation, condensation, precipitation, and collection. The sun supplies the energy. Weather is day-to-day conditions. Climate is the long-term pattern. Air pressure, fronts, and moisture shape storms. A barometer measures air pressure. Cumulonimbus clouds often bring thunderstorms.
- Plays: Weather and the water cycle lesson, Hear the tutor notes.

### pc-teach-s7-experiments.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A fair test changes one independent variable and keeps other conditions the same. The dependent variable is what you measure. A control group gives you something to compare against. Repeating trials makes results less likely to be due to chance. A hypothesis is a testable prediction, not a guess you refuse to check.
- Plays: Fair experiment lesson, Hear the tutor notes.

### pc-teach-s7-heredity.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Genes are segments of DNA that help determine traits. Offspring inherit genes from their parents. A Punnett square shows possible gene combinations. Some traits are dominant, some recessive. Mutations can change DNA. Over many generations, helpful traits can become more common in a population.
- Plays: Heredity and genes lesson, Hear the tutor notes.

### pc-teach-s7-forces.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A force is a push or pull. Balanced forces do not change motion. Unbalanced forces change speed or direction. Newton's first law: an object stays at rest or in constant motion unless an unbalanced force acts. Friction opposes sliding. Gravity pulls objects toward Earth. Speed = distance ÷ time. Acceleration is a change in speed or direction.
- Plays: Forces and motion lesson, Hear the tutor notes.

### pc-teach-s7-energy.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Kinetic energy is energy of motion. Potential energy is stored energy, such as a raised object or stretched spring. Thermal energy moves from warmer objects to cooler ones by conduction, convection, or radiation. Insulators such as wool slow heat flow. Conductors such as metals let heat move quickly.
- Plays: Energy and heat lesson, Hear the tutor notes.

### pc-teach-s7-space.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Earth rotates once a day, which causes day and night, and revolves around the sun once a year. The tilt of Earth's axis causes the seasons. Moon phases happen because we see different amounts of the Moon's sunlit half. A solar eclipse happens when the Moon blocks the sun. A lunar eclipse happens when Earth's shadow falls on the Moon. Gravity holds planets in orbit and, with the Moon's pull, causes ocean tides. Seasons are not caused by Earth's distance from the sun.
- Plays: Earth, Moon and space lesson, Hear the tutor notes.

### pc-teach-ss7-native.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Haudenosaunee united the Mohawk, Oneida, Onondaga, Cayuga, and Seneca. The Tuscarora joined later, making six nations. They lived in longhouses, grew the Three Sisters (corn, beans, and squash), and governed under the Great Law of Peace. Clan mothers chose leaders. Algonquian peoples such as the Lenape lived along the lower Hudson and on Long Island. Geography shaped food, travel, and homes.
- Plays: Native Americans of New York lesson, Hear the tutor notes.

### pc-teach-ss7-colonies.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Jamestown was founded in 1607. The Pilgrims reached Plymouth in 1620. The Dutch founded New Netherland, with New Amsterdam on Manhattan. In 1664 the English took New Netherland and renamed it New York. Colonial regions had different economies. The Southern plantation economy came to depend on the labor of enslaved Africans. Early self-government included the House of Burgesses and the Mayflower Compact.
- Plays: Colonial America lesson, Hear the tutor notes.

### pc-teach-ss7-road-rev.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: After the French and Indian War, Britain taxed the colonies. Colonists protested taxation without representation. Order to remember: Stamp Act (1765), Boston Massacre (1770), Boston Tea Party (1773), Lexington and Concord (1775), Declaration of Independence (1776). The Declaration, written mainly by Thomas Jefferson, said people have rights to life, liberty, and the pursuit of happiness.
- Plays: Road to revolution lesson, Hear the tutor notes.

### pc-teach-ss7-rev-war.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Patriots supported independence. Loyalists stayed loyal to the king. George Washington commanded the Continental Army. Saratoga in New York (1777) was the turning point because it convinced France to join the American side. Valley Forge was a hard winter, not a battle. The British surrendered at Yorktown in 1781. The Treaty of Paris in 1783 recognized American independence.
- Plays: Winning the Revolution lesson, Hear the tutor notes.

### pc-teach-ss7-constitution.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Articles of Confederation left Congress too weak to tax, with no president and no national courts. Shays' Rebellion showed the danger. In 1787 delegates wrote the Constitution in Philadelphia. The Great Compromise created a Senate with equal votes and a House based on population. Anti-Federalists wanted a Bill of Rights, added as the first ten amendments in 1791. New York ratified in 1788.
- Plays: Constitution lesson, Hear the tutor notes.

### pc-teach-ss7-government.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Congress makes laws, the President carries them out, and the courts interpret them. Checks and balances keep any one branch from holding all the power. The President can veto a bill. Congress can override a veto with two-thirds of each house. Courts can rule a law unconstitutional. Federalism splits power between the national government and the states. Each state has two senators.
- Plays: Constitution in action lesson, Hear the tutor notes.

### pc-teach-ss7-expansion.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Louisiana Purchase (1803) doubled the nation's size. The Erie Canal opened in 1825 and made shipping across New York faster and cheaper. Westward expansion brought conflict, including forced removal of Native nations on the Trail of Tears. Reform movements included abolition and the Seneca Falls Convention of 1848, organized by Elizabeth Cady Stanton and Lucretia Mott.
- Plays: Westward expansion lesson, Hear the tutor notes.

### pc-teach-ss7-civil-war.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The central cause was slavery and whether it could spread west. After Lincoln's election, Southern states seceded. Fighting began at Fort Sumter in 1861. The Emancipation Proclamation (1863) declared enslaved people in rebelling states free. Gettysburg (1863) was a turning point. Lee surrendered at Appomattox in 1865. The 13th Amendment abolished slavery. New York City saw deadly draft riots in 1863.
- Plays: Civil War lesson, Hear the tutor notes.

## Count

59 new lines: 1 replacement greeting, 5 homework and check lines, 1 reserved review line, and 52 lesson tutor-note lines.

### pc-hw-note.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Type the question, including the numbers or the sentence. Your tutor will help you work it out step by step.
- Plays: Homework help, the note under the question box.

### pc-review-empty.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Miss a quiz question or bring a homework problem, and your tutor will remember it here.
- Plays: Today, review card, when nothing is waiting.

### pc-review-hard.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Your tutor remembers topics that were hard, so you can come back to them.
- Plays: Today, review card, Hear your tutor.

### pc-hw-hint-read.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Read what the question asks you to find before you calculate.
- Plays: Homework help, first hint on a math problem.

### pc-hw-hint-first.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Write the first step.
- Plays: Homework help, second hint when the problem has no earlier step text.

### pc-hw-hint-back.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Check the answer by working backward.
- Plays: Homework help, last math hint.

### pc-hw-discount-first.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Do the discount first. Tax is charged on the sale price, not the original price.
- Plays: Homework help, discount then tax.

### pc-hw-miles-first.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Add the miles first, then add the hours.
- Plays: Homework help, unit rate for a whole trip.

### pc-hw-unit-hours.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A unit rate is total miles divided by total hours.
- Plays: Homework help, unit rate for a whole trip.

### pc-hw-no-average.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Do not average the two speeds unless the times are equal.
- Plays: Homework help, unit rate for a whole trip.

### pc-hw-line-01.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Say what the question is asking before you choose an answer.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-02.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Open the matching lesson if you want the full explanation.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-03.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Write the numbers and what you need to find.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-04.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: If it is a reading question, paste the sentence with the hard word.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-05.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: If it is science or history, name the topic, such as cells or the Constitution.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-06.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Cover the hard word and read the rest of the sentence.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-07.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: They ate every crumb, so how did they feel?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-08.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The clue is the result: they ate everything.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-09.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A detail covers one sentence. The central idea covers the whole passage.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-10.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Ask: what is this mostly about, and why does it matter?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-11.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Cross out choices that are true but too small.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-12.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Think of the cell as a factory. Who holds the instructions?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-13.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: DNA is the cell's instructions.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-14.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The nucleus holds DNA and controls the cell.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-15.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Photosynthesis builds sugar. Respiration releases energy from sugar.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-16.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Plants need light, water, and carbon dioxide.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-17.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The products are sugar and oxygen.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-18.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Dutch colony was New Netherland.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-19.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Its capital was on Manhattan.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-20.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The English renamed it New York in 1664.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-21.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Three Sisters were crops grown together.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-22.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: They were corn, beans, and squash.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-23.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Haudenosaunee families lived in longhouses.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-24.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Britain taxed the colonies after the French and Indian War.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-25.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Colonists had no representatives in Parliament.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-26.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Stamp Act taxed printed paper.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-27.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Do the discount first. Tax is charged on the sale price, not the original price.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-28.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Find 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-29.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: % of 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-30.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words:  and subtract it.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-31.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Then find 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-32.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: % of the sale price and add it.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-33.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Add the miles first, then add the hours.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-34.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: A unit rate is total miles divided by total hours.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-35.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Do not average the two speeds unless the times are equal.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-36.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Read what the question asks you to find before you calculate.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-37.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Paste or type the homework problem, including the numbers.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-38.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Read the question once and underline what it asks you to find.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-39.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Try your answer, then check it against the lesson idea. I will not skip the thinking for you.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-40.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: I can walk you through Grade 7 math, including word problems with more than one step.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-41.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: I can also guide reading, science, and history questions with hints, then the steps.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-42.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: I cannot read a photo or write a whole essay for you. Type the question and I will help you work it out.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-43.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Find the clue words around famished.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-44.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: They ate every crumb after a long trek.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-45.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Famished means extremely hungry.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-46.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Read the whole passage, not just the first sentence.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-47.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Name what every part supports.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-48.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Choose the idea the details prove, not one detail.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-49.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Name the job in the question.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-50.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Match that job to one organelle.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-51.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The nucleus holds the cell's DNA.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-52.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Decide whether the question is about making food or using food.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-53.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Photosynthesis happens in chloroplasts.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-54.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Plants take in carbon dioxide and water and make sugar and oxygen.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-55.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Name the country that first built the colony.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-56.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Dutch capital on Manhattan was New Amsterdam.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-57.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: New Amsterdam later became New York City.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-58.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Connect the clue to the people or the crop.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-59.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Corn, beans, and squash were planted together.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-60.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Those three crops are the Three Sisters.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-61.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Put the cause first: war debt led to new taxes.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-62.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Colonists protested taxation without representation.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-63.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: The Stamp Act of 1765 taxed printed paper.
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-64.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words:  = 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-65.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Sale price = 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-66.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words:  − 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-67.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Total = 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-68.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Total miles = 
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-69.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: What clue in the sentence tells you the meaning?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-70.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Does every sentence support your choice?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-71.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: Which organelle holds DNA?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-72.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: What does photosynthesis produce?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-73.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: What was New York City called under the Dutch?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-74.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: What were the Three Sisters?
- Plays: Homework help, when this hint, step, or check question is on screen.

### pc-hw-line-75.mp3
- Voice: Profile C tutor voice: avocado_v2:Lily (girl tutor voice, same as kidc-greet.mp3)
- Words: What did the Stamp Act tax?
- Plays: Homework help, when this hint, step, or check question is on screen.

