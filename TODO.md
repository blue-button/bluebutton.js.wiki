## Open Questions
* What data is relevant, required, optional? Not just a dump of the entire EMR, but what is particularly useful/relevant to the patient?
* How are audits captured? Revision histories?
* How will this representation expand to new types of data? Data beyond the CCDA (genetics, imaging, open notes, self-reported and self-tracking data)?
* How one data export is reconciled/merged with another? Merge one CCDA with another?
* How is data queried? What types of queries are useful?

## Known Missing Data
* NPI numbers, look for `<id root="2.16.840.1.113883.4.6"/>`
* URLs for code systems, see [#5](https://github.com/blue-button/bluebutton.js/issues/5)
* Date document was produced (effective date?)
* Creator of the document (provider, organization)
* Document timespan (earliest item, latest item)
* Encounters need a start and end date (especially inpatient encounters)
* Allergy and Immunization "given", "not given" status. See [#14](https://github.com/blue-button/bluebutton.js/issues/14) and [#7](https://github.com/blue-button/bluebutton.js/issues/7)
* Review sample CCDAs from EMERGE: http://onc-emerge.org/

## Known Issues
* Add consistent representation of codes and translations. See [#12](https://github.com/blue-button/bluebutton.js/issues/12) and [#15](https://github.com/blue-button/bluebutton.js/issues/15)
* Handle all types of `nullFlavor`s
* Look for multiple "templateIDs" in each CCDA section. See [#48](https://github.com/blue-button/bluebutton.js/issues/48)
* Should missing data be `null` or just empty strings ("")? See [#62](https://github.com/blue-button/bluebutton.js/issues/62)
* Encounter indication shouldn't be called "finding." See [#13](https://github.com/blue-button/bluebutton.js/issues/13)
