# html-reference
## HTML kitchen sink MPA for the newly opened Mr.Beef restaurant directly competing with Mrs.Chicken down the street

### The project

The project as supposed to combine the required html elements in a meaningful manner to build a website that competes with the classes Mrs.Chicken. However, I realized that building a clean website with a smooth UI is not a matter of how many html elements you can throw at it but rather the quality in which you use a handful of them.

What you will find is not a compelted Mr.Beef website but rather the attempt at showcasing how each element can be used in its respective setting sometimes the pages follow one unified concept, other times they dont.

While it would have been possible to use most if not all elements in a singel Mr.Beef website showcase the level of planning and execution exceeded what I could afford

### The experiments

All three experiments follow a similar pattern; stress testing htmls performance on the browser. There was no point in exhausting time writing them out so with the help of AI I was able to generate scripts to do the following

1- 500 nested div tags

This experiment was suggested in class, it showcased the limit in which the html breaks into the forced css by the browser, layer 338 was the most my 13 inch display could show and layer 129 was the deepested you could go while cohesively seeing that the items displayed are nested containers

2- 400 nested unordered list items

This experiment was inspired by the nested div tags, it aimed to see if the browser would behave anomolously at the sheer number of nested items. However, like the nested div the only thing that broke was the presentational css, it exceeded that which the browser can coherently display.

3- 50,000 sibiling nodes

Finally, the sibling nodes. This experiment came as a result of me attempting to break the browser by generating a massive number of DOM elements. As expected, it broke. 30,000 is about when my ryzen 7 with 32GB of ram gave up.