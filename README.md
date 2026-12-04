# AI Career Guidance and Skill Gap Analysis Chatbot

A Python-based career guidance chatbot built in **Google Colab** using
**Gradio**, **scikit-learn**, and web scraping. It helps users explore
suitable career paths, compare their current skills with career
requirements, and find career-related information collected from
selected public websites.

## Features

-   **Career recommendations:** Suggests up to five career paths based
    on the user's education, interests, and current skills.
-   **Skill gap analysis:** Shows skills that match each recommended
    career and skills the user may need to improve.
-   **Website-based chatbot:** Searches the text collected from selected
    career and technology webpages and returns relevant information with
    source links.
-   **Website data view:** Displays the webpages successfully collected
    and the amount of text retrieved.
-   **Simple interface:** Provides three tabs through a Gradio web
    interface.

## Technologies Used

-   Python
-   Google Colab
-   Gradio
-   Requests
-   BeautifulSoup
-   Pandas
-   Scikit-learn (TF-IDF Vectorizer and cosine similarity)
-   RobotFileParser (to check website `robots.txt` permissions)

## Websites Used

The notebook is configured to collect information from these public
webpages:

1.  [Python -- About](https://www.python.org/about/)
2.  [MDN -- Learn Web
    Development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
3.  [Kaggle Learn](https://www.kaggle.com/learn)

The scraper checks each site's `robots.txt` rules before requesting the
page. A page may be skipped if access is restricted, unavailable, or
does not return usable HTML content. The chatbot uses only pages
successfully collected during that notebook run.

## How It Works

1.  The notebook installs the required Python libraries.
2.  It checks the website's scraping permissions and collects readable
    page content.
3.  A built-in career dataset provides six career options: Python
    Developer, Web Developer, Data Analyst, Machine Learning Engineer,
    Cybersecurity Analyst, and UI/UX Designer.
4.  TF-IDF vectorization and cosine similarity compare the user's
    education, interests, and skills with the career descriptions and
    skill lists.
5.  The system displays the top five matches, similarity scores,
    matching skills, and skills to improve.
6.  For chatbot questions, TF-IDF and cosine similarity identify the
    most relevant collected webpage content and display its source link.

## Run the Project in Google Colab

1.  Open [Google Colab](https://colab.research.google.com/).
2.  Upload `ai_powered_career_guidance_and_skill_gap_analysis.ipynb`.
3.  Open the notebook.
4.  Run all cells from top to bottom in order.
5.  Wait for the website collection step to finish.
6.  When the Gradio app launches, open the generated public link to use
    the chatbot.

> Internet access is required for package installation and website
> collection. The public Gradio link is created when the notebook is
> running and may stop working after the Colab session ends.

## How to Use

### 1. Career Recommendations

-   Enter your education.
-   Enter your interests (for example: Python, AI, or Web Development).
-   Enter your current skills (comma-separated).
-   Click **Recommend Careers**.
-   Review the career matches, similarity scores, matching skills, and
    skills to improve.

### 2. Career Guidance Chatbot

-   Open the chatbot tab.
-   Ask a question related to the collected website information.
-   Review the relevant text and use the source link to read the
    original webpage.

### 3. Collected Website Data

-   Open this tab to view which webpages were successfully collected
    during the current run.

## Important Notes and Limitations

-   This project uses **TF-IDF and cosine similarity**, a text-matching
    approach. It does not use a generative AI model or an external AI
    API.
-   Career options and their required skills are defined in the
    notebook's sample dataset. They are not automatically extracted from
    the websites.
-   The chatbot retrieves and displays relevant excerpts from collected
    pages; it does not generate original answers or guarantee that every
    question can be answered.
-   Website layouts, access rules, network availability, and page
    content can change. Therefore, the number of pages collected may
    vary between runs.
-   Recommendations are intended for learning and exploration, not as a
    guaranteed career decision.

## Future Improvements

-   Expand the career dataset with more roles and detailed skill
    requirements.
-   Add learning resources and course recommendations for missing
    skills.
-   Improve information retrieval and provide concise, context-aware
    answers.
-   Add user profiles and save recommendation history.
-   Evaluate recommendation quality using a larger, verified career
    dataset.

## Author

**Dhilu Fathima**\
BCA Student \| Interested in Python, Artificial Intelligence, Web
Development, and Data Analytics

------------------------------------------------------------------------

*Developed as an academic project to explore career recommendations,
skill gap analysis, and website-based information retrieval using
Python.*
