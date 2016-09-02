This is the documentation wiki for TEI markup for the NEH/Mellon Open Humanities Book Program

## Workflow
###Entity Tagging 
 * [Controlled Vocabularies and other Resources](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Controlled-Vocabularies-and-other-Resources)
     * Numismatic Terminologies
         * [Nomisma.org](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/General-Numismatic-Terminology)
         * [Coin Hoards](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Coin-Hoards)
         * [Coin Types](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Coin-Types)
     * [ANS Collection](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/The-ANS-Collection)
     * [ANS Archival Records](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Archival-Records)
     * [People and Organizations](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/People-and-Organizations)
     * [Geography](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Geography)
     * [Miscellaneous Subjects: Wikidata](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Wikidata)
 * [Tagging People and Organizations](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Tagging-People-and-Organizations)
 * [Tagging Places](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Tagging-Places)
 * [Tagging other Subjects](https://github.com/AmericanNumismaticSociety/tei-ebooks/wiki/Tagging-Other-Subjects)

###Logical Document Structure
The div structure of the TEI document should be checked to ensure that it conforms to the logical organization of the original book. I have noticed in one book that the vendor tagged quoted letters as divs on the same level as the parent chapter, making for an improper organization. This is probably a rare occurrence, so please let me know if you encounter quoted letters or any other "floating" content that should come inside of a book section but are structured in the TEI as a section in its own right.