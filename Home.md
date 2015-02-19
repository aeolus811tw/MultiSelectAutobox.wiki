Welcome to the MultiSelectAutobox wiki!


#Requirements:
> * jQuery v1.6 and up
> * jQuery UI v 1.10.x and up

#Verified Supported Browsers:
> * Chrome
> * Firefox
> * Safari

#Attributes:
##debug
> a flag that is by default false but can be set to true to enable debug print in the console

##data
> a value that can be set upon initialization or through option setting function of the jQuery UI widget factory. It denotes the current data to be used by the widget.

##mode
> mode denoting value for the calendar. valid values are (s/t) which are single layered or tree layered respectively. Only one value permitted at any given time.

##data
> an array of entries that must satisfy the following data format
```javascript
{
    id:"", //an unique identity for the given entry of agenda, can be either string or number
    name:"", //the name of the entry
    children:[] //array of children that belongs to this entry
}
```

##listSize
> a numeric value that denotes how many items will be displayed before scrolling starts

##caseSensitive
> a boolean value that denotes whether the filter that will be performed is case sensitive or case insensitive

#Method:
##refresh()
> refreshes the data displayed on the calendar

##selected()
> returns an array of selected entries. In tree mode this will be a hierarchical data in an array. In single layer mode this will be a list of the selected entries.

##search(term)
> looks for available result given the current selected array, will return an array of matched entries. if nothing is found an empty array will be returned.

##reset()
> removes all current selected items while keeping all the data

#Events:


#Example:

**to start an autobox with debug mode:
```javascript
$("#autobox-filter").msautobox({debug: true});
```
**to start an autobox with some initial data:
```javascript
$("#autobox-filter").msautobox({
    debug: true,
    data: [{
        id: 1,
        name: "chicken",
        children: [{
            id: 2,
            name: "chicken2",
            children: [{
                id: 3,
                name: "chicken3",
                children: []
            }]
        }]
    }, {
        id: 4,
        name: "turkey",
        children: [{
            id: 5,
            name: "turkey2",
            children: [{
                id: 6,
                name: "turkey3",
                children: []
            }]
        }]
    }, {
        id: 7,
        name: "duck",
        children: [{
            id: 8,
            name: "duck2",
            children: [{
                id: 9,
                name: "duck3",
                children: []
            }]
        }]
    }]
})
```