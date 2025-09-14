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