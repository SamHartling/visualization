# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?

For my first data visualization I used tableau public to create an interactive visualization of Toronto Transit Commission (TTC) Ridership volume before and after the COVID-19 pandemic. I used publictableau because it allows for a minimalist design to tell a strong story while provding more details to curious viewers that hover over the different points on the visualization. This combination allows for a powerful yet simplistic graphic that contains transparency below the surface.

https://public.tableau.com/app/profile/sam.hartling/viz/TheNewNormalforTorontoTransitRideshipAfterCOVID-19/Sheet1

    > Who is your intended audience? 

My intended audience for this visualization is the policy / research audience that could take a visualization like this and use it as a starting point for invesigating why riders are not showing up in the volume that they did previously and also how this rapid decrease in ridership affects the funding and maintainence of the TTC network across the city. In brief, this visualization can guide research into the causes and consequences of ridership not returning to pre-pandemic levels.
    
    > What information or message are you trying to convey with your visualization? 

I am trying to convey that even when the world seemingly returned to normal after the COVID-19 pandemic, ridership in the TTC system has not returned to pre-pandemic levels. It is a simple story to tell but this visualization does so effectively by showing the rapid decrease and lacklustre recovery in a continuous line. This is an important story to tell because viewers may be unaware that levels of ridership have not returned to normal and may wonder why the TTC is lacking the funding to better maintain or expand their services.
    
    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

When designing this plot, I was choosing between a bar plot and a line plot to be able to show the rapid decrease and that levels of ridership reamin below 2008-2019 levels. I ended up choosing a line plot because of the continuous nature of the line element that conveys time progressing and a trend emerging that a bar plot does not convey as effectively. The bars also add too much visual clutter for such a long time span (18 bars) and I felt that this took away from the simplicty of the story I am telling in this visual.
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

Public tableau is not a reproduciable tool in the sense that there is no code available to run the exact same procedure as another researcher. Where public tableau does provide reproducability is that it is a free software and if another researcher had the same dataset downloaded, they would be able to input the variables and reproduce the visualization without difficulty. The data is also publically available and cited in the bottom of the visualization to ensure researchers can attempt their own analysis to confirm my results.
    
    > How did you ensure that your data visualization is accessible?

I ensured that my data visualization is accessiable by choosing a dark line for the line plot. This line would be visible to anyone with visual impairments and the color choice does not impact the interpretability of the visual. I also chose a simple line graph to tell my story wihtout the visual clutter of a bar plot and used the white space to give every element space to be seen and distinguished by viewers.  
    
    > Who are the individuals and communities who might be impacted by your visualization?  

My visualization could impact transit activists, the TTC, city hall, and city residents that are voters in municiple elections. Transportation is a major element of muncipal politics and these stakeholders could use this visualization to argue for different interpretations of the rapid decline and lack of recovery for TTC ridership after COVID. While the conclusions drawn from this graph may vary widely, the interpretation that ridership has not recovered since COVID is the key takeaway which can then be used by the viewer how they see fit. The transit activists may use this visual to argue for more non-fare funding for the TTC since revenue from riders would be down. City councilors or reisdents that do not use the TTC may argue that less people are riding since COVID - due to fear or remote work oppurtunities - so therefore less funding should be allocated to the TTC.
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

My chosen data set is relatively simple which means that inclusion and exclusion criteria was not difficult. I included yearly rider values and the year those values occured in to tell my story about ridership not recovering after COVID. I excluded the month of ridership  because it tells a different story and is better suited for its own graphic rather than adding to the complexity of this story.
    
    > What ‘underwater labour’ contributed to your final data visualization product?

The underwater labour that contributed to this data visualization is mainly from the city employees that developed the fare tracking system that generates datasets like the one used in this visualization. Without generating this data, there would not be a visualization of this story. The other underwater labor is the development of public tableau which allows me to easily create a visualization that would have taken much more time and effort in the past without the help of their software. Together this labour means that this visual was easy to make and customize rather than difficult and stubborn. 

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-16`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * Two distinct data visualizations (for example, PNGs, PDFs, or screenshots)
        * Two Markdown files answering all questions for each visualization (including a link to your dataset in both files)
        * One Python file contains the complete code and visualization, and another file (with or without code) contains the visualization.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
