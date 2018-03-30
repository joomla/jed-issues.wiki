
## Search Guidelines

* First match by text in category, tags, body and title
* Results are ordered by match and then by the score, popular (core_hits) and num. reviews
* Parent extensions are returned first, then 3rd. Party Extensions

## Search Use-Cases

### "newsletter" query

- [JED Legacy Query](https://extensions.joomla.org/extensions/extension/?searchall=newsletter&filter%5Btags%5D%5B%5D=&filter%5Bcore_catid%5D=&filter%5Bincludes%5D=&filter%5Bversions%5D=&filter%5Btype%5D=&filter%5Bhasdemo%5D=&filter%5Bnewupdated%5D=&filter%5Bscore%5D=&dir=DESC&limitstart=&controller=filter&view=extension&layout=list&Itemid=145&clearorders=0&clearfilters=1)

1. AcyMailing Starter
1. MailChimp integration for Joomla!
1. jNews
1. ccNewsletter
1. BwPostman
1. Phoca Email Newsletter
1. JPD Newsletter for Jomres
1. Newsletter Subscriber
1. SJ Newsletter Popup
1. JComingSoon

Comparison between Algolia / Legacy Query: 4/10

## Searchable Attributes (ordered by importance)

* core_catid
* tags
* core_body
* core_title
* core_created_user_id

## Ranking Formula (tie-breaking ranking)

* TEXTUAL - Ranking Criteria (typo, geo, words, filters, proximity, attribute, exact)
* CUSTOM RANKING - score
* CUSTOM RANKING - num_reviews
* CUSTOM RANKING - core_hits

## How to compare Algolia vs JED Live

* Visit JED Stage, type in the search box
* Visit JED Live, test the same search query, and compare results