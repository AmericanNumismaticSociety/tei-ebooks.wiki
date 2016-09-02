Subject matter apart from people, places, and organizations should be tagged directly in the TEI textual body itself. The subject matter includes, but is not limited to coins in the [ANS Collection](http://numismatics.org/search), archival resources, denominations or other intellectual concepts on Nomisma.org, Wikipedia articles about historical events, coin hoards, and coin types.

These items are linked by using the `<ref>` element in TEI with a @target attribute that points to the URL on the web.

## Examples
`<ref target="https://en.wikipedia.org/wiki/Coventina#The_Well">Coventina's Well</ref> at Carrawburgh`

`<ref target="http://nomisma.org/id/auriol_hoard"> <hi rend="bold">AURIOL HOARD</hi></ref>`

`<ref target="http://coinhoards.org/id/igch0866"> <hi rend="bold">ANADOL FIND</hi></ref>`

    hoard of <name type="place">Brescello</name> is said to have contained 
    eighty thousand <ref target="http://nomisma.org/id/aureus">aurei</ref>, 
    all struck between the years 708 and 716 of the <name type="period">Roman era</name>.
    Finds are frequently discovered while digging foundations in the 
    modern survivals of ancient cities.