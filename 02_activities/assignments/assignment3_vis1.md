# This markdown file is to answer questions regarding the first visualization for assignment 3.
# Same dataset for both visualizations
# Data source: https://open.toronto.ca/dataset/apartment-building-evaluation/

> What software did you use to create your data visualization?
I used the Python language, through Visual Code. Code is available as "assignment3_vis1_code.ipynb". Output figure is available as "assignment3_vis1_python_building_evaluation_score.png".

> Who is your intended audience? 
Area / neighbourhood building residents in City of Toronto. In addition to residents, these visualizations can be used by local government to highlight which areas may require more attention / city resources for improving residential building conditions. 
    
> What information or message are you trying to convey with your visualization? 
Main message: to summarize median over-all evaluation scores of residential buildings by area. I wanted to summarize the main takeaway for building evaluation. The input excel sheet has 71  columns, majority of which are aspects of evaluation criteria (garbage, pest, electrical services, laundry etc). The overall score summarizes entries for each category, so to simplify I picked the category that encompasses the rest of the data categories and their respective scores. I used general neighbourhood names vs coordinates which are all also a data input in the excel sheet. 
    
> What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
I provided clearly labelled axis titles. My figure is simple and did not need a legend. I used vibrant distinguishable colours. I sorted my values to show trends easily. 
    
> How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
I used a publicly available dataset and readily available visualization packages, therefore my visualization is reproducible.
    
> How did you ensure that your data visualization is accessible?  
I used high-contrast colour palettes, clear titles, a white background with black text. I simplified my dataset for ease of viewing. 
    
> Who are the individuals and communities who might be impacted by your visualization?  
Ideally tenants in lower-scoring will be recognized, so that they can benefit from future residential projects. 
    
> How did you choose which features of your chosen dataset to include or exclude from your visualization? 
I chose the features that are easy to visualize and easy to create a relationship between. I do not have the expertise to prioritize 
each category that creates evaluation scores for residential buildings so I selected the datapoints that are most reasonable and clear to compare. 

> What ‘underwater labour’ contributed to your final data visualization product?
This dataset is published by Municipal Licensing & Standards/ RentSafeTO.The surveyers and staff are responsible for putting together this city wide dataset. Employees from other projects from the city were responsible for long term data collection regarding buildings (building plans, year of building). The data was provided on the City's website in a easy-to-navigate .csv file. 