# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?

For my second visualization I use the matplotlib package in python to create my visualization. I use this software because it is free and widely available to the public. It is also highly reproducable since the code can be taken by other researchers and run in the exact same way that it was originally.

    > Who is your intended audience? 

My intended audience for this visualization is the TTC itself and the regular riders that want to be informed about when the peak time is for the TTC. This is an important audience since the ridership of the subway and other transit options has a major relationship with the economic health and well being of the city. Knowing when to prepare for the most busy times of year is helpful for ensuring that the system can handle the increase capacity.
    
    > What information or message are you trying to convey with your visualization? 

I am trying to convey that there are 3 main spikes in ridership traffic alongside a general early winter rise in ridership. While the increased traffic in November, December and January can likely be explained by the frigid winter weather, the spikes in March, June and September are less easy to explain.  Regardless of explanation, the consequences of these spikes is important to understand and this visualization indicates clearly when there have been spikes in the past. The main takeaway is that the rideship is not uniformly spread throughout the year and there are important causes and consequences that could be explored further.
    
    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

The design aspects I considered when making this visualization were how to convey my message about the spikes in ridership without making the graph too crowded. I also did not want to convey a continous nature of the data since I do not have data for individual days and a line graph may confuse the reader into thinking that the connection between months is more meaningful than the data can support. To do this I used a bar graph with the individual months and the ridership in the dataset assigned to each of those months. This satisfies the message I am sending while not making the visualization too crowded or increasing cognitive load.
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

I ensured this data visualization is reproducable by using python which allows me to share the code and data with other researchers so they can see the decisions I made and can try the visualization out for themselves. The data source is also widely available which allows other researchers to try the same data and code I ran and see if the results replicate.
    
    > How did you ensure that your data visualization is accessible?

 I ensured my data visualization is accessiable by choosing a dark red colour for the bars and ensuring they are spaced far enough apart to denote differences. The potential for red-green colour blindness to affect interpretation is not an issue here becuase the color is purely aesthetic and not crucial to the understanding of the visualization. I also made sure that the labels were clearly marked and that the months were in order so that it logically follows the expectations of the viewer.
    
    > Who are the individuals and communities who might be impacted by your visualization?  

The viewers who might be impacted by my visualization are the TTC and the curious citizens that want to know when the peak time of the subway are so that they can avoid it or take advantage of the higher than usual ridership. This visualization may also be of use to researchers and businesses that may seek to take advantage of trying to understand these trends further and leverage them into theory development or incresed sales. Generally I think this visualization can be used as a justification for further research into the spikes in ridership rather than being the sole evidence for any argument. The TTC may be able to plan their spending to be correlated with the increased ridership because this would also be when their most revenue from riders would be coming in. Understanding the ebbs and flows of ridership is greatly beenficial for better understanding how the TTC integrates into the larger trends of the city.
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

This dataset is limited by the amount of information it includes so exclusion and inclusion are simplified. I chose to include the month of ridership and the overall tally of riders for each month in the dataset. I excluded the specific years of ridership since the simplified riders per month framing was more efficent for making my point about the spikes in ridership during certain months.
    
    > What ‘underwater labour’ contributed to your final data visualization product?

The underwater labour for this data visualization is the work done by the fare collection software that tracks ridership down to the level of detail necessary for this visualization to be made. Without this software and the time spent to develop it, the data would not be available for this visualization. The time spent developing python and the matplotlib package also facilitates the easy creation of a visualization like this. Together these sources of underwater labour contribute to me being able to convey my message about ridership with this graphic.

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
