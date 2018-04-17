
## Search Guidelines

* First match by text in category, tags, body and title
* Results are ordered by match and then by the score, popular (core_hits) and num. reviews
* Parent extensions are returned first, then 3rd. Party Extensions

## Search Use-Cases

### "newsletter" query

Query by a general concept. It must return the "top" extensions (e.g. AcyMailing), and it must also allow exploring other extensions, matching by text matching. 

- [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=newsletter&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)

- Comparison between Algolia / Legacy Query: 5/10
- "Constant Contact" query. The results do not outrank the other extensions.

### "hikashop" or "J2Store" query

The search by the extension name returns the main extension and other related extensions. KNOWN Issue, related extensions have more text matching than the main extension (that has 1 match).

- hikashop : [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=hikashop&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)
- Comparison between Algolia / Legacy Query: 4/10

- J2Store : [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=J2Store&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)
- Comparison between Algolia / Legacy Query: 5/10

## Searchable Attributes (ordered by importance)

* core_body
* core_catid
* tags
* core_title
* core_created_user_id

## Ranking Formula (tie-breaking ranking)

![Ranking](https://extensions.joomla.org/images/JED-Blog/ranking-20180414.jpg)

## How to compare Algolia vs JED Live

* Visit JED Stage, type in the search box
* Visit JED Live, test the same search query, and compare results