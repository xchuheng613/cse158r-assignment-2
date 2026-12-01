# What gives a beer style away?

## Speaker notes for a 19½-minute presentation

Open the slide deck and the exported workbook together. The times below are rehearsal targets for a pace of about 150 spoken words per minute. Read the review excerpt aloud on slide 1, and pause on the code and results while the audience follows the workbook.

## Rubric coverage

| Graded component | Slides | Workbook |
| --- | --- | --- |
| Predictive task, baselines, validity | 1–2, 7, 11–14 | [1. Predictive task](workbook.html#section1) |
| Data, preprocessing, exploration | 3–6 | [2. Data and exploration](workbook.html#section2) |
| Model choices, fitting, and code | 6–10 | [3. Modeling](workbook.html#section3) |
| Evaluation protocol, comparisons, and errors | 11–16 | [4. Evaluation](workbook.html#section4) |
| Related work and scope of conclusions | 17–18 | [5. Related work and conclusions](workbook.html#section5) |

### Slide 1 · 0:00–1:00 · What gives a beer style away?

*Show the opening sentence. Pause briefly after reading it aloud.* [Workbook · 1. Predictive task](workbook.html#section1)

A BeerAdvocate reviewer wrote, “Smoky aroma has tones of molasses and high-quality coffee.” Smoke, molasses, and coffee might suggest a porter or a stout. The catalog calls this beer an American Porter. A classifier has the same problem a reader does. There are clues here, but several styles could plausibly produce that description. Now consider a reviewer who opens with the name printed on the bottle, or who compares this beer to an India pale ale.

Those words carry a different kind of information. A good score on review text could come from either source. This project asks how accurately a model can recover a beer's listed style from a single review of a beer it has never seen. It also tests how much of that performance survives when common style words are taken away. Keep the exported workbook open alongside the slides. The code and outputs follow this same order.

### Slide 2 · 1:00–2:02 · One guess for one review

*Point to the input and the split identifier in the workbook.* [Workbook · 1. Predictive task](workbook.html#section1)

Picture someone organizing a collection of tasting notes. They have one note with a missing category and want a short list of catalog entries to check. The prediction evaluated here is a single style label for that note. A catalog search is one possible use, provided its collection uses the same labels. The available evidence is the prose that the reviewer wrote. Fields such as beer name, brewery identifier, alcohol content, and numerical taste score stay outside the feature matrix.

The beer identifier still has an important job behind the scenes. It tells us which rows describe the same product, so the experiment can keep them together. The style stored on the beer is our reference answer. That makes this a supervised, multiclass classification problem. Agreement with a catalog label is measurable. Whether two people would independently taste a beer and agree on its style is a different question that these records cannot settle.

### Slide 3 · 2:02–3:06 · A review is one row. A beer can have thousands.

*Open the dataset summary in the workbook and point to the review and beer counts.* [Workbook · 2. Data and exploration](workbook.html#section2)

The local course file contains 50,000 reviews from the BeerAdvocate archive. The records in this extract range from 1999 through early 2012. On the site, reviewers entered text alongside numerical ratings for qualities such as appearance, aroma, palate, and taste. A beer identifier links many different people's notes to the same product. Counting identifiers in the raw file produces just 1,923 distinct beers, spread across 95 catalog styles. The most-reviewed beer alone accounts for about one row in twenty.

That matters long before any model fits a word. Suppose two thousand descriptions of one unusually smoky beer are divided randomly among training and test. The test then mostly asks how well the model recognizes more descriptions of a familiar product. Even a sensible feature, like a recurring ingredient, could act as a fingerprint for that beer. Counting distinct products alongside review totals is the first clue that a row-level split would answer the wrong question for this project.

[UC San Diego BeerAdvocate course data](https://mcauleylab.ucsd.edu/public_datasets/cse158/data/beer/)

### Slide 4 · 3:06–4:17 · Some distinctions are finer than others

*Use the six-label profile. Point to the contrast between IPA and witbier.* [Workbook · 2. Data and exploration](workbook.html#Count-products-as-well-as-reviews)

Why these six styles? Some are natural neighbors, and another has a much more distinctive vocabulary. Three are hop-forward American styles. An American pale ale and an American IPA can both prompt a reviewer to mention pine, citrus, or bitterness. The double or imperial IPA adds a distinction that might be expressed in terms of strength or intensity. The two wheat styles offer a second close comparison. Both might attract comments about cloudy appearance and spice. American Porter offers a different reference point with dark-malt descriptors such as the coffee in the opening example.

After cleaning, those labels contain 13,288 reviews from 397 beers. American IPA alone has 4,110 reviews across 122 beers, while witbier has 162 reviews across just 24 beers. The model still has to choose between all six labels for every review. These groupings only help us think about which substitutions would be understandable. The sample leaves out many styles, including stout. Recovering porter in this experiment consequently demands less than distinguishing porter from every dark beer in the full catalog.

### Slide 5 · 4:17–5:29 · A split by beer protects the question

*Show the split table and the assertion that each beer belongs to one fold.* [Workbook · Split whole beers](workbook.html#Split-whole-beers)

Follow the beer identifier through the preprocessing cells. Empty review text contributes no evidence. Repeated normalized text can turn a copy into an easy apparent success, so the workbook cleans the text and removes duplicate copies before fitting. It then arranges beers by their recorded style, shuffles the unique beer identifiers within each style using a fixed seed, and assigns those identifiers to training, validation, and test. The code assigns close to 20 percent of each style’s beers to validation, another 20 percent to test, and the rest to training.

Every review inherits the assignment of its beer. An immediate check is that the three identifier sets have empty intersections. Still, the review counts in each partition do not have to follow the same ratio. A beer with hundreds of reviews could land in any of the three. The resulting test measures transfer to other beers represented in this sample. In fact, 67 of the 79 test beers share a brewery with a development beer. This experiment measures transfer to new beers, and the design places no time barrier between them.

### Slide 6 · 5:29–6:35 · How much influence should one beer have?

*Show the training-cap function and the before-and-after row counts.* [Workbook · Split whole beers](workbook.html#Split-whole-beers)

There are two separate sources of imbalance. A style may have unusually many training examples, and a particular beer may account for a large fraction of one style. Give every row the same influence, and a popular beer can dominate the training vocabulary. The workbook limits each training beer to at most 25 sampled reviews. A beer with three reviews keeps all three. A beer with four hundred contributes at most 25, so those notes still have some influence without filling the entire class.

That cap takes the initial training set from 9,288 reviews to 1,889. The classifier also gives each class the same total sample weight during fitting. Sampling still leaves variability. One fixed seed gives a repeatable set of retained notes, and there can be rare vocabulary in the unsampled notes. At evaluation time the model is scored on held-out reviews under a weighting rule that explicitly accounts for beer and style. We can examine row-level metrics alongside that rule.

### Slide 7 · 6:35–7:43 · What can a unigram count model learn?

*Show the majority prediction and the count-vectorizer branch of the model builder.* [Workbook · Fit the text classifiers](workbook.html#Fit-the-text-classifiers)

Start with a predictor that gives every review the most frequent training label. It sets a floor and reveals the effect of class frequencies on accuracy. The stronger baseline uses multinomial naive Bayes on word counts. Imagine two classes in which the word coffee appears at different rates. The model learns a smoothed rate from each class's training documents. At prediction time each occurrence of coffee adds a term to that class's log score. Add contributions from the other words and a prior for the class, then take the largest score.

Adding one to each count gives coffee a small positive probability even in a class whose training reviews never used it, provided it appears in the training vocabulary. In code, fitting mostly amounts to counting, so it is inexpensive even with a large vocabulary. Its assumption that terms offer independent evidence given a style is also a restriction. Words like roasted and malt can travel together. Counting each piece of evidence independently can overstate how much support that phrase provides.

### Slide 8 · 7:43–8:51 · What changes when word order enters the model?

*Walk through the vectorizer and classifier lines shown here.* [Workbook · Fit the text classifiers](workbook.html#Fit-the-text-classifiers)

The second text model uses individual words and adjacent word pairs. For example, orange and peel can each receive a weight, and orange peel can receive its own. In the first two lines, minimum document frequency equal to two excludes features found in a single training document. Sublinear term frequency dampens repetition inside a document. Inverse document frequency lowers the influence of expressions that appear throughout the training corpus. Length normalization makes a short tasting note and a long essay more comparable. Training documents determine the vocabulary and its document frequencies.

A previously unseen phrase cannot quietly become a feature just because it appears in the test set. The resulting vector is sparse because one review uses a small fraction of the full vocabulary. Multinomial logistic regression computes one score per style by combining active feature weights. Training favors coefficients that assign higher probabilities to the recorded labels. Regularization constrains their size, which matters when a rare two-word phrase would otherwise look perfectly predictive after only a few training examples.

### Slide 9 · 8:51–9:56 · Would the model still work without style words?

*Point to the mask examples in the workbook.* [Workbook · Mask style words](workbook.html#Mask-style-words)

A review can contain its own answer. Someone may call a beer a porter in the opening line. Another person may write that a beer tastes more like a porter than an IPA. In the first case, a style word supplies the right answer. In the second, the same word could point in the wrong direction. To measure the net effect, the workbook runs a separate experiment with a fixed vocabulary of style terms, common abbreviations, and modifiers removed from the input.

The same rule operates at training, validation, and test time. Retraining matters. A classifier trained on full reviews can put a lot of weight on IPA. Abruptly erasing that term at prediction time only measures how that particular fitted classifier handles a missing feature. Refitting gives the second model an opportunity to learn from the remaining words. A list like this will inevitably leave some style hints and can also remove words that describe a genuine characteristic of the beer.

### Slide 10 · 9:56–10:57 · Select the penalty on validation beers

*Show the validation table. Point to the best C in each row.* [Workbook · Choose regularization on validation beers](workbook.html#Choose-regularization-on-validation-beers)

The modeling cell tries three values of C, the inverse strength of the penalty. A smaller value shrinks the weights more. For each value the code fits the complete pipeline on training beers and calls predict on validation reviews. The workbook's validation table favors C equal to one for full text. For masked text, the strongest penalty in this small search wins. Perhaps removing high-value cues leaves a noisier vocabulary, but these three scores alone cannot establish that mechanism.

The next cell locks in those choices and joins training and validation beers for the final fit. The same 25-review cap now leaves 2,426 development reviews for the text models. The majority baseline takes its label from the full development review counts. Only after setting these choices do we evaluate on 79 other beers. That gives us a test comparison in which the winning penalty did not depend on the test labels.

### Slide 11 · 10:57–11:59 · Which review gets a vote?

*Give the audience a moment to compare the two averages.* [Workbook · Count a beer once](workbook.html#Count-a-beer-once)

Here is a small example you can calculate without running the notebook. Suppose that one style contains two test beers. A popular beer has one hundred reviews, of which ninety receive the correct label. A second beer has ten reviews, of which two receive the correct label. Pooling the rows produces 92 correct out of 110, or about 84 percent accuracy. Giving the two beers equal weight produces a different answer.

Their accuracies are 90 percent and 20 percent, whose average is 55 percent. The model is struggling on the second beer, and the second calculation makes that visible. The project's primary metric adds one more averaging step. Compute that beer-level average separately inside each true style, then average the six style values. Under this rule the question is how well to expect a model to do when choosing a style uniformly, then one of its beers uniformly, then a review of that beer.

### Slide 12 · 11:59–13:00 · Do the averaging in the right order

*Walk through the two grouped means in the workbook.* [Workbook · Count a beer once](workbook.html#Count-a-beer-once)

In the evaluation cell, start by comparing predicted style with recorded style for each review. Every row now has a zero or a one. The first mean combines the reviews of a single beer into its fraction correct. The second mean combines those fractions inside a true style, and the last mean combines the style scores. Notice that this is different from predicting one label from all the text for a beer. Each original review still receives its own prediction.

The two companion measures answer other questions. Ordinary accuracy treats every row as equally likely. Macro-F1 computes precision and recall for each style, combines them through their harmonic mean, then averages across styles. That makes it sensitive to a classifier that predicts a style too often. It still counts reviews inside each class. Reporting all three tells us how the answer moves when we give different examples or different kinds of error more influence.

### Slide 13 · 13:00–14:04 · How did the four predictors do?

*Read the first numeric column down before moving across the metrics.* [Workbook · Score the held-out beers](workbook.html#Score-the-held-out-beers)

Read down the first numeric column. The majority model always guesses IPA, so with six equally weighted styles it earns one sixth. Naive Bayes reaches 73.3 percent. The full logistic model reaches 75.5 percent. Without the listed style cues, the refitted logistic model reaches 63.5 percent. Moving one column to the right, the full model correctly labels 73.7 percent of all 2,669 test reviews. Over half of those reviews are for double IPAs, although there are just eleven double IPA beers in the test set.

That concentration helps explain why the row-level and beer-level summaries ask different questions. The last column reports the mean style F1, with the full model at about 0.70. It has the largest point estimate on each summary in this table. The gap to naive Bayes is much smaller than the gap to the constant predictor. We need an uncertainty estimate to describe how secure that ordering is.

### Slide 14 · 14:04–15:07 · Which gains survive resampling beers?

*Point to zero between the two endpoints of the naive Bayes interval.* [Workbook · Resample beers for uncertainty](workbook.html#Resample-beers-for-uncertainty)

For a more honest comparison, keep all the reviews of a beer together. The bootstrap cell starts with one row per beer and a score for every model on that beer. Within each style it samples beers with replacement, drawing as many as the style originally contained. The same sampled beer indices are used for all four predictors. That pairing keeps easy or difficult beers aligned when subtracting scores. Repeat the computation two thousand times and read the middle 95 percent of score differences.

Full text exceeds masked text by 12 percentage points, with an interval from 6.9 to 17. The advantage over naive Bayes is just 2.2 points, and its interval spans both negative and positive values. These data provide clearer support for the value of the retained style terms than for a ranking between the two full-text classifiers. The intervals condition on the models already fitted and on the held-out beers available here.

### Slide 15 · 15:07–16:05 · Pale ale loses the most after masking

*Point to pale ale, then porter. Show the top-term table in the workbook.* [Workbook · Look inside the word weights](workbook.html#Look-inside-the-word-weights)

The average twelve-point drop hides a much sharper loss for pale ale. Its beer-balanced recall falls from about 76 percent to 25 percent. In the full model, pale, pale ale, and the abbreviation APA all receive strong positive weights. After masking, hops and hop feature prominently for pale ale and for IPA. Those words describe many beers in both groups. Porter behaves differently. Its recall stays close to 98 percent in both runs, and several of its highest-weight remaining terms are chocolate, coffee, and roasted.

Remember the opening review. The model's learned associations are consistent with the language in that note. They are associations, so a high positive coefficient for coffee does not prove any particular ingredient is present. Likewise, the twelve-point aggregate change measures the entire masking rule. It can remove a comparison to another style or a word like white that describes the foam.

### Slide 16 · 16:05–17:17 · Which wrong answers recur?

*Trace the witbier row across the confusion matrix.* [Workbook · Read the confusion matrix](workbook.html#Read-the-confusion-matrix)

Read from a true style across its row in the confusion matrix. Among double IPA beers, an average 25.3 percent of their reviews are assigned ordinary IPA. Going the other direction, 17.4 percent of IPA reviews by the same weighting are assigned double IPA. One misclassified double IPA review even describes a characteristic as “more akin to the levels of a regular ipa.” A model that sees “regular IPA” but misses the comparison has a plausible route to the wrong label. Now look at the wheat styles.

An average 40 percent of witbier reviews are called hefeweizen. The reverse confusion is only about one percent. One might be tempted to call this a general rule about wheat beers. The test has just five witbiers with nineteen reviews between them. A single witbier carries one fifth of that row. Similarly, the strong hefeweizen result comes from only seven beers. This is why the workbook puts beer counts alongside the confusion matrix. A model can find sensible words and still produce a very uncertain estimate for a sparsely observed catalog category.

### Slide 17 · 17:17–18:25 · What else has the archive been used to predict?

*Show the workbook references. Point to the differences in label space and split.* [Workbook · 5. Related work and conclusions](workbook.html#section5)

McAuley, Leskovec, and Jurafsky studied more than one and a half million BeerAdvocate reviews as part of their work on multi-aspect reviews. Their models linked sentences to aspects, identified which sentences explained a rating, and recovered missing aspect scores. This helps explain a choice in our project. Two people can describe the same flavor and disagree about whether they enjoyed it. Here the target is the beer's catalog style. Words pointing to what the reviewer experienced may therefore be informative even when the overall sentiment differs.

A closer comparison comes from Braun and Timpe's UC San Diego project. They reported 87 percent accuracy after removing the three target words for lager, IPA, and stout. Their review-level random split allowed reviews of the same product on both sides, and they reported that explicit beer names were predictive. Our masked model's 62.2 percent review accuracy is lower, but it has to separate six finer labels and predict for held-out products. A numerical ranking between those studies would be misleading.

[McAuley, Leskovec & Jurafsky, 2012](https://web.stanford.edu/~jurafsky/icdm2012.pdf) · [Braun & Timpe, 2015, section 7.6](https://cseweb.ucsd.edu/classes/wi15/cse255-a/reports/wi15/Benjamin_Braun_Robert%20Timpe.pdf)

### Slide 18 · 18:25–19:30 · What can one tasting note tell us?

*Return to the opening prediction and finish with the test you would run next.* [Workbook · 5. Related work and conclusions](workbook.html#What-the-result-supports)

Return to the opening question. On held-out beers in these six categories, the full-text model reached 75.5 percent style-and-beer-balanced recall. The simpler count model was competitive. Removing known style cues reduced recall, especially for American pale ale, yet left enough information for strong porter predictions on these beers. If I used this for cataloging, I would treat a prediction as a suggested category for a person to check.

A stout supplied to this six-way classifier must be assigned one of the six labels whether it fits or not. And because the archive comes from people reviewing beers they chose to discuss, even a very good score would say little about the average drinker or a collection of blind tasting notes. A clear next test would be to obtain notes written without seeing a label, include more breweries and witbiers, and repeat the same beer-level evaluation. That would test how much of the remaining signal survives when the writer cannot read the label.

## After recording

1. Export the recording as an MP4. Play the opening, a code walkthrough, and the final slide to check that the narration is audible and the content is legible.
2. Upload the MP4 to Google Drive, enable **Anyone with the link** as a viewer, and verify that the video downloads in a signed-out browser. The assignment also accepts a publicly viewable YouTube link.
3. Fill the provided empty `video_url.txt` with the video URL on a single line before submitting. Submit that file and `workbook.html` to Gradescope. The grader checks Drive submissions for MP4 format and a size above 1 MB.
4. When the peer-grading assignment opens, submit an empty `responses.txt` there to receive the assigned projects. Complete the evaluations using the issued format and upload the filled file.
