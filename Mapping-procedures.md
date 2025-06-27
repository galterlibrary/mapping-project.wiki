The goal of this project is to map equivalent subject headings in the two systems and enter the mapping data into authority records. However, in some cases there may be no equivalence between two subject headings, but there is a close correspondence, and consequently the two headings might be mapped.

Please note the following procedures are specific to the Alma ILS and use Galter's library code, but can be applied more broadly to other systems and libraries with access to MeSH and LCSH authority data.

## Policies and Guidelines
1. Only topical headings are mapped. LCSH Genre/Form terms, MeSH publication types, name headings and geographic headings used as subjects are not mapped.
2. Main heading/subheading combinations in one system are not mapped to equivalent main heading/subheading combinations in the other system. (E.g., the LCSH heading, Cancer—Treatment, is not mapped to the corresponding MeSH heading, Neoplasms—therapy. Only the main LCSH heading, Cancer, and the MeSH main heading, Neoplasms, are mapped.)
3. A main heading/subheading combination is mapped to an equivalent phrase heading in the other system (E.g., the LCSH main heading/subheading combination, Kidney—Diseases, is mapped to the MeSH phrase heading, Kidney Diseases.)
4. One-to-one mapping between headings in the two systems is preferred. In rare cases multiple headings in one system are mapped to a single heading in the other system. This multiple heading to a single heading mapping problem and some solutions are discussed below.
5. The mapping data is entered into the 750 (Topical term linking entry), 780 (general topical subdivision term linking entry), and 788 (complex linking entry) fields in MARC authority records.
6. With some exceptions the mappings are reciprocal. (E.g, if a MeSH heading is mapped to an LCSH heading (i.e., the MeSH heading is entered into a 750 field in the LCSH authority record), then the equivalent LCSH heading is entered into a 750 field in the MeSH authority record).
7. A Subject heading is not mapped if it does not have an authority record. (E.g, There are number of LCSH headings, mostly main heading/subheading combinations that do not have authority records. There is a method which can be used to handle this situation, which will be discussed in more detail below.)

## Procedures
1. To determine if a particular subject heading in one system has an equivalent (or corresponding) heading in the other system, search the Alma Community Zone (CZ).
    1. If an equivalent heading is found, copy the authority record for the heading, and the authority record for its equivalent into the Alma Institutional Zone (IZ).
    2. Select the appropriate vocabulary codes, MeSH or LCSH
    3. Click the edit button
2. Edit the MeSH authority record in the IZ.
    1. In the MeSH Browser find the MeSH heading’s broader and narrower terms in the MeSH Tree Structures (optional).
    2. Add the broader and narrower MeSH terms in 550 fields to the authority record with the appropriate $w control fields, $w g for a broader term, and $w h for a narrower term (optional).
    3. If necessary, add the MeSH heading as a broader or narrower term to its corresponding broader or narrower terms.
    4. Add the equivalent LCSH heading(s) in 750 fields (with the appropriate indicators and subfields) to the MeSH authority record.
    5. Copy the 150 field from the LCSH authority record and paste it into the MeSH authority record, and make the following changes:
    6. Change the 150 field to a 750 field with indicator 2 =0.
    7. Add subfield $0 with the LCSH identifier (the LCSH control number prefaced by (DLC)) to the 750 field.
    8. Add subfield $5 IEN-M to the 750 field
    9. Make other changes to the MeSH authority record if needed (e.g. rearrange fields in numerical order).
3. Edit the LCSH authority record in the IZ.
    1. Copy the 150 field from the MeSH authority record and paste it into the LCSH authority record.
    2. Change the 150 field to a 750 field with indicator 2=2
    3. Add subfield $0 with the MeSH identifier (the MeSH unique identifier prefaced by (DNLM)) to the 750 field.
    4. Add subfield $5 IEN to the 750 field.
    5. Make other changes to the LCSH authority record as needed. (e.g., rearrange fields in numerical order, remove non-filing indicators from 150, 450 and 550 fields, etc.).

## Special Cases
1. Mapping a single heading in one system to multiple headings in the other system. In most cases we can do a one-to-one mapping between equivalent headings in the two systems. However, there are some cases in which we might want to map multiple headings in one system to a single heading in the other system.
    1. A single heading in one system may correspond to a Boolean AND combination in the other system. (E.g., the LCSH heading: Iron in human nutrition corresponds to the MeSH headings: Iron AND Nutritional Physiological Phenomena used together in the same record.)
        1. In this case the MeSH headings are entered into 750 fields in the LCSH authority record, and a reference note is entered into the 788 field of the LCSH authority record.
        2. There is no reciprocal mapping of the LCSH heading to the MeSH headings.
    2. A single heading in one system is not equivalent to a single heading in the other system, but it might correspond to one of several possible headings in the other system. (E.g., the MeSH heading: Neoplasms can correspond to either the LCSH heading: Tumors; OR the LCSH heading: Cancer.)
        1. In this case the MeSH headings are entered into 750 fields in the LCSH authority record. 
        2. There are reciprocal mappings of the LCSH headings to the MeSH heading.
    3. There are many other possible cases in which a single heading can be mapped to multiple headings, but these can be managed by the syndetic reference structures of the two systems. The problem with this approach is that the MeSH hierarchy is implicit in the MeSH tree structures, and not explicit in narrower and broader terms recorded in 550 fields. So we need to add explicit narrower and broader terms to MeSH authority records.
 
2. A LCSH subject heading dos not have an authority in which the MeSH mapping data can be recorded.
    1.A new LCSH heading could be requested through SACO.
    2. The mapping of an LCSH main heading/subheading combination that does not have an authority record can be done without requesting a new authority record, provided both the main heading and subheading have authority records. 
    1. The LCSH Main heading is entered into a 750 field in the MeSH authority record.
    2. The LCSH subheading is entered into a 780 field in the MeSH authority record.
    3. A reference note is entered into a 788 field in the MeSH authority record.
3. A heading in one system does not have an equivalent heading in the other system, and the headings can not be related using the syndetic structures of the two systems, but there is still a “close” relationship between the two headings. (E.g., the LCSH heading,Teeth, is related to the MeSH heading Tooth, but the relationship should not be considered an equivalent relationship.)
    1. The two headings are mapped and the mapping data is entered into the 750 fields of the authority records.
    2. Relationship information is then entered into subfields $i and $4 in the 750 fields.
    3. Note, if headings in the two systems are equivalent, subfields $i and $4 are not used to record this type of relationship.

## Keeping the Mapping Data Current
1. The annual lists of new, changed and deleted MeSH headings are reviewed, and the mapping data in the MeSH and LCSH authority records are updated accordingly.
2. The monthly lists of new, changed and deleted LCSH headings are reviewed, and the mapping data in MeSH and LCSH authority are updated accordingly. 
3. If you are using Alma and are replacing a changed subject heading and you already have the older version in your Institution Zone environment, note that you might run into an issue where you cannot copy the newer record. You will need to delete the older record first. Make sure to preserve any mapping fields so that you can add them to the newer record once you've copied it. Most of the time you should be able to copy the newer record and have both open. Copy over the mapping fields and then delete the older record. If there's a reciprocal mapping, make sure it reflects the terminology change.