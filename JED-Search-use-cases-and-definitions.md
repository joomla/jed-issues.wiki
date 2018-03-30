
## Search Use-Cases

* First match by text in category, tags, body and title
* Results are ordered by match and then by the score, num. reviews and hits
* Parent extensions are returned first, then 3rd. Party Extensions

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