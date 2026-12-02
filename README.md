# Newsbot intelligence Systems2.0

We built NewsBot for our ITAI 2373 Natural Language Processing course at Houston Community College. The project started as a midterm notebook where we analyzed BBC News articles. For the final project, we turned the topic-discovery part into a web app so someone could explore the results and try an article of their own.

**Midterm Repository:** https://github.com/NjehAbabio/ITAI2373-NewsBot-Midterm 


## App versions

**Current app — Google Colab (in development).** Newsbot intelligence Systems2.0 runs a Gradio interface from `NewsBot_2_Colab_Fixed.ipynb`. The **Explore topics** tab shows the most heavily weighted words for each of five topics alongside a BBC article excerpt. The **Test an article** tab accepts a new passage and shows its estimated share for each topic.

**Prototype — first web app.** The first version introduced the topic explorer and article tester. [Open the original prototype](https://newsbot-2-itai2373.limitlesspaddock5.chatgpt.site).

## Run the current app in Google Colab

1. Open `NewsBot_2_Colab_Fixed.ipynb` in Google Colab and scroll to **Newsbot intelligence Systems2.0 web app**.
2. Run the three code cells in that section in order. If prompted, select the BBC News training CSV containing the `Text` column.
3. The setup cell prints `Ready: 1,440 BBC articles and 5 topics.` when it finishes with the project dataset. Run the final cell to display the app, and keep the Colab session running while you use it.


## Try it

Explore a discovered topic and read its top words. What would you call that topic based on those words alone? Then test a short news passage of your own. A story about a football club signing a sponsorship deal is a good example because its vocabulary crosses sports and business. Compare the result with how you would describe the story.

## Testing and results

### Current Colab app

We tested the Python functions behind both Gradio tabs using the BBC training CSV. The setup produced 1,440 unique article texts and five LDA topics.

| Test | Observed result |
| --- | --- |
| Explore each of the five topics | Each topic returned a top-word chart and a matching BBC article excerpt. |
| Score a new passage | “The central bank raised interest rates as inflation hit businesses.” received an 89.9% share for Topic 4. Its leading words were *said*, *mr*, and *government*. This percentage describes the topic mix for this one passage. |
| Submit an empty text box | The app prompted the reader to paste a headline or article. |
| Submit only an unfamiliar word such as `zzzzzz` | The app reported that no words matched the BBC vocabulary and suggested a longer excerpt. |

**Multilingual testing.** We tested five English stories and their translations. Three pairs kept the same top topic. The Spanish business story and the German technology story switched topics.

### Midterm classifier benchmark

On a separate test set of 298 English BBC articles, logistic regression predicted 290 categories correctly. Overall accuracy was **97.32%**, and balanced accuracy was **97.01%** when each category received equal weight. Four politics articles and four technology articles accounted for the eight errors. These scores measure the midterm classifier’s ability to predict BBC category labels. The Colab app uses LDA to estimate topic shares.

## From the notebook to the app

In the midterm, we used TF-IDF features to compare Naive Bayes, logistic regression, and SVM classifiers on BBC news categories. A confusion matrix helped us see which categories the models mixed up. We also used VADER to score sentiment and spaCy to identify people, places, and organizations mentioned in the articles.

The web app grew out of a different question we explored in that notebook: **What themes can a model discover if we leave out the BBC category labels?** we used Latent Dirichlet Allocation (LDA) to find groups of words that often appeared together. Word clouds helped us inspect those groups and decide what each one seemed to represent.

## What was difficult

- **Giving a topic a meaningful name.** LDA gives us a list of weighted words. Choosing a label is our interpretation. A word like *market* could fit a story about finance or football transfers, so we learned to look at the surrounding words before naming the topic.
- **Deciding what belonged on screen.** In our notebook, we could scroll back to the code to remember what an output meant. A classmate opening the app would only see the result. We narrowed the interface to two things someone could actually do: explore a topic and test an article.
- **Explaining a mixed result.** An article can cover more than one subject. The difficult part was explaining why the strongest topic could make sense even when it captured only one part of the story. That changed how we read the output ourselves.

## What we took away

Building NewsBot changed the question we ask after running a model. In the midterm, we wanted to know how often a classifier got the category right. By the time we built the app, we also wanted to know whether we could show a classmate a result, point to the words behind it, and explain where our own judgment came in.

## Contributors

- **Emmanuel Ababio Atta Njeh** — project author
- **Adedokun Owoyomi** — collaborator

ITAI 2373 · Houston Community College · Fall 2026
