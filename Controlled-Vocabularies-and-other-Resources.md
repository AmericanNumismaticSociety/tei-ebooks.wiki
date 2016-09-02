There are a variety of controlled vocabulary systems that publish unique identifiers for the sorts of concepts that we might need to link to within ebooks. These concepts included (but are not limited to): people, organizations, dynasties, denominations, coin typologies, hoard records, and places. There are various controlled vocabulary systems on the web that we typically use, but the primary one for our discipline is Nomisma.org, a thesaurus of concepts that are relevant to numismatics. Nomisma contains a wide variety of identifiers, including denominations, materials, mints (production place for coinage), and the people that are pictured on or responsible for issuing coinage.

This page will attempt to list the resources that we will use as a source for linking subject matter within TEI.

## General Numismatic Terminology
Nomisma.org should be favored over other vocabulary systems in the topics of people, organizations, and places when annotating specific numismatic subject topics in the TEI text. Nomisma has focused primarily on ancient identifiers, but is expanding into Islamic and Medieval European. If there are topics that you feel should be covered by Nomisma identifiers, but have not yet been created, please inform Ethan Gruber. For example, the book, [Carolingian Coinage](http://numismatics.org/digitallibrary/ark:/53695/nnan105846), may refer to kings, mints, or denominations of coinage that have not yet been defined in Nomisma.

### How to Search
[http://nomisma.org/browse](http://nomisma.org/browse): Supports keyword search and some basic faceted filtering.

### URI Examples
* [http://nomisma.org/id/augustus](http://nomisma.org/id/augustus): Roman emperor, Augustus
* [http://nomisma.org/id/umayyads](http://nomisma.org/id/umayyads): Umayyad Caliphate
* [http://nomisma.org/id/denarius](http://nomisma.org/id/denarius): Roman denarius (denomination)
* [http://nomisma.org/id/athens](http://nomisma.org/id/athens): Greek mint of Athens

## Coin Hoards
Coin hoards (multiple coins found in the same archaeological context) are in integral part of the study of coins. A few Roman Imperial coin hoards have Nomisma IDs, but we are lacking in this area. However, many Roman Republican Coin Hoards have identifiers in [Coin Hoards of the Roman Republic](http://numismatics.org/chrr) (CHRR), and virtually every Greek coin hoard you encounter in these ebooks will have been given an identifier in the 1973 Inventory of Greek Coin Hoards (IGCH), which is published online at [http://coinhoards.org](http://coinhoards.org).

### How to Search
The data and interface underlying Coin Hoards of the Roman Republic are more sophisticated than IGCH. There is a [keyword search page](http://numismatics.org/chrr/search) that also allows for more granular search by other fields and a [browse page](http://numismatics.org/chrr/results). Hoards are usually titled after the place where they were found, and sometimes may carry more than one name in publication. The place names in CHRR are based on the modern place and country (derived from Geonames.org), which may not actually correspond to the place used in print at the time of the book's original publication. I can put you in touch with Kris Lockyear at UCL for further clarification, if you have difficulty locating the correct ID of a Roman Republican hoard.

IGCH only has a very basic [keyword search](http://coinhoards.org/browse). You might be able to pinpoint an IGCH number by keyword search for the place name mentioned in the text (See [Saida Find](http://numismatics.org/digitallibrary/ark:/53695/nnan146115#d1e644), for example): [http://coinhoards.org/browse?q=saida](http://coinhoards.org/browse?q=saida). There are several hoards found in Saida, but the correct ID can be ascertained by checking the description for further context. If in doubt, contact Peter van Alfen.

### URI Examples
* [IGCH 1508](http://coinhoards.org/id/igch1508)
* [CHRR SCU](http://numismatics.org/chrr/id/SCU)

## Coin Types
Coin typologies are composed of a variety of characteristics: denomination, ruler or magistrates responsible for issuing, issue dates, mint, and the inscriptions, iconography, and other symbols on the front and back of coins. Types are uniquely numbered and published in printed volumes. We are beginning to restructure these printed data into XML and Linked Open Data on the web. So far, three corpora have been published online.

### Roman Republican Coinage (RRC)
The standard work for Roman Republican Coinage is the eponymous 1974 publication by Michael Crawford. This has been published in a joint ANS-British Museum project, [Coinage of the Roman Republic Online](http://numismatics.org/crro). The numbers often appear in print with the RRC appreviation, e.g., [RRC 51/1](http://numismatics.org/crro/id/rrc-51.1). Types might be referred to by 'Crawford numbers' as well, e.g., Crawford 51/1 or 51.1. The URI sequence is established by replacing the forward slash with a period and appending to the rrc-prefix: [http://numismatics.org/crro/id/rrc-51.1](http://numismatics.org/crro/id/rrc-51.1). You will not encounter RRC numbers in ebooks before 1974.

### Roman Imperial Coinage (RIC)
Roman Imperial Coinage (RIC) is a 10 volume work of more than 40,000 coin types issued by the Roman Empire from Augustus to Zeno (27 B.C. - ca. A.D. 500). Most of these volumes were published over the first half of the 20th century, but some volumes have been revised and reissued (such as the first volume, from Augustus to the three emperors that follow Nero). You might encounter RIC references in mid-century publications. RIC numbers that refer to the early empire (Augustus and the Julio-Claudian dynasty) likely refer to the first edition of RIC Volume 1. RIC Volume 1, second edition has been published in [Online Coins of the Roman Empire](http://numismatics.org/ocre), so if you encounter these numbers, please let me know, as we have not created a concordance between the numbers in the first and second editions of Volume 1.

RIC is a little more complicated than RRC in that the numbering system resets over each emperor, whereas RRC's numbering is sequential throughout the book. Therefore, you will have to evaluate the context a bit further to determine which emperor referred to when you encounter a reference like "RIC 100". It is fairly easy to find the correct URI for a given RIC reference.

#### How to Search
1. Go to the OCRE [browse page](http://numismatics.org/ocre/results)
2. Select the emperor from the "Authority" facet
3. Enter the type number into the text input below the facets. You can use a '*' wildcard, e.g., 100* will find 100A, 100B, etc.

#### URI Examples
The structure of OCRE IDs includes the volume number, the authority (ruler) abbreviation, and the unique number in the printed volume, concatenated with periods.

 * [RIC Augustus 4A](http://numismatics.org/ocre/id/ric.1(2).aug.4A)
 * [RIC Trajan 1](http://numismatics.org/ocre/id/ric.2.tr.1)

### Price - Coinage of Alexander the Great
Martin Price published a typology of the coins of Alexander the Great in 1991, which was published online in 2015 in [PELLA](http://numismatics.org/pella). I don't believe that these numbers will show up in this run of ebooks due to the recent date of this publication. But they are referred to by Price numbers, e.g., [Price 4](http://numismatics.org/pella/id/price.4).