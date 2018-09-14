** Data Manipulation Techniques in Pandas**
https://www.analyticsvidhya.com/blog/2016/01/12-pandas-techniques-python-data-manipulation/

**Imports**

import plotly 
plotly.tools.set_credentials_file(username='dantzelevitch', api_key='PJgrq35QH890fKSDKw0A')
import plotly.plotly as py
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
import scipy


**Get Quick Summary Stats **
Movies.describe()
Movies.loc[(movies.a==x) & (movies.b==y)]    #Pipe is or
Movies[movies.genre.isin(‘drama’, ‘action)]
crashes.groupby(['year']).describe()
crashes['year'].value_counts().sort_values()

df1.groupby(['Year'])['Rating'].describe().sort_values(by='mean', ascending=False)   #groups on Year and sorts

** See data types **
df.dtypes

** Manipulate String **
#Update a column of a df with first 4 characters.
fedmw['DATE'] = fedmw['DATE'].str[:4]
#Convert a string to an integer for an entire columns
fedmw['Year'] = [int(row) for row in fedmw['DATE']]

**Pull Data for analysis in Excel**
.to_frame().to_clipboard()

**Remove Nulls**
scores_merged_with_patient = scores_merged.loc[np.isnan(scores_merged['Patient Satisfaction']) == False]


**Random Sample**
pop1 = np.random.<distribution>(<args>)
Sample1 = np.random.choice(pop1, <size>, replace=True)
print(ttest_ind(sample1, pop1, equal_var=False))

**Update Data via Where Condition **

scores_merged.loc[scores_merged['Inverse Measure'] == 'Y' , 'Measure Performance Rate'] =  100 - scores_merged['Measure Performance Rate']

**Read Data**
patient = pd.read_table('myfile.csv', delimiter=','). #Default is tab delimited

**Join Data**
df3 = pd.merge(df1, df2, how='left', on='Measure Identifier'). #Joins on a mutual column
df3 = pd.merge(df1, df2, how='inner', left_index=True, right_index=True). #Join on index from both tables

**Update A single column for Certain Rows***
df1.loc[df1['Col1'] == 'Y' , 'Col2'] =  50.  #This updates Col 2 to 50 where Col1 = Y



**Clean Data**
df1 = df1.dropna(subset = ['Col1']). #Drop rows containing NaN in Col1 
df1['PAC ID'] = df1['PAC ID'].apply(str).  ##Change Number to String

Split the place of birth on commas
locations = artists.placeOfBirth.str.split(',', 1).tolist()
locations = [x for x in locations if str(x) != 'nan']
countries = []

Process countries and clean up text
for entry in locations:
    c = entry[-1]
    c = c.strip()
    countries.append(c)
countries = pd.DataFrame(countries, columns=['country'])

**Create an OTHER Bucket**
Create numeric counts
cntry_counts = pd.DataFrame(countries.country.value_counts())
other = int(cntry_counts[10:].sum())
cntry_counts = cntry_counts[:10]
cntry_counts.loc[11] = other
cntry_counts = cntry_counts.rename(index={11: 'Other'})


**Plots**

plt.plot(artists.yearOfBirth.value_counts().sort_index()).  #Sorts
plt.title('Artists Born by Year')

df1.boxplot(['Rating'], by=['Type'], figsize=[10,7]). #displays box plots grouped by Type
df1.hist(column='Rating', bins="auto", figsize=[10,5])

plt.subplot(1,1,1)
plt.scatter(x=df1['Rating'],y=df1['Rating2'])
plt.title('MyTitle')
plt.xlabel('Measured Performance')
plt.ylabel('Patient Satisfaction')
plt.show()

** Concatenate all values in a series into a string.  And get number of word occurrences **

keywords = pd.Series([''])
mystring = ''
measure_counts = performance['Measure Title'].value_counts()
for key in measure_counts.index:       
    mystring = mystring + ' ' + key

#Clean a string
mystring = mystring.replace(':','')
mystring = mystring.replace('-','')
mystring = mystring.replace('','')
mystring = mystring.replace(')','')
mystring = mystring.replace(',','')

keywords = pd.Series(mystring.split())

keywords.value_counts()



**Adjust Columns DataFrame**
df1 = df1.drop(['Col1','Col2','Col3'], axis=1)  #Drop columns
df1.rename(columns={'A' : 'B'}, inplace=True).  #Rename Col A to be called Col B

**Display more than 1 column**

scores_merged [['Measure Identifier','Measure Title']]   #Pass an array of columns to display




**Heat Map**
df_describe = df2.groupby(['State'])['Measure Performance Rate'].describe()  

scl = [[0.0, 'rgb(242,240,247)'],[0.2, 'rgb(218,218,235)'],[0.4, 'rgb(188,189,220)'],\
            [0.6, 'rgb(158,154,200)'],[0.8, 'rgb(117,107,177)'],[1.0, 'rgb(84,39,143)']]

data = [ dict(
        type='choropleth',
        colorscale = scl,
        autocolorscale = False,
        locations = df_describe.index,
        z = df_describe['mean'].astype(float),
        locationmode = 'USA-states',
        text = df_category.index,
        marker = dict(
            line = dict (
                color = 'rgb(255,255,255)',
                width = 2
            ) ),
        colorbar = dict(
            title = "Measure Performance Rating")
        ) ]

layout = dict(
        title = 'Physician Measure Performance Rating by State<br>(Hover for breakdown)',
        geo = dict(
            scope='usa',
            projection=dict( type='albers usa' ),
            showlakes = True,
            lakecolor = 'rgb(255, 255, 255)'),
             )
    
fig = dict( data=data, layout=layout )
py.iplot(fig, filename='d3-cloropleth-map')