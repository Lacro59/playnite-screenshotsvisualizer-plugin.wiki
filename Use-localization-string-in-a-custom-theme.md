For use and see in theme editor a localisation string from plugin, you must get the _"LocSource.xaml"_ and rename it.
![](https://i.imgur.com/kvS1dEo.png)

And you must a add ans reference it in Blend.
![](https://i.imgur.com/3zq1gdm.png)

After, the locazation string is called with _"DynamicResource"_.
It's possible to acssociate with a converter for auto-hide when the plugin is not loaded:
```
<TextBlock Text="{DynamicResource LOCSuccessStoryAchievements}" Margin="0,15,0,5"
            Style="{DynamicResource BaseTextBlockStyle}"
            Visibility="{Binding RelativeSource={RelativeSource Self}, Path=Text, 
   Converter={converters:StringNullOrEmptyToVisibilityConverter}}"/>
```

**Warnings**
The localization file is keep with the Playnite toolbox.
But there is no impact because it is not used.
![](https://i.imgur.com/ZpT4V9r.png)