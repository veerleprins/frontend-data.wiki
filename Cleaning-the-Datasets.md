Every raw dataset contains data that cannot be used. Think of values that are missing, data types other than those that can be used or data that has been misinterpreted. For this reason, it is important to 'clean up' data before it can be visualized.

**Jump to:**
- [Survey Data](#survey-dataset)
- [RDW Data](#rdw-dataset)

## Survey dataset

### .map()
To clean the survey dataset I first used the method **.map()** to create an array of all the eye colors of the dataset. I have shown this map method below. It can be seen that of the total dataset (*fullData*) I returned all values from the column 'eyeColor'. I saved this in the variable **allEyeColours**:
```javascript
let allEyeColours = fullData.map((value) => {
  return value.oogKleur;
});
```

### .filter()
After this I wanted to remove all hash marks from the values. I did this by using the **.replace()** and **.filter()** method. From the array with all eye colors (*allEyeColours*) I filtered on the colors that have a '#' and replaced it with "".
```javascript
let newEyeColours = allEyeColours.filter(colour => colour.replace("#", ));
```
After this I found out that .filter() was not the right method for this. This is because .filter() only returns a value in an array if the conditions are true ([Source](https://www.freecodecamp.org/news/javascript-map-reduce-and-filter-explained-with-examples/)). The correct method for this is the .map () where I loop through each value and adjust the value slightly (changing "#" to ""). For this reason I changed the .filter() to the .map().

After this I did use **.filter()** in a good way. I did this by filtering only the rgb values from the total eye color array using a **.match()**. I also made this function fully functional: The function is written in such a way that I could use it more often to filter for other values.
```javascript
const regx = new RegExp(/rgb/g);

let rgbArray = filterData(lowData, regx);

function filterData (dataArray) {
  return dataArray.filter(element => element.match(regex));
}
```

## RDW dataset
For de data from the RDW ..
