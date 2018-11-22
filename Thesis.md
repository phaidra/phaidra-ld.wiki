## Imported metadata

| Field | Maps to predicate | Status | Comment |
| :---- | :---- | :---- | :---- |
| title | dce:title | :heavy_check_mark: | in language of `lang` |
| title_eng | dce:title | :question: | bf:variantType: translated - or rather subtype it? |
| title_ger | dce:title | :question: | bf:variantType: translated - or rather subtype it? |
| title_deckblatt | dce:title | :question: | use as mainMember title if available? |
| creator | role:aut (Author/AutorIn) | :question: | firstname/lastname ? |
| matnr | role:aut -> skos:exactMatch | :heavy_check_mark: | |
| studienid | role:aut -> skos:exactMatch | :heavy_check_mark: | |
| file_uploaded | | :heavy_check_mark: | |
| keywords | dce:subject | :heavy_check_mark: | in language of `lang` |
| keywords_eng | dce:subject | :heavy_check_mark: | |
| abstract | bf:note | :question: | in language of `lang` Subtype as abstract? |
| abstract_eng | bf:note | :question: | in language of `lang` Subtype as abstract? |
| klassifikation | dcterms:subject | :heavy_check_mark: | BKL |
| betreuer | role:adviser (Adviser/BetreuerIn) | :heavy_check_mark: | |
| mitbetreuer | | :exclamation: | new role Co-Adviser/MitbetreuerIn |
| begut_1 | | :exclamation: | new role (reviewer currently translated as 'KritikerIn') |
| begut_2 | | :exclamation: | new role (second reviewer) |
| date_issue | | :exclamation: | "date of publication" from the cover. Find predicate. Do we need date of defensio too? |
| pages | schema:numberOfPages | :heavy_check_mark: | |
| lang | dcterms:language | :heavy_check_mark: | |
| thesis_type | | :exclamation: | Find predicate. Create vocabulary. |

## Decisions
bf:variantType: translated