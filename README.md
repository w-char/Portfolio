# Analytics Work
## MasterControl

### Business Problem & Project Objective
The goal of this project is to identify accounts, industries, and company characteristics with a higher likelihood of converting for the Mx product, as this would increase sales and create a more efficient market-targeting strategy. MasterControl’s Manufacturing Solutions product (Mx) is significantly underperforming in comparison to its Quality Solutions product (Qx) and this project will aim to generate a healthier sales pipeline, discover potential cross sell opportunities, and provide a more comprehensive understanding of its customer base.

### Group Solution

Our group's solultion to MasterControl's project was to use a Logistic Regression Model as a baseline to evaluate the data which had a very strong performance while keeping the model interpretable. We used this model to identify what characteristics made customers more likely to convert to Mx. What we found was that the ideal Mx customer is a small or medium CMO or CDMO company in pharma or medical device. MasterControl should target VP or Head level contacts and avoid Priority 2 leads because they make up more than half of all Mx leads but only close at 4%. On channels, inbound and SEO had the best leads so more budget should be allocated to them.

Our Logistic Regression Model had an AUC of 0.816

### Individual Contribution

My individual contributions and efforts towards this group project include the following:
- EDA Individual Notebook (Used for data exploration and team efforts in exploring possible focus points for MasterControl)
  - Examine Data
      - Check for missing values
      - Factor necessary data
  - Define Target Variable
    - Create a binary conversion variable based on next stage (SQL, SQO, or Won)
    - Calculate the overall conversion rate
  - Mx Subset Analysis
    - Filter data to Mx product only
    - Calculate the Mx baseline conversion rate
  - Mx Conversion by Industry
    - Bar plot of conversion rate by industry 
    - Scatter plot of conversion rate vs. number of leads per industry
  - Mx vs. Qx Comparison
    - Scatter plot comparing industry-level conversion rates for both products 
    - Venn diagram of industries with conversions for Mx vs. Qx 
      
- Modeling Individual Notebook (Used for model comparison and and team efforts in finding the best performing model for MasterControl.)
  - Examine Data
    - Check for missing values
    - Factor necessary data
  - Define Target Variable
    - Create a binary conversion variable based on next stage (SQL, SQO, or Won)
    - Calculate the overall conversion rate
  - Feature Engineering
    - Extract cohort year and quarter from the cohort date
    - Derive contact seniority level from job title 
    - Derive functional area from job title
  - Conversion Rate Breakdown by Variable
    - Split conversion rates by industry, manufacturing model, site function, company tier, territory, priority, campaign channel, cohort year/quarter, seniority, and functional area
  - Mx Logistic Regression (AUC of 0.815)
    - Filter data to Mx product only
    - Split data 80/20 for train and test sets
    - 5-Fold Cross-Validation
  - Mx Random Forest (AUC of 0.797)
  - Mx Gradient Boosted Model (AUC of 0.823)
- Compiled our group's individual modeling notebooks used in our modeling assignment.
- Created slides for the business problem and the data preparation for the presentation.
- Presented on the business problem, data preparation, statistically significant findings, ideal Mx target account, Mx ideal contact, and site function x title slides. 
- Attended all group meetings.
- Shared duties of task delegation to other group members, organizing group work deadlines, and setting up group meetings.
- Thoroughly reviewed group efforts before submission.

### Business Value of the Solution

The business value of the solution is that by identifying what characteristics made customers more likely to convert to Mx, MasterControl is given the ability to make more sales with better targeted marketing and minimize their monetary losses. This would also assist with their goal of finding more cross-selling opportunities between Mx and Qx which would be create an even bigger financial opportunity for the company. These findings would also drive efficiency in MasterControl's marketing by identifying customers likely to convert with more ease. 

### Difficulties Encountered

Difficulties that my group encountered during this project included missing data from MasterControl, differing schedules between groupmates, and finding a way to maximize MasterControl's overall mission of better targeting for their Mx product and more cross selling opportunities for both Mx and Qx. We had some difficulties with meeting consistently as a group due to a busy semester for all of us in addition to some last minute alterations or unexpected problems. To make up for this, we were highly responsive to each other and very communicative throughout the project. Ultimately, this is also what helped us examine the data better as a group and find a more solid solution for MasterControl. 

### Project Takeaways and Reflection

From the technical aspect of the project, I learned a lot about data preparation and modeling through this project. I also gained more familiarity with Github as it was our second project using Github as a collaborative tool. In regards to teamwork, I believe that we worked effectively for the most part but that jumping in to present when our group mate was not able to attend the day of the presentation was also something I had never needed to do previously. I think this was a good experience for me because it forced me to present on something without much practice and just do the best I could. 

### Individual Modeling Notebook
 - Mx Logistic Regression (AUC of 0.815)
  - Mx Random Forest (AUC of 0.797)
  - Mx Gradient Boosted Model (AUC of 0.823)
- [View Code on Github](https://github.com/w-char/IS6813-MasterControl-Modeling)

---

# Skills

**Languages:** R, SQL, Python  
**Machine Learning:** Gradient Boosted Model, Random Forest, Causal Forest, Logistic Regression  
**Tools:** RStudio, Git, GitHub, Power BI  

---

# Contact
- GitHub: https://github.com/w-char 
- LinkedIn: https://www.linkedin.com/in/charlotte-wang2428/
- Email: charlottewang.412@gmail.com
