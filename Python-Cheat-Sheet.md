**Get Quick Summary Stats **
Dataframe.describe()
Where conditions.  Movies.loc[(movies.a==x) & (movies.b==y)].   Pipe is or
Movies[movies.genre.isin(‘drama’, ‘action)]
crashes.groupby(['year']).describe()
crashes.month.value_counts().sort_values()

**Pull Data for analysis in Excel**
.to_frame().to_clipboard()


**Random Sample**
pop1 = np.random.<distribution>(<args>)
Sample1 = np.random.choice(pop1, <size>, replace=True)
print(ttest_ind(sample1, pop1, equal_var=False))

**Update Data via Where Condition **

scores_merged.loc[scores_merged['Inverse Measure'] == 'Y' , 'Measure Performance Rate'] =  100 - scores_merged['Measure Performance Rate']



**Clean Data**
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


**Plot with Sort**

plt.plot(artists.yearOfBirth.value_counts().sort_index())
plt.title('Artists Born by Year')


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



**Rename Column DataFrame**

scores_group.rename(columns={'Group PAC ID' : 'PAC ID'}, inplace=True)

**Display more than 1 columns**

scores_merged [['Measure Identifier','Measure Title']]