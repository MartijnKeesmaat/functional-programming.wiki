De dataset heeft 5 variaties in de kleur ogen row:
- #000000
- #fff
- 000000
- bruin
- 


# 1 - Fetch and handle the data 
``` javascript
fetch('data.json')
  .then(response => response.json())
  .then(json => handleData(json));

const handleData = data => {
  ...
};
```

# 2 - Only look at the eye color row
``` javascript
const query = 'Kleur ogen (HEX code bijv.#ff5733)';
const eyeColors = getRow(data, query);

const getRow = (data, query) => data.map(el => el[query]);
```

# 3 - Remove empty value
For this, I used 3 since color codes need to be longer than 3 characters
``` javascript
const filterEmpties = arr =>
  arr.map(color => (color.length > 3 ? color : null));
```

# 4 - Convert color names to hex (needs more dynamics)
``` javascript
const convertedColors = convertColorNamesToHex(eyeColors, validColors);
// Check each color name and return hex
const convertColorNamesToHex = (arr, colors) => {
  return arr.map(currentColor => {
    const str = currentColor.toString().toLowerCase();
    // TODO make dynamic
    if (str.includes(colors[0].name)) return colors[0].hex;
    if (str.includes(colors[1].name)) return colors[1].hex;
    if (str.includes(colors[2].name)) return colors[2].hex;
    else return currentColor;
  });
};
```

# 5 - Add a hash if it misses
``` javascript
const addMissingHex = colorArr => {
  return colorArr.map(i => {
    // 3 and 6 char HEX, A-F lower+upper or 0-9
    const validHex = RegExp('#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})');
    const missingHashHex = RegExp('^([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})');

    // if hex misses, add it, otherwise return
    if (missingHashHex.test(i)) return `#${i}`;
    if (validHex.test(i)) return i;
    else return null;
  });
};
```

# Complete script
``` javascript
fetch('data.json')
  .then(response => response.json())
  .then(json => handleData(json));

const validColors = [
  { name: 'bruin', hex: '#795548' },
  { name: 'groen', hex: '#4caf50' },
  { name: 'grijs', hex: '#607d8b' }
  // TODO add more colors
];

const handleData = data => {
  const query = 'Kleur ogen (HEX code bijv.#ff5733)';
  const eyeColors = getRow(data, query);
  const convertedColors = convertColorNamesToHex(eyeColors, validColors);
  const validEyeColors = addMissingHex(filterEmpties(convertedColors));
  renderDOM(validEyeColors);
};

// Only get the correct row
const getRow = (data, query) => data.map(el => el[query]);

// Replace empties with null
const filterEmpties = arr =>
  arr.map(color => (color.length > 3 ? color : null));

// Check each color name and return hex
const convertColorNamesToHex = (arr, colors) => {
  return arr.map(currentColor => {
    const str = currentColor.toString().toLowerCase();
    // TODO make dynamic
    if (str.includes(colors[0].name)) return colors[0].hex;
    if (str.includes(colors[1].name)) return colors[1].hex;
    if (str.includes(colors[2].name)) return colors[2].hex;
    else return currentColor;
  });
};

const addMissingHex = colorArr => {
  return colorArr.map(i => {
    // 3 and 6 char HEX, A-F lower+upper or 0-9
    const validHex = RegExp('#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})');
    const missingHashHex = RegExp('^([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})');

    // if hex misses, add it, otherwise return
    if (missingHashHex.test(i)) return `#${i}`;
    if (validHex.test(i)) return i;
    else return null;
  });
};

const renderDOM = colorArr => {
  colorArr.forEach(color => {
    // create new el for each item
    const el = document.createElement('div');

    // Add attr
    el.classList.add('color-square');
    el.style.backgroundColor = color;
    el.textContent = color;

    // Append to body
    document.body.appendChild(el);
  });
};

// pro review: jeetje.... super man. lekker gewerkt - Marc "swagmeister" Kunst

```