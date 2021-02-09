For use and see in theme editor the font from plugin, you must get the _"font.ttf"_.
![](https://i.imgur.com/EOj72hP.png)

And copy in _"Fonts"_ folder in your theme.
![](https://i.imgur.com/3NzvAfM.png)

And you must reference it in Blend.
![](https://i.imgur.com/BHYpO2s.png)

After, the font is called with "DynamicResource".  
`<TextBlock Name="PART_ButtonIcon" Text="" FontFamily="{DynamicResource CommonFont}" />`