# Overview

This is a very simple and quick data analysis project on a [Kaggle data set](https://www.kaggle.com/aayushmishra1512/twitchdata) which contains data about a thousand twitch streamers and their statistics over the year of 2020. I wanted to do a very simple and quick project to test out my learned skills and toolsets in data analysis to stop me from getting rusty, and it was a fun project to work on regardelss of its simplicity. 

# The Questions

I aimed to answer 4 questions in this analysis.
 - How is viewership affected by watch time?
 - How is viewership affected by languagee?
 - How do stream time and watch time affect follower gain?
 - Are kid friendly streamers more popular than mature ones?

 # Tools I used

- Python:
    - Pandas: essential for data manipulation and cleaning.
    - Matplotlib: the base for all the plots in this project.
    - Seaborn: extra utilities for making the plots more readable.
- Jupyter Notebooks: very useful tool when it comes to using Python for data analytics, streamlines the process by a lot.

# The Analysis

## 1. How is viewership affected by watch time?

I wanted to show how viewership fluctuated with the watch time of the top 5 channels, so I sorted by the watch time and plotted it against the number of viewers.

View my notebook with detailed steps here:
[Viewership vs Watch Time](./viewership_analysis.ipynb)

### Visualizing the data
```python
    df_plot=df[['Watch time(Minutes)','Average viewers']].head(5)
    df_plot['Watch time(Minutes)']=df_plot['Watch time(Minutes)'] / 60
    df_plot.rename(columns={'Watch time(Minutes)': 'Watch time(Hours)'},inplace=True)

    sns.lineplot(data=df_plot,x='Average viewers',y='Watch time(Hours)',palette='flare',legend=False)
    ticks_y = plt.FuncFormatter(lambda y, pos: f'{int(y/1000000)}M')
    plt.gca().yaxis.set_major_formatter(ticks_y)
    ticks_x = plt.FuncFormatter(lambda y, pos: f'{int(y/1000)}K')
    plt.gca().xaxis.set_major_formatter(ticks_x)
```

### Results
![lineplot](./images/Viewership%20analysis.png)

### Insights
As we can clearly see, watch time doesn't directly correlate with viewership numbers. Watch time increases with viewer count at first but then shoots down at the highest viewer count shown. This shows that while the number of viewers can increase a channel's watch time, it is not the only factor at play and watch time can remain low even with high viewership numbers.


## 2. How is viewership affected by languagee?

I wanted to check how many viewers each language has had in the past year. To do this I grouped the data by language and used the sum aggregation function on the 'Average viewers' column.

View my notebook with detailed steps here:
[Language analysis](./language-analysis.ipynb)

### Visualizing the data

```python
# Sorting the data
df_lang=df.groupby('Language')['Average viewers'].sum().to_frame()
df_lang.sort_values('Average viewers',ascending=False,inplace=True)
df_lang

# Plotting the data
sns.barplot(data=df_plot,x='Average viewers',y='Language', hue='Language', palette='flare_r')
ticks_y = plt.FuncFormatter(lambda y, pos: f'{int(y/1000)}K')
plt.gca().xaxis.set_major_formatter(ticks_y)
```

### Results
![barplot](./images/Language%20analysis.png)

### Insights

While it was obvious without the need for a plot that English is the most viewed language, it is interesting to see that the spred between the rest of the languages shown here is not much. Russian being the second most popular language is probably due to many factors such as the popularity of e-sports both in Russia and on Twitch, same goes for Korean.

## 3. How do stream time and watch time affect follower gain?

I wanted to see how these 2 factors of streaming affected streamers' follower gain over the year. To do that I filtered for the needed columns and used 2 line plots to plot follower gain against both stream time and watch time.

Notebook: [Follower gain](./Followers-gained-analysis.ipynb)

### Visualizing the data

```python
df_plot = df_followers_gained[
    ["Followers gained", "Stream time(minutes)", "Watch time(Minutes)"]
].head(5)

for i, column in enumerate(df_plot.columns):
    if i == 0:
        continue
    sns.lineplot(data=df_plot, x=column, y='Followers gained',ax=ax[i - 1],color=palette[i-1])
```

### Results

![line plots](./images/Followers%20gained%20analysis.png)

### Insights

It is obvious to see that stream time seems to have an adverse effect on follower gain as the more time a streamer streamed in the past year the less followers they gained. Meanwhile followers gained increased the more watch time a streamer had, which could be due to the fact that people who watch more of a streamer tend to follow them because they enjoy their content. Stream time however will not really cause someone to follow a streamer if they do not like their content.

## 4. Are kid friendly streamers more popular than mature ones?

I wanted to show how profitable and successful kid friendly streaming truly is so to do that I grouped the data by maturity and added up all the views gained for each type of streamer.

Notebook: [Viewers gained](./views-gained-analy
sis.ipynb)

### Visualizing the data

```python
df_mature=df.groupby('Mature')['Views gained'].sum().to_frame()

sns.barplot(data=df_mature,x='Mature',y='Views gained',hue='Views gained',palette='flare_r',legend=False)
ticks_y = plt.FuncFormatter(lambda y, pos: f'{int(y/1000000000)}B')
plt.gca().yaxis.set_major_formatter(ticks_y)
plt.gca().set_xticks(range(len(df_mature)))
plt.gca().set_xticklabels(["Kid Friendly","Mature"])
```

### Results
![Bar plot](./images/Views%20gained%20analysis.png)

### Insights

It is incredibly obvious to see that kid friendly channels had much more success the past year than more mature ones. Of course this is affected by the existence of more kid friendly channels, at least ones labeled as such, than mature channels but that only further solidifies the lucrativeness of being a more kid friendly streamer. But mature streamers will always have their place on Twitch as the amount of views they gained is nothing to scoff at either.

# Conclusion

Data analysis can be very simple if what you are aiming for is a simple dissection of simple data, and a lot of times that dissection can lead to obvious answers but it is also possible to get surprising ones. While this project was a fun couple day thing to work on, I do hope and plan to do more complex data analysis projects using Pandas and Matplotlib so I can continue to learn more about this field and these tools for my further endeavours.