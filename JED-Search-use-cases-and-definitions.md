
## Search Guidelines

* First match by *Searchable Attributes (ordered by importance)*
* Results are ordered by *Ranking Formula (tie-breaking ranking)*
* Parent extensions are returned first, then 3rd. Party Extensions

#### Algolia Index Creation

![Algolia Index Creation](https://extensions.joomla.org/images/JED-Blog/Algolia-201905/index_creation.png)

#### Relevance essentials - Searchable attributes

![Relevance essentials - Searchable attributes](https://extensions.joomla.org/images/JED-Blog/Algolia-201905/relevance_essentials_searchable_attributes.png)

#### Relevance essentials - Ranking and Sorting

![Relevance essentials - Ranking and Sorting](https://extensions.joomla.org/images/JED-Blog/Algolia-201905/relevance_essentials_ranking_and_sorting.png)

#### Filtering and Faceting - Facets

![Filtering and Faceting - Facets](https://extensions.joomla.org/images/JED-Blog/Algolia-201905/filtering_and_faceting_facets.png)

## Search Use-Cases

### Category keyword query

#### Case "newsletter"

Query by a general concept. It must return the "top" extensions (e.g. AcyMailing), and it must also allow exploring other extensions, matching by text matching. 

- [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=newsletter&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)

- Comparison between Algolia / Legacy Query: **57%** - 4/7
- "Constant Contact" query. The results do not outrank the other extensions.

### Name query

The search by the extension name returns the main extension and other related extensions. KNOWN Issue, 3rd party extensions have more text matching and score than the main extension (that has 1 match).

#### Case "hikashop"

- hikashop : [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=hikashop&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)
- Comparison between Algolia / Legacy Query: **42%** - 3/7
- hikashop in the first place

#### Case "J2Store"

- J2Store : [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=J2Store&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)
- Comparison between Algolia / Legacy Query: **85%** - 6/7
- J2Store in the first place