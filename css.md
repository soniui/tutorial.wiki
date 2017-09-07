# selector 
#### Universal Selector
```
*{
} 
```

#### Element Type Selector
```
p {
}
```

#### Id Selectors
```
#error {
}
```

#### Class Selectors
```
.blue {
}
p.blue {
}
```

#### Descendant Select
```
ul.menu li a {
}
h1 em {
}
```

#### Child Selectors
```
ul > li {
}
```

#### Adjacent Sibling Selectors
```
h1 + p {
}
ul.task + p {
}
```

#### General Sibling Selectors
```
h1 ∼ p {
}
ul.task ∼ p {
}
```

#### Grouping Selectors
```
h1, h2, h3 {
}
```

# background
#### Background Color
#### Background Image
#### Background Repeat
#### Background Attachment 
#### Background Position
#### The Background Shorthand Property

```
 * body {
    background-color: #f0e68c;
    background-image: url("smiley.png");
    background-repeat: no-repeat;
    background-attachment: fixed;
    background-position: 250px 25px;
 }
```
# Font
#### Font Family
#### Font Style
#### Font Size
#### Font Weight
#### Font Variant

```
p {
    font-family: "Times New Roman", Times, serif;
}
p.two {
    font-style: italic;
}
p {
    font-weight: bold;
}
p {
    font-variant: small-caps;
}

```
# Text 
#### Text Color
#### Text Alignment
#### Text Decoration
#### Text Transformation
#### Text Indentation
#### Word Spacing
#### Letter Spacing
#### Line Height

```
h1 {
    color: #ff0000;
p {
    text-align: justify / center;
}
h2 {
    text-decoration: line-through /underline / none;
}
p.cap {
    text-transform: capitalize;
}
p.one {
    word-spacing: 20px;
}
h1 {
    letter-spacing: -3px;
}
p {
    line-height: 1.2;
}
 
```
# Links
#### a:link 
#### a:visited
#### a:hover 
#### a:active 

# Lists
### Unordered lists
### Ordered lists
### Definition list 
#### List Style Type
#### Changing the Position of List Markers
#### Using Images as List Markers
#### Cross Browser Solution for Image Marker

```
ul {
    list-style-type: square;
}
ul li {
    list-style-image: url("arrow.png");
}
ul.in li {
    list-style-position: inside;
}
```
```
ul {
    list-style-type: none;
}
ul li {
    background-image: url("arrow.png");
    background-position: 0px 5px;    /* X-pos Y-pos (from top-left) */
    background-repeat: no-repeat;
    padding-left: 20px;
}
```
# Tables
#### Adding Borders to Tables
#### Collapsing Table Borders
#### Controlling Table Layout
#### Handling Empty Cells
#### Controlling the Position of Table Caption

```
table, th, td {
    border: 1px solid black;
}
table {
    border-collapse: collapse;
}
table {
    width: 300px;
    table-layout: fixed;
}
table {
    border-collapse: separate;
    empty-cells: hide;
}
caption {
    caption-side: bottom;
}
 
```