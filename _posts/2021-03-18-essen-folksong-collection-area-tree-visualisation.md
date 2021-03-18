---
layout: post
title:  "Essen folksong collection area tree visualisation"
---

<div class="container">
  <img src="assets/essen-area-tree.png" width>
</div>

The Essen folksong collection is an intriguing relic of computational musicology. With its origins clad in a veil of mystery <a href="#footnote1">[1]</a>, it is used widely as an empirical source of symbolically encoded folk melodies.

Along with each melody, some information on its likely geographical region of origin is provided.
This information, though meticulous, is a bit tangly.

A coupe of years ago, I found myself craving for a visual overview of the contents of this dataset.
Since the format of the area of origin annotations are organised hierarchically, it seemed useful to visualise them as a tree, with each larger area expanding into smaller sub-areas.
Using some pre-baked javascript, I cobbled together a pannable, zoomable and interactively explorable tree.
It won't win any data visualisation awards, but maybe someone will find this useful.

[Area tree with song names as leaf nodes](essen-area-tree.html).

This visualisation is based heavily on this [Github gist](https://gist.github.com/tizon9804/8540d89cc896927d35030cad2508324d).

Some related resources:

* [The Essen folksong collection in humdrum format at KernScores](https://kern.humdrum.org/cgi-bin/browse?l=/essen)  
* [An (web-archived) explanation of the humdrum "reference records", which contain metadata such as region of origin](https://web.archive.org/web/20170209205218/http://www.music-cog.ohio-state.edu/Humdrum/guide.append1.html)

<hr />

<a id="footnote1">
[1] In a footnote in his book *Music and probability*, David Temperley writes: "Unfortunately, very little is known about how the corpus was created: the method of gathering the data, when and where it was gathered, criteria for inclusion, and so on. The project was supervised by Helmut Schaffrath, who provided very little public information about this before his death in 1994. [...] It is believed that much of the data comes from published collections of folk songs (Eleanor Selfridge-Field, personal communication). The corpus also includes a large number of non-European songs, but these were not used in the current study."
