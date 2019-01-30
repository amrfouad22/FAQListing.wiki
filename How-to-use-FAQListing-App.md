This app displays a set of FAQs on your SharePoint page, The FAQs data are stored in two lists:
## FAQCategories List
as the name implies, This list holds the FAQ categories which rendered in a horizontally distributed tabs as shown in the below image:
![](https://github.com/ministainer/FAQListing/blob/master/Images/1.png)
Categories have two fields, Title and displayname, Title shouldn't have anyspaces or special characters, feel free to set display Name the way you want, any accepted Text input to SharePoint list would work on the display Name field. Display Name field is the one been displayed to the users.

## FAQ List 

this is the main list which will have three main fields
* FAQ Category: which associates the FAQ List item with a specific category 
* Question: The FAQ question Text
* Answer : This can be any accepated HTML
* Order: allows you to order the question
* Page Filter: allows you later on to filter your FAQs using an App part property, to show subset of the FAQs in specific page ,etc..

The app also have a single app part which used to display the FAQ listings, the app part have the following properties, under "Miscellaneous" section:
1. *All Text* : represents the text for the non filtered category (allow users to localise the app part)
2. *Title*: Title of the FAQ list
3. *Page Filter*: used as described to select a subset of the FAQs
![](https://github.com/ministainer/FAQListing/blob/master/Images/2.PNG)




