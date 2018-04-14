
## Search Guidelines

* First match by text in category, tags, body and title
* Results are ordered by match and then by the score, popular (core_hits) and num. reviews
* Parent extensions are returned first, then 3rd. Party Extensions

## Search Use-Cases

### "newsletter" query

- [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=newsletter&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)

- Comparison between Algolia / Legacy Query: ?/10
- "Constant Contact" query. The results do not outrank the other extensions.

### "hikashop" query

- [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=hikashop&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)

- Comparison between Algolia / Legacy Query: ?/10

### "J2Store" query

- [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=hikashop&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)

- Comparison between Algolia / Legacy Query: ?/10

## Searchable Attributes (ordered by importance)

* core_catid
* tags
* core_title
* core_body
* core_created_user_id

## Ranking Formula (tie-breaking ranking)

* TEXTUAL - Ranking Criteria (typo, geo, words, filters, proximity, attribute, exact)
* CUSTOM RANKING - is_parent_extension
* CUSTOM RANKING - score
* CUSTOM RANKING - num_reviews

## How to compare Algolia vs JED Live

* Visit JED Stage, type in the search box
* Visit JED Live, test the same search query, and compare results