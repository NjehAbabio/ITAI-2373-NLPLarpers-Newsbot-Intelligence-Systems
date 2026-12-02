# ITAI-2373-NLPLarpers-Newsbot-Intelligence-Systems
This is the GitHub for the Final project of ITAI 2373
# Newsbot intelligence Systems2.0

I built NewsBot for my ITAI 2373 Natural Language Processing course at Houston Community College. The project started as a midterm notebook where I analyzed BBC News articles. For the final project, I turned the topic-discovery part into a web app so someone could explore the results and try an article of their own.

## App versions

**Current app — Google Colab (in development).** Newsbot intelligence Systems2.0 runs a Gradio interface from `NewsBot_2_Colab_Fixed.ipynb`. The **Explore topics** tab shows the most heavily weighted words for each of five topics alongside a BBC article excerpt. The **Test an article** tab accepts a new passage and shows its estimated share for each topic.

**Prototype — first web app.** The first version introduced the topic explorer and article tester. [Open the original prototype](https://newsbot-2-itai2373.limitlesspaddock5.chatgpt.site).

## Run the current app in Google Colab

1. Open `NewsBot_2_Colab_Fixed.ipynb` in Google Colab and scroll to **Newsbot intelligence Systems2.0 web app**.
2. Run the three code cells in that section in order. If prompted, select the BBC News training CSV containing the `Text` column.
3. The setup cell prints `Ready: 1,440 BBC articles and 5 topics.` when it finishes with the project dataset. Run the final cell to display the app, and keep the Colab session running while you use it.

## Try it

Explore a discovered topic and read its top words. What would you call that topic based on those words alone? Then test a short news passage of your own. A story about a football club signing a sponsorship deal is a good example because its vocabulary crosses sports and business. Compare the result with how you would describe the story.

## From the notebook to the app

In the midterm, I used TF-IDF features to compare Naive Bayes, logistic regression, and SVM classifiers on BBC news categories. A confusion matrix helped me see which categories the models mixed up. I also used VADER to score sentiment and spaCy to identify people, places, and organizations mentioned in the articles.

The web app grew out of a different question I explored in that notebook: **What themes can a model discover if I leave out the BBC category labels?** I used Latent Dirichlet Allocation (LDA) to find groups of words that often appeared together. Word clouds helped me inspect those groups and decide what each one seemed to represent.

## What was difficult

- **Giving a topic a meaningful name.** LDA gives me a list of weighted words. Choosing a label is my interpretation. A word like *market* could fit a story about finance or football transfers, so I learned to look at the surrounding words before naming the topic.
- **Deciding what belonged on screen.** In my notebook, I could scroll back to the code to remember what an output meant. A classmate opening the app would only see the result. I narrowed the interface to two things someone could actually do: explore a topic and test an article.
- **Explaining a mixed result.** An article can cover more than one subject. The difficult part was explaining why the strongest topic could make sense even when it captured only one part of the story. That changed how I read the output myself.

## What I took away

Building NewsBot changed the question I ask after running a model. In the midterm, I wanted to know how often a classifier got the category right. By the time I built the app, I also wanted to know whether I could show a classmate a result, point to the words behind it, and explain where my own judgment came in.

## Contributors

- **Emmanuel Ababio Atta Njeh** — project author
- **Adedokun Owoyomi** — collaborator

ITAI 2373 · Houston Community College · Fall 2026
